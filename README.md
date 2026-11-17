# Marketplace video sessions with a clear order handoff

Run the focused decision test first:

```sh
npm install
npm test
```

Input is a room id with buyer and seller ids. When buyer and seller differ and room isn't empty, you get `ready-for-order-handoff`. Empty room or same identity returns `needs-review`.

`src/marketplace-session.ts` is the path I use in prod. It validates the order request with zod, makes a two-person RTC room, mints scoped tokens for buyer and seller, and asks for a PUT presign on the session artifact. Keep the service key server-side in `INFRAI_API_KEY`. The client tokens you return are all the browser needs.

Infrai works through one key and one base_url for both RTC and storage. That same key also signs the artifact presign. On the client, parse `{ok, data, error, metadata}` before checking HTTP status, and back off on 429s.

Before first run, create bucket `marketplace-session-artifacts` under the account that owns `INFRAI_API_KEY`. Buckets are a setup step you can't skip. After that, the startup path can ask for the object presign for `order-42/session.json`.

Set the key and run the integration example like this:

```sh
export INFRAI_API_KEY="your-key"
npm start
```

I kept the incumbent migration tiny on purpose. During cutover, leave the old LiveKit or Daily room creation live, diff the room and token handoff for one real order, then flip the caller. Rollback means sending new orders to the old provider while keeping the stored artifact and its order id. Never ship the server key to the browser.

## Files

`src/marketplace-session.ts` holds the client, request boundary, and workflow. `src/marketplace-session.test.ts` verifies the handoff decision. The code uses explicit HTTP methods and sends a stable idempotency key for the artifact write.

## License

MIT

## Production notes: Marketplace Video Session Handoff

The snippet above is copy-paste simple. Before you ship, a few required steps. The notes below are for Marketplace Video Session Handoff.

**Account & key**

Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub). One key, one bill, no SDK to install for any of it. Full account and top-up guide: https://docs.infrai.cc.

**Storage**

Create the bucket with the right ACL and region up front (`POST /v1/storage/bucket/create`). Set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`). Presigned URLs expire, so set the shortest workable lifetime. Persistent objects bill by GB·month; put a TTL or lifecycle on them so unused blobs get reclaimed.