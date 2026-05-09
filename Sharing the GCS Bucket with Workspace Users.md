# Sharing the GCS Bucket with Workspace Users

How to make image sync work for multiple users in the same Google Workspace, when the plugin was originally set up by one person.

## Symptom

A second user installs the plugin on a new machine. They authorize with their own Google account (same Workspace as the original user), keep the prefilled GCS bucket name in **Tools → Google Docs Sync → Settings**, and then:

- **Push works.** The Google Doc is created and text content appears.
- **Images do not appear.** No error is shown to the user.

This is not a configuration mismatch in the plugin — the prefilled bucket name is read correctly. It is a Google Cloud permission problem on the bucket itself, and the underlying error is silently swallowed by the push pipeline (`pushNote.ts` catches and discards `processImages` exceptions so a partial push still succeeds).

## Why this happens

Image sync requires the user's OAuth token to perform two distinct operations on the GCS bucket:

| Operation | Where it lives |
|---|---|
| Upload an object (`POST /upload/storage/v1/b/{bucket}/o`) | `imageHandler.ts → uploadImageToGCS` |
| Set a temporary public ACL on the object (`storage.objectAccessControls.insert`) | same file, immediately after upload |
| Revoke that ACL after the Doc has fetched the image | `cleanupImageAccess` |

The OAuth scope `devstorage.full_control` is already requested by the plugin (`oauthServer.ts`), so the **scope** is fine for everyone who completes the OAuth flow. What is *not* automatic is the **IAM grant** on the bucket: being in the same Google Workspace does not give a user any permission on a Cloud Storage bucket. IAM is managed in GCP, separately from Workspace.

In addition, two bucket‑level guardrails can block the public ACL step even when IAM is correct:

- **Uniform Bucket‑Level Access (UBLA)** disables object ACLs entirely.
- **Public Access Prevention (PAP)** rejects `allUsers:READER` ACLs.

Either of these will produce a 4xx error on the second API call, which is then swallowed.

## One-time setup (do this once per bucket)

The values below are placeholders — substitute your own:

- `your-domain.com` — your Workspace primary domain (or a verified secondary)
- `your-bucket-name` — the GCS bucket name configured in the plugin (default: `images-to-docs`)
- `your-gcp-project-id` — the GCP project that owns the bucket

You'll need a GCP role with `storage.buckets.setIamPolicy` on the bucket — typically `Storage Admin`, `Owner`, or `Project IAM Admin` on the project. If `gcloud auth list` shows your account but the IAM command later fails with `403 Permission denied`, that's why; ask whoever owns the project to run the command for you.

### 1. Grant the whole Workspace `Storage Object Admin` on the bucket

```bash
gcloud storage buckets add-iam-policy-binding gs://your-bucket-name \
  --member="domain:your-domain.com" \
  --role="roles/storage.objectAdmin"
```

`Storage Object Admin` is the minimum predefined role that covers both *upload* and *ACL change*. `Storage Object Creator` alone is **not** enough — it lacks the permission needed to set the public ACL, so image sync would still fail silently.

If you have multiple verified Workspace domains, run the binding once per domain. If you'd rather scope this more tightly than "the whole company", create a Google Group and use `--member="group:your-group@your-domain.com"`.

> **Reauth note (WSL / SSO accounts):** If `gcloud` loops on `Please enter your password:` and never accepts it, you're hitting Google's reauthentication challenge. Workspace SSO accounts cannot complete that prompt over stdin. Run `gcloud auth login` (or `gcloud auth login --no-launch-browser` in WSL), complete the SSO + 2FA in your browser, then retry the binding command.

### 2. Confirm the bucket allows fine-grained ACLs

```bash
gcloud storage buckets describe gs://your-bucket-name \
  --format="yaml(iam_configuration)"
```

Required state:

```yaml
iam_configuration:
  uniform_bucket_level_access:
    enabled: false              # or key absent
  public_access_prevention: inherited   # NOT 'enforced'
```

If UBLA is on, switch to fine-grained:

```bash
gcloud storage buckets update gs://your-bucket-name \
  --no-uniform-bucket-level-access
```

GCP only allows toggling UBLA off within 90 days of enabling it; after that, the bucket is locked into UBLA and the plugin's current "make object briefly public" approach cannot work on it. See [Alternative if Public Access is Forbidden](#alternative-if-public-access-is-forbidden) below.

If PAP is `enforced` on the bucket:

```bash
gcloud storage buckets update gs://your-bucket-name \
  --no-public-access-prevention
```

If PAP is enforced by an **organization policy** (not just on the bucket), an Org Admin must add an exception for this bucket — you cannot override an org policy from the bucket alone.

### 3. Smoke test as a non-admin Workspace user

Have one of the affected users run this on their machine — *not* the project owner. This proves the same operations the plugin performs work for that account:

```bash
echo "joplin smoke test" > /tmp/joplin_smoke.txt

gcloud storage cp /tmp/joplin_smoke.txt gs://your-bucket-name/joplin_smoketest.txt
gsutil acl ch -u AllUsers:R gs://your-bucket-name/joplin_smoketest.txt
curl -sI https://storage.googleapis.com/your-bucket-name/joplin_smoketest.txt | head -1
gcloud storage rm gs://your-bucket-name/joplin_smoketest.txt
```

Expected output:

- `cp` exits 0 → IAM upload permission is present.
- `acl ch` exits 0 → fine-grained ACLs allowed and PAP not enforced.
- `curl` returns `HTTP/2 200` → the Docs API will be able to fetch images during insert.
- `rm` exits 0 → cleanup will work.

Once all four pass, image sync will work for that user. They do **not** need to re-run the plugin's OAuth flow — IAM is enforced server-side at request time using the existing access token.

## What does *not* fix this

These are common false leads:

- **Re-running OAuth for the failing user.** The scope already includes `devstorage.full_control`. Adding new IAM does not require new tokens.
- **Sharing a Google Drive folder with the user.** Image sync uses GCS, not Drive.
- **Granting access to the GCP project (e.g. `Project Viewer`).** That alone doesn't grant write/ACL access on the bucket. You can grant `Storage Object Admin` at project level instead of bucket level if you prefer, but the bucket-level binding above is more scoped.
- **Adding the user as a Workspace member.** Workspace membership and GCP IAM are separate systems.

## How to debug if it still doesn't work

The push pipeline swallows GCS errors:

```ts
// commands/pushNote.ts
try {
  const imageResult = await processImages(j, auth, storage, gcsBucketName, imageRanges);
  ...
} catch {
  // Image processing failed; continue without images
}
```

So the user's Joplin UI will not show what went wrong. To get the underlying error:

1. **Run the smoke test above on the affected user's machine.** This will surface the exact 4xx response from GCS without involving Joplin at all. The error message tells you which guardrail you're hitting:
   - `403` on `cp` → IAM not granted to that user (re-check `domain:` vs the user's actual email domain).
   - `400 Cannot use ACL API ... uniform bucket-level access is enabled` → UBLA still on.
   - `412 Public access prevention is enforced` → PAP still enforced (possibly via org policy).
2. **Confirm the user's email domain matches the IAM binding.** A `domain:` binding only matches the Workspace's primary and verified secondary domains. A user signed in with `@your-domain.io` is not covered by a binding to `@your-domain.com`.
3. **Confirm the user's plugin is on a recent build** (one that uses `getGCSBucketNameAsync`). Older builds read the bucket name from `.env` only, which won't exist on a freshly installed plugin.

## Alternative if public access is forbidden

If your org policy forbids public Cloud Storage objects (increasingly common in regulated environments), the plugin's current ACL-based flow cannot be made to work — there is no IAM grant that overrides PAP for `allUsers`. Two design changes would sidestep the problem:

1. **Signed URLs** (V4): generate a short-lived signed URL per upload and pass that to the Docs API. Requires either a service account key bundled with the plugin, or `iam.serviceAccountTokenCreator` on each user. The image is never publicly readable.
2. **Drive instead of GCS**: upload to Drive with `webContentLink` sharing. Workspace policies often block external sharing on Drive too — this is exactly why the plugin moved to GCS originally (see [[Image Sync Implementation]] → "Challenge 1").

Both are non-trivial code changes. Open an issue if you need this and we'll prioritize.

## See also

- [[Image Sync Implementation]] — How the GCS upload + insert + cleanup is actually wired up.
- [[Image API Testing Report]] — Standalone scripts for testing GCS / Docs API outside the plugin sandbox.
