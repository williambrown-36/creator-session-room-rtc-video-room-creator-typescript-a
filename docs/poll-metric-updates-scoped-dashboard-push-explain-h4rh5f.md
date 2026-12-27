# Poll Metric Updates: Scoped Dashboard Push Explained Through Client Trust

Use a session-scoped credential for each poll viewer, keep vote submission behind a separate permission, and reauthorize before replaying dashboard updates after a reconnect. TL;DR: batch replacement metrics for display; preserve accepted votes in authoritative state. A cursor tells the server where to resume. It must never decide what the client may read.

For a fintech session running a live poll, that distinction is the central design decision. A participant watching the tally should not acquire permission to publish results, read another session, or submit a second vote by changing a reconnect request. The useful starting point is the authority of the client.

The implementation below models this boundary with a small, runnable Python program. For a reader looking for a Node.js example with Express, the same separation belongs between the authenticated request handler and the dashboard channel: authenticate, authorize the requested session, then select a batch or a replacement snapshot. The code uses Python throughout so the state transitions can also live in a notebook and become an eval fixture before a network adapter is added.

## How should a dashboard channel authorize metric updates after a reconnect?

The data flow is straightforward. A participant submits a choice with a vote credential; the server checks the participant's session and records that participant's current choice. A batching step turns the resulting totals into one versioned dashboard state. A viewer presents a read credential and the last version it applied. The server authorizes the viewer before looking up that version, returning retained states when possible and a complete snapshot when the requested history is unavailable.

Scope comes first.

For this design, a dashboard channel carries aggregate counts for one poll in one session. It carries no participant names, account identifiers, or financial balances. The proposed client permissions are deliberately narrow: read this poll or vote in this poll. Neither permission grants access to a different session, and a read credential grants no write authority.

A token is still a credential.

The JWT standard defines claims such as audience and expiration, while JWT security guidance calls for audience validation and explicit validation rules. This example uses opaque, server-held credentials instead of implementing JWT verification. Its session and permission checks illustrate application authorization; they aren't a substitute for a production authentication service.

## Build the authorization boundary before the transport

Here is an executable state-machine example using only the Python standard library. The input is a synthetic poll about the next topic in a financial education session, with two choices: budgeting and fraud awareness. The numeric limits are illustrative configuration, not measured latency targets or recommended retention settings.

The example retains 3 published states for replay, issues credentials with a 60-second lifetime, and flushes explicitly. A deployed adapter would call the flush step on its chosen batching schedule. Returning plain dictionaries makes the resulting messages easy to inspect in a notebook and serialize at the transport boundary.

```python
from collections import deque
from dataclasses import dataclass
import secrets
import time


@dataclass(frozen=True)
class Grant:
    session: str
    subject: str
    permissions: frozenset[str]
    expires_at: float


class Poll:
    def __init__(self, session):
        self.session = session
        self.grants = {}
        self.votes = {}
        self.version = 0
        self.history = deque(maxlen=3)
        self.dirty = False

    def issue(self, subject, permissions, ttl=60):
        # Call only from a trusted authentication boundary.
        token = secrets.token_urlsafe(32)
        self.grants[token] = Grant(
            self.session, subject, frozenset(permissions),
            time.time() + ttl,
        )
        return token

    def authorize(self, token, session, permission):
        grant = self.grants.get(token)
        if (
            grant is None
            or grant.expires_at <= time.time()
            or session != self.session
            or grant.session != session
            or permission not in grant.permissions
        ):
            raise PermissionError("Access denied")
        return grant

    def vote(self, token, session, choice):
        grant = self.authorize(token, session, "vote")
        if choice not in ("budgeting", "fraud_awareness"):
            raise ValueError("Unknown choice")
        if self.votes.get(grant.subject) != choice:
            self.votes[grant.subject] = choice
            self.dirty = True

    def state(self):
        counts = {"budgeting": 0, "fraud_awareness": 0}
        for choice in self.votes.values():
            counts[choice] += 1
        return {
            "session": self.session,
            "version": self.version,
            "counts": counts,
        }

    def flush(self):
        if not self.dirty:
            return None
        self.version += 1
        self.dirty = False
        state = self.state()
        self.history.append(state)
        return state

    def reconnect(self, token, session, cursor):
        self.authorize(token, session, "read")
        # Publish pending changes before choosing recovery messages.
        self.flush()
        valid = type(cursor) is int and 0 <= cursor <= self.version
        oldest = self.history[0]["version"] if self.history else 0
        if not valid or cursor < oldest - 1:
            return {"mode": "snapshot", "states": [self.state()]}
        return {
            "mode": "replay",
            "states": [
                state for state in self.history
                if state["version"] > cursor
            ],
        }


if __name__ == "__main__":
    poll = Poll("finance-session-a")
    viewer = poll.issue("viewer-a", {"read"})
    voter = poll.issue("participant-a", {"vote"})
    poll.vote(voter, poll.session, "fraud_awareness")
    poll.vote(voter, poll.session, "fraud_awareness")
    poll.flush()
    print(poll.reconnect(viewer, poll.session, 0))

    try:
        poll.vote(viewer, poll.session, "budgeting")
    except PermissionError:
        print("Read credentials cannot submit votes.")
```

The repeated submission from the same participant leaves one vote in the tally. Changing that participant's choice replaces the earlier choice. This is an explicit poll policy, not a general guarantee that every submitted event is idempotent. If the session requires an immutable ballot, change the acceptance policy and test it before exposing the endpoint.

Notice where authorization happens in `reconnect`: before the cursor is interpreted and before pending state is flushed. A valid-looking cursor from another session doesn't help an unauthorized caller. That is the trust boundary this example is meant to make inspectable.

## A batch can replace a tally, but it cannot replace a ballot

The messages contain complete counts. A client applies a newer state by replacing its displayed counts, rather than adding those counts to the existing display. This choice makes duplicate dashboard delivery harmless when the client also ignores versions older than or equal to its current version for that session.

Replacement has a trade-off.

It can skip intermediate display states, so it suits a live tally whose current value matters. It doesn't provide a ballot audit trail. Keep that trail separately if the product requires one, and decide its retention and access rules with the people responsible for the poll.

There is a concrete reconnect trap here: retaining three states doesn't mean retaining three seconds. In this example it means three nonempty flushes. A busy poll can exhaust that history faster than a quiet one, and an expired cursor must trigger a snapshot instead of a misleading partial replay. An invalid cursor also takes the snapshot path, after authorization. For a concrete synthetic sequence, suppose versions 3, 4, and 5 remain in memory. A viewer presenting cursor 2 can receive all three and finish at version 5; a viewer presenting cursor 1 needs a snapshot because version 2 is gone. A viewer presenting cursor 4 only needs version 5. None of these cursors grants read permission. Run the same requests with the vote credential and every one should be denied before history is examined. This is a useful distinction to preserve in an eval: cursor validity determines recovery shape, while the grant determines access.

The sample has one process, one poll lifetime, and no concurrent mutation. Those are meaningful limits. Before moving notebook code into production, put accepted votes in durable storage and make vote acceptance, version assignment, and publication consistent under the chosen concurrency model. A process restart must not silently reuse version numbers with different meanings. One proposed approach is to pair the version with a poll epoch and require a snapshot when the epoch changes.

Keep the example's `issue` method private to trusted server code. Turning it into an endpoint that accepts arbitrary subject names or permission sets would let a participant choose their own authority. The server must derive identity and allowed scope from authenticated session membership.

## Reconnect handling is also a credential lifecycle

A reconnect should repeat authentication and authorization, including current session membership. An established connection needs its own policy for expiration, revocation, and session closure. In this design, closing the poll ends vote acceptance; ending viewer access is a separate decision. Encode both transitions explicitly rather than assuming that an open socket implies continuing permission.

The WebSocket protocol defines a transport with an opening handshake, framing, and connection closure. It doesn't define this poll's vote permissions or recovery messages. Those remain application responsibilities.

Likewise, WebRTC describes peer connections and data channels; its specification doesn't supply the server's poll authorization policy.

Transport recovery and application recovery deserve separate eval cases. Reopening a connection is useful only if the viewer then obtains an authorized, current state.

For a network adapter, use encrypted transport, authenticate credentials through the selected authentication mechanism, and avoid putting bearer credentials into application logs. If the browser uses cookies, include an explicit origin-validation policy. OWASP's WebSocket guidance covers these authentication and origin concerns. This note intentionally leaves the network adapter out: a runnable state model can verify the permission boundary without pretending to be a complete service.

## Carry the permission checks from notebook to production

Start the eval harness with attempts to read a different session, vote using a read credential, reconnect after expiration, and replay beyond retained history. Add repeated submissions, changed choices, duplicate delivery, and a restart that changes the poll epoch. Each case should have an expected authorization result and an expected tally. These are proposed checks, not reported test results.

Then exercise the deployment path with multiple viewers and the intended publisher topology. The operational checklist is short enough to keep in prose: verify that one authority owns each accepted vote, that every delivered state belongs to the authorized session, that stale clients converge through snapshots, and that credential refresh never broadens scope. Watch replay counts, snapshot fallbacks, denied actions, and publication delay without logging raw credentials or participant ballots.

For an AI application builder, the cleanest cost boundary is also concrete: keep the live tally deterministic. A language model doesn't need to process every count update. If the session includes an optional generated recap, feed it an authorized aggregate snapshot at a defined point and evaluate its numerical fidelity separately. That keeps prompt tokens tied to a user-visible task while the poll itself stays testable with ordinary Python.

Ship the small boundary first.

A live poll is ready for a broader audience when its reconnect path preserves both the current tally and the viewer's exact authority.

## References

- WebSocket protocol: https://www.rfc-editor.org/rfc/rfc6455
- JSON Web Token claims: https://www.rfc-editor.org/rfc/rfc7519
- JWT security best practices: https://www.rfc-editor.org/rfc/rfc8725
- WebSocket security guidance: https://cheatsheetseries.owasp.org/cheatsheets/WebSocket_Security_Cheat_Sheet.html
- WebRTC 1.0 specification: https://www.w3.org/TR/webrtc/
