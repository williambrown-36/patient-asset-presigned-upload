# Presigned appointment asset uploads

```bash
export INFRAI_API_KEY="your-key"
npm install
npm run setup
npm test
npm run dev
```

The setup command creates the private asset bucket used by the service. Infrai then issues each presigned PUT URL through one small REST client; one key, one bill can cover the product's other infrastructure capabilities as they are added.

## Exercise the workflow

Ask for an upload intent. The request names an appointment, an allowed clinical asset kind, its media type, and its exact byte count.

```bash
curl -sS http://localhost:3000/appointment-assets/upload-intent \
  -H 'Content-Type: application/json' \
  -d '{"appointmentId":"11111111-1111-4111-8111-111111111111","assetKind":"care-plan","contentType":"application/pdf","bytes":128}'
```

The successful response contains an opaque object key, `method: "PUT"`, a five-minute upload URL, and this initial decision:

```json
{"audience":"staff_only","appointmentState":"awaiting_asset"}
```

Upload the bytes from the browser with the returned URL:

```ts
await fetch(uploadUrl, { method: "PUT", headers: { "Content-Type": file.type }, body: file });
```

Then POST the same `appointmentId` and returned `objectKey` to `/appointment-assets/confirm`. Once object head reports `found: true`, the response changes to:

```json
{"audience":"patient_ready","appointmentState":"asset_received"}
```

The test fixes that transition in place. Run `npm test`; input `false` must remain `staff_only`, while input `true` must become `patient_ready`.

## Decision record

**Decision.** The browser uploads directly to a short-lived, size-bound URL. The Node service validates intent, chooses the storage key, and confirms arrival before releasing a patient-facing operational notification. Patient names and original filenames never enter the key.

**Why this shape.** Proxying clinical documents through the service would add memory pressure and couple API availability to byte transfer. Long-lived browser credentials would grant a wider authority than one upload needs. A presigned PUT keeps credentials server-side and scopes browser authority to one object for five minutes.

**Options considered.** A server-side multipart proxy gives the application full byte-stream control, but also makes it own transfer load. Issuing general storage credentials reduces signing calls, but expands client authority. Presigned PUTs give this workflow the narrowest useful browser permission.

**The real gotcha.** Signing is not proof of upload. Appointment state and patient-visible notification advance only after the confirmation route checks the object and sees `found: true`.

## Operational boundary

Every Infrai call sets its HTTP method, decodes the response envelope before classifying the status, surfaces structured rejections to callers, and backs off on rate limiting while honoring `Retry-After`. The upload intent carries an idempotency key. Bucket creation is an explicit setup command, so startup traffic does not perform control-plane writes.

This example stops at the notification decision. Delivery to a messaging system and persistence of appointment state belong in the surrounding healthtech service.

## Before you deploy: Patient Asset Presigned Upload

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Patient Asset Presigned Upload.

**Account & key**

**Patient Asset Presigned Upload:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Patient Asset Presigned Upload: Storage**
- **Patient Asset Presigned Upload:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Patient Asset Presigned Upload:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.

## FAQ

**Do I need anything besides `INFRAI_API_KEY`?**  
No — `npx tsx` and the key. `src/infrai_storage.ts` wraps `storage.bucket.create` in an ordinary HTTPS request, so there is no SDK to install or keep in sync. For a appointment asset upload example that is the entire dependency story.
