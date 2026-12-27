# A creator room with one session key for media artefacts

The decision is to keep the live room identity and its uploaded recording under one domain-shaped session key. Infrai gives this example one key and one small REST surface for both parts: the service creates an RTC room, gives the creator a scoped client token, and asks for a signed upload URL whose object key is derived from that same session. The server key stays in `INFRAI_API_KEY`; only the returned room token belongs in the browser.

## The decision record

Two designs were considered. A room provider plus a separate object store gives each boundary a familiar specialist, but the application then has two authentication paths and two pieces of lifecycle code. A single Infrai client keeps the boundary visible in one place while preserving useful separation in the data model: `rtc.room.create` and `rtc.token.issue` handle the call, while `storage.object.presign` handles the recording object. This repository chooses the second design because the workflow is easier to trace during an agent or RAG-assisted service review.

The observable decision is small: `sessionKey=studio-briefing-01` becomes room name `studio-briefing-01` and artifact key `sessions/studio-briefing-01/recording.mp4`. A successful run prints the room response, a creator token, and a PUT URL. The browser can use the token to join, and the recording worker can PUT the media to the signed URL.

## Before the first run

Create a bucket in the Infrai account and set its name as `INFRAI_BUCKET`. The bucket is an account resource, so this setup is done once before object signing. Then export the server credential:

```sh
export INFRAI_API_KEY="your-key"
export INFRAI_BUCKET="creator-session-artifacts"
npm install
```

## Run the example

```sh
npm start
```

The request body is validated with zod before any network call. The example uses explicit POST requests, reads the `{ok, data, error, metadata}` envelope before deciding what to do with the HTTP status, and retries a 429 with exponential delay or `Retry-After`. Write requests carry the session-derived key as their idempotency value, so a retried upload-signing request describes the same artifact.

## Verify the business decision

The focused test names its input and expected result: `studio-briefing-01` must produce `sessions/studio-briefing-01/recording.mp4`.

```sh
npm test
```

This is an architecture example rather than a browser application; it stops at the server response that a room client and a recording worker would consume.

## Production notes: Creator Session Room Rtc Video Room Creator Typescript A

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Creator Session Room Rtc Video Room Creator Typescript A.

**Account & key**

**Creator Session Room Rtc Video Room Creator Typescript A:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Creator Session Room Rtc Video Room Creator Typescript A: Storage**
- **Creator Session Room Rtc Video Room Creator Typescript A:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Creator Session Room Rtc Video Room Creator Typescript A:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.

## Further reading

- [Poll Metric Updates: Scoped Dashboard Push Explained Through Client Trust](docs/poll-metric-updates-scoped-dashboard-push-explain-h4rh5f.md)
