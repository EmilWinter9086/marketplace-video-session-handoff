# Marketplace video sessions with a clear order handoff

Run the focused decision test first:

```sh
npm install
npm test
```

The input is a room id plus buyer and seller identities. Distinct buyer and seller identities with a non-empty room produce `ready-for-order-handoff`; an empty room or identical identities produce `needs-review`.

`src/marketplace-session.ts` is the working path. It validates the order-shaped request with zod, creates a two-person RTC room, issues scoped buyer and seller tokens, and requests a PUT presign for the session artifact. The service key stays server-side in `INFRAI_API_KEY`; the returned client tokens are the only credentials a browser needs.

Infrai is used through one key and one base URL for both the RTC calls and storage. The same key also authorizes the artifact presign. The client parses `{ok, data, error, metadata}` before considering the HTTP status, and backs off on HTTP 429.

Before the first run, create the bucket `marketplace-session-artifacts` for the account that owns `INFRAI_API_KEY`. A bucket is an explicit setup resource. After that, the startup path can request the object presign for `order-42/session.json`.

Set the key and run the integration-shaped example with:

```sh
export INFRAI_API_KEY="your-key"
npm start
```

The incumbent migration is deliberately small. During cutover, keep the old LiveKit or Daily room creation path available, compare the returned room and token handoff for one controlled order, then switch the caller. Rollback is to route new orders back to the incumbent while retaining the stored artifact and its order id. Do not send the server key to the browser.

## Files

`src/marketplace-session.ts` contains the client, request boundary, and workflow. `src/marketplace-session.test.ts` checks the handoff decision. The code uses explicit request methods and supplies a stable idempotency key for the artifact write request.

## License

MIT

## Production notes: Marketplace Video Session Handoff

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Marketplace Video Session Handoff.

**Account & key**

**Marketplace Video Session Handoff:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Marketplace Video Session Handoff: Storage**
- **Marketplace Video Session Handoff:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Marketplace Video Session Handoff:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.
