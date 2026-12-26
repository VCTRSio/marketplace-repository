# Contributing to the VCTRbase Marketplace

Publishing is a **pull request**. Fork this repo, add your files, open a PR against `main`.
The review CI (`.github/workflows/review.yml`) runs `tools/validate.php` on your submission;
a VCTRSio maintainer reviews and merges. **Merge = published** — the app picks it up on its
next catalog fetch.

## Publish a plugin

1. **Fork** this repository.
2. **Add** `plugins/<slug>/manifest.json` where `<slug>` matches the manifest's `slug`
   (pattern `^[a-z0-9-]+$`). Validate it against `schema/manifest.schema.json`.
   - Required: `slug`, `name`, `version` (semver), `engines.vctrbase`, and an
     `artifact` object with `url` (the hosted ZIP) and `digest` (its sha256 hex).
   - Optional: `uiMode`, one of `declarative`, `native` or `hybrid`. Leave it out if the UI is
     an ES module.
   - Host the artifact ZIP yourself (e.g. a GitHub Release asset) at `artifact.url`.
3. **Append** your slug to `index.json` `plugins[]` (`{ slug, featured, order }`). It must
   appear exactly once.
4. **Open a PR.** Fix any CI failures until `tools/validate.php` reports `PASS <slug>`.

### Declarative vs. trusted (signed)

- **Declarative** (no `provider`): no signature needed. Lowest privilege; installed as-is.
  Do not add `artifact.signature` or `artifact.keyId`: CI rejects them.
- **Trusted** (has `provider`): you must be an onboarded publisher. Add `artifact.signature`
  and `artifact.keyId`, sign the ZIP with your private key:

  ```bash
  php tools/sign.php my-plugin.zip /path/to/your.privkey.b64
  # prints the sha256 -> use it as artifact.digest
  # copy the contents of my-plugin.zip.sig -> artifact.signature
  # your keyId (from trusted-keys.json) -> artifact.keyId
  ```

  CI checks that your key is in `trusted-keys.json` and not revoked. It does not download the
  ZIP, so check the signature yourself:

  ```bash
  php tools/validate.php plugins/<slug> --artifact-dir /path/to/zip-folder
  ```

  The app checks it again at install and refuses a ZIP that does not match. See the §3.2
  admission rule in [README.md](README.md).

A key in `trusted-keys.json` lets VCTRbase verify and install your plugin. It does not make the
key first-party: VCTRbase keeps that list separately. The plugin's `provider` runs only when the
plugin is signed with a first-party key. With any other key the plugin still installs, but its
`provider` does not run, so do not rely on server-side PHP.

### Browser code

An ES-module UI has a default export with `mount(el, host, props)`, which returns an unmount
function.

- `host` provides `React`, `ReactDOM`, `ui`, `icons`, `toast`, `useDataSource` and `version`.
  Do not bundle React.
- **`route()` is not available in the browser**, and `host` has no router. Use literal paths,
  such as `/api/v1/your-plugin/items`.

## Onboard a publisher key

To become a trusted publisher, open a **separate PR** that adds one entry to
`trusted-keys.json` `keys[]`:

```json
{ "publisher": "Your Name", "keyId": "yourname-ed25519-2026", "algo": "ed25519",
  "publicKey": "<base64 raw Ed25519 public key>", "url": "https://your.site", "addedAt": "YYYY-MM-DD" }
```

Generate a keypair with the app's `php artisan plugin:keygen --json` (or any Ed25519 tool
producing base64 raw keys). **Never commit a private key** — `.gitignore` excludes
`*.privkey.b64` and `*.keypair.json`. These PRs get a `publisher-onboarding` label and extra
maintainer scrutiny. To revoke a key, add its `keyId` to `trusted-keys.json` `revocations`.

## Local checks before you PR

```bash
bash tests/run-validate.sh                 # self-test fixtures
php tools/validate.php plugins             # validate all real submissions
```
