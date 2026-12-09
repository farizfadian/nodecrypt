# CLAUDE.md - Complete Development Context for NodeCrypt

> **IMPORTANT**: This file contains ALL context needed for Claude AI to understand and work on NodeCrypt.

---

## Project Summary

**NodeCrypt** is a Jasypt-like encryption library for Node.js, part of a cross-language encryption family.

```
Owner       : Fariz Fadian (github.com/farizfadian)
Repository  : github.com/farizfadian/nodecrypt
Language    : TypeScript / Node.js 18+
License     : MIT
Package     : nodecrypt-jasypt (npm)
Dependencies: ZERO (uses Node.js built-in crypto)
Created     : December 2024
Status      : ✅ PUBLISHED & TESTED (v1.0.1)
Install     : npm i nodecrypt-jasypt
Registry    : npm (npmjs.com/package/nodecrypt-jasypt)
Release     : Auto-publish via GitHub Actions on tag push (v*)
Auth        : OIDC Trusted Publishing (no token, no rotation) — see "Publishing / Authentication"
```

---

## Cross-Language Family (ALL SAME ENC() FORMAT!)

| Project | Repository | Language | Package |
|---------|-----------|----------|---------|
| GoCrypt | github.com/farizfadian/gocrypt | Go 1.21+ | Go module |
| PyCrypt | github.com/farizfadian/pycrypt | Python 3.8+ | pycrypt-jasypt (PyPI) |
| **NodeCrypt** | github.com/farizfadian/nodecrypt | **Node.js 18+** | **nodecrypt-jasypt (npm)** |
| PHPCrypt | github.com/farizfadian/phpcrypt | PHP 8.1+ | farizfadian/phpcrypt (Packagist) |
| RustCrypt | github.com/farizfadian/rustcrypt | Rust (MSRV 1.75) | rustcrypt-jasypt (crates.io) |
| JavaCrypt | github.com/farizfadian/javacrypt | Java 8+ | io.github.farizfadian:javacrypt (Maven Central) |
| Jasypt | jasypt.org | Java | org.jasypt (Maven) |

**ALL USE JasyptEncryptor FOR CROSS-LANGUAGE COMPATIBILITY!**

The six family libraries (Go, Python, Node, PHP, Rust, Java) are designed to share all three modes (`Encryptor`,
`JasyptEncryptor`, `JasyptStrongEncryptor`) byte for byte. "Cross-language tested" under Publish & Release Status
records which pairs have actually been run. Real Java Jasypt reads only the `JasyptEncryptor`
(PBEWithMD5AndDES) mode, so a Java app that needs the other two modes uses JavaCrypt. JavaCrypt needs no OpenSSL
legacy provider for DES. JavaCrypt v1.0.0 has been on Maven Central since 8 Dec 2026.

---

## Project Structure

```
nodecrypt/
├── src/
│   ├── index.ts            # Package exports (all classes + utils)
│   ├── encryptor.ts        # AES-256-GCM (Encryptor) - NOT Java compatible
│   ├── jasypt-compat.ts    # JasyptEncryptor + JasyptStrongEncryptor
│   ├── config-loader.ts    # Load .env, JSON with auto-decrypt
│   ├── cli.ts              # CLI tool (nodecrypt command)
│   └── utils.ts            # isEncrypted(), ENC_PREFIX, ENC_SUFFIX, ENC_PATTERN
├── tests/
│   ├── encryptor.test.ts       # AES-256-GCM tests
│   ├── jasypt-compat.test.ts   # Jasypt compatibility tests
│   └── config-loader.test.ts   # Config loader tests
├── .github/workflows/
│   ├── ci.yml              # Test on Node 18/20/22/24/26 x Ubuntu/macOS/Windows
│   └── release.yml         # npm publish on tag push (via OIDC trusted publishing, no token)
├── package.json            # nodecrypt-jasypt, engines: >=18
├── tsconfig.json           # target: ES2020, strict: true
├── tsup.config.ts          # Build CJS + ESM + DTS
├── jest.config.js          # ts-jest, auto OpenSSL legacy provider
└── README.md
```

---

## Three Encryptors

| Class | Algorithm | Java Compatible? | When to Use |
|-------|-----------|------------------|-------------|
| `Encryptor` | AES-256-GCM | NO | New Node.js-only projects |
| `JasyptEncryptor` | PBEWithMD5AndDES | YES | Cross-language config sharing |
| `JasyptStrongEncryptor` | PBEWithHmacSHA256AndAES_256 (family layout) | **NO** (see Known Issue 4) | Sharing with GoCrypt/PyCrypt/PHPCrypt/RustCrypt |

### Constructor Signatures

```typescript
// AES-256-GCM (Node.js only)
new Encryptor(password: string, options?: { iterations?: number, saltSize?: number, keySize?: number })

// Jasypt default (Java compatible) - PBEWithMD5AndDES
new JasyptEncryptor(password: string, options?: { iterations?: number })

// Family "strong" layout (NOT Java compatible) - AES-256-CBC with PBKDF2, IV derived
new JasyptStrongEncryptor(password: string, options?: { iterations?: number, saltSize?: number })
```

### Common Methods (all three encryptors)
```typescript
encrypt(plaintext: string): string              // Returns base64
encryptWithPrefix(plaintext: string): string    // Returns ENC(base64)
decrypt(encoded: string): string                // Decrypts base64
decryptPrefixed(value: string): string          // Decrypts ENC(base64)
decryptMap(obj: Record<string, string>): Record<string, string>  // Decrypt all ENC() values
decryptAllInString(input: string): string       // Decrypt all ENC() in a string
```

---

## Commands

```bash
# Install dependencies
npm install

# Build (CJS + ESM)
npm run build

# Test
npm test

# Test with coverage
npm run test:coverage

# CLI usage
node dist/cli.js encrypt -p password -v "secret"
node dist/cli.js encrypt -p password -v "secret" --jasypt
node dist/cli.js decrypt -p password -v "ENC(xxx)"
node dist/cli.js encrypt-file -p password -i .env.plain -o .env.encrypted

# CLI env var: NODECRYPT_PASSWORD
```

---

## API Reference

```typescript
import {
  Encryptor,
  JasyptEncryptor,
  JasyptStrongEncryptor,
  ConfigLoader,
  isEncrypted,
  ENC_PREFIX,
  ENC_SUFFIX,
} from 'nodecrypt-jasypt';

// Jasypt compatible (for Java / cross-language)
const enc = new JasyptEncryptor(password);
const encrypted = enc.encryptWithPrefix(plaintext);   // ENC(...)
const plaintext = enc.decryptPrefixed('ENC(...)');
const decryptedMap = enc.decryptMap(configObj);
const decryptedStr = enc.decryptAllInString(configStr);

// Config loading
const loader = new ConfigLoader(password);
const config = loader.loadEnvFile('.env');
loader.setToEnv('.env');  // Set to process.env
```

---

## OpenSSL Legacy Provider (CRITICAL)

### The Problem
JasyptEncryptor uses DES-CBC (PBEWithMD5AndDES). Starting with Node.js 17+ (which uses OpenSSL 3.0), DES is disabled by default.

### Solution: `--openssl-legacy-provider`
- **Node 18+**: Requires `--openssl-legacy-provider` flag to enable DES
- **Node 16 and below**: Uses OpenSSL 1.1, does NOT need/support this flag (Node 16 is EOL)

### jest.config.js Auto-Detection
The jest config automatically detects Node version and sets the flag:
```javascript
const nodeMajor = parseInt(process.version.split('.')[0].slice(1), 10);
if (nodeMajor >= 17 && !process.env.NODE_OPTIONS?.includes('--openssl-legacy-provider')) {
  process.env.NODE_OPTIONS = (process.env.NODE_OPTIONS || '') + ' --openssl-legacy-provider';
}
```

### CI Configuration
```yaml
env:
  NODE_OPTIONS: --openssl-legacy-provider
```

### Error Message Without the Flag (since 1.0.1)
OpenSSL's own error (`error:0308010C:digital envelope routines::unsupported`) does not mention the flag.
`src/jasypt-compat.ts` (`withLegacyProviderHint`) rethrows it with the fix in the message and keeps
`code = 'ERR_OSSL_EVP_UNSUPPORTED'`. `decryptMap()` and `decryptAllInString()` rethrow this one error instead of
swallowing it, because no value can be decrypted without DES. Other decrypt errors are still swallowed (value kept).

### Gotcha: Running a Single Jest File
`jest.config.js` sets `NODE_OPTIONS` after the main jest process has started, and OpenSSL reads providers only at
process start. `npm test` (two files) runs tests in fresh workers, which inherit the flag. `npx jest <one file>`
runs in-band in the main process, so every DES test fails with `0308010C`. Run single files with the flag set first:
`NODE_OPTIONS=--openssl-legacy-provider npx jest tests/jasypt-compat.test.ts`.

---

## Known Issues & Fixes Applied

### 1. DES Wrong Password - Flaky Test
DES-CBC has NO integrity check (unlike AES-GCM). Decrypting with wrong password may:
1. Throw due to invalid PKCS5 padding (most common)
2. Produce garbage output that happens to have valid padding (rare)

**Fix**: Use try/catch - if it throws, expected; if it doesn't throw, verify result != original.

### 2. Node 16 Dropped from CI
Node 16 is EOL (Sep 2023) and crashes with `--openssl-legacy-provider` flag. CI tests Node 18/20/22/24/26. `package.json` engines set to `>=18.0.0`.
Node 18 and 20 are EOL but stay in the matrix while engines promises `>=18`; dropping them means raising
`engines`, which is a breaking change (v2.0), so it is Fariz's call.

### 3. NPM Publish Uses OIDC Trusted Publishing (No Token)
Publishing is authenticated via **OIDC trusted publishing** — there is **NO `NPM_TOKEN` secret**.
npm verifies a short-lived, workflow-specific identity issued by GitHub Actions instead of a
stored token. See the "Publishing / Authentication" section below for the full setup.

### 4. JasyptStrongEncryptor Is NOT Java Jasypt Compatible (verified 19 Nov 2026)
Tested against real Java Jasypt 1.9.3 (`org.jasypt:jasypt:1.9.3`, Java 25): fails in both directions.
- NodeCrypt (and the whole family): PBKDF2-HMAC-SHA256 derives 48 bytes, key = [0..32], **IV = [32..48]**,
  output `base64(salt ‖ ciphertext)`.
- Java Jasypt `PBEWITHHMACSHA256ANDAES_256`: needs an IV generator, normally `RandomIvGenerator` (with
  `NoIvGenerator` Jasypt cannot even round-trip itself), output `base64(salt ‖ random IV ‖ ciphertext)`.
- The key is identical; only the IV placement differs. Inserting the derived IV after the salt makes a NodeCrypt
  value readable by Java.
- `JasyptStrongEncryptor.decrypt(javaValue)` does **not** throw: it returns 16 garbage bytes + the plaintext.
- This is the family layout (documented the same way in rustcrypt's CLAUDE.md). Moving to Java's layout breaks
  existing ciphertext and must be a coordinated change across all six family libraries. A dual-layout decrypt would need
  an explicit option, because CBC without a MAC cannot reliably auto-detect the layout.
- Repo tests only round-trip Node→Node, which is why this was never caught. `JasyptEncryptor` now has
  real Java vectors in `tests/jasypt-compat.test.ts`.

### 5. ConfigLoader Is AES-256-GCM Only, and Silent on Failure
`ConfigLoader` always uses `Encryptor`, so Jasypt ENC() values (DES or strong) are not decrypted. Any value it
cannot decrypt, including with a wrong password, is kept as the literal `ENC(...)` with no error. Documented in
README with a fail-fast `isEncrypted()` check. RustCrypt's `ConfigLoader<E = Encryptor>` is the family precedent if
this is ever made encryptor-agnostic.

---

## CI/CD

### CI Matrix (ci.yml)
- **Node versions**: 18, 20 (EOL, kept for `engines >=18`), 22, 24 (Maintenance LTS), 26 (Active LTS)
- **OS**: ubuntu-latest, windows-latest, macos-latest
- **Total**: 15 test combinations; lint and build jobs run on Node 24
- **Actions**: `checkout@v7`, `setup-node@v7`, `upload-artifact@v7` (all node24 runtime; v4 triggered
  "Node.js 20 is deprecated" warnings)

### Release (release.yml)
- Triggered on `v*` tag push
- Runs tests on Node 24 + ubuntu, then publishes on Node 24 (setup-node's OIDC recipe), dependency cache disabled
  (`package-manager-cache: false`) to avoid cache poisoning; GitHub Release via `softprops/action-gh-release@v3`
- Publishes to npm (`npm publish --access public`) via **OIDC trusted publishing**
- Creates GitHub Release
- Requires: `id-token: write` permission + npm >= 11.5.1 on the runner (NO token/secret)
- Provenance attestation is generated automatically

---

## Build Output

tsup builds two formats:
- `dist/index.js` (CommonJS)
- `dist/index.mjs` (ESM)
- `dist/index.d.ts` (TypeScript declarations)
- `dist/cli.js` (CLI binary entry point)

`nodecrypt version` prints `__NODECRYPT_VERSION__`, which `tsup.config.ts` fills from `package.json` at build time
(`define`). Do not hard-code the version in `src/cli.ts`: `npm version` only bumps `package.json`.

---

## 🔐 Publishing / Authentication (OIDC Trusted Publishing)

NodeCrypt publishes to npm using **OIDC trusted publishing** — there is **no `NPM_TOKEN`** and
nothing to rotate. (Migrated from token-based auth on 13 June 2026; the old `NPM_TOKEN` secret
and the 90-day renewal reminder are obsolete.)

### How it works
- On a `v*` tag push, GitHub Actions requests a short-lived OIDC identity token.
- That token proves "this is workflow `release.yml` from repo `farizfadian/nodecrypt`".
- npm trusts that identity (configured as a Trusted Publisher) and allows the publish.
- No long-lived secret is stored anywhere; the credential lives only for that single job.

### npm side (configured, status **Valid** since 19 Nov 2026)
npmjs.com/package/nodecrypt-jasypt/access → **Trusted Publisher** → GitHub Actions:
- Organization/user : `farizfadian`
- Repository        : `nodecrypt`
- Workflow filename : `release.yml`
- Environment       : (none)
- Allowed actions   : `Allow npm publish` checked, `Allow npm dist-tag` unchecked (`npm stage publish` is
  always allowed). npm marks direct publish "Not recommended" and suggests staged publishing. Switching would mean
  `npm stage publish` in release.yml plus a manual 2FA approval on npmjs.com for every release.

The first config (created 13 Jun 2026) expired unused and was recreated on 19 Nov 2026; v1.0.1 was the first OIDC
publish and validated it. Changing org, repo or workflow filename later means deleting the entry and creating a new
one, which then has to publish within 2 days (see Gotchas).

### Workflow side (release.yml)
The `release` job MUST have these permissions:
```yaml
permissions:
  contents: write   # for the "Create GitHub Release" step
  id-token: write   # REQUIRED for OIDC trusted publishing
```
…plus npm upgraded to >= 11.5.1 on the runner (`npm install -g npm@11`) and a plain
`npm publish --access public` with **no** `NODE_AUTH_TOKEN` / `secrets.NPM_TOKEN`.
Provenance is published automatically (no `--provenance` flag needed).

### Gotchas
- Do not use `npm install -g npm@latest` in release.yml. On 19 Nov 2026 npm 12 dropped Node 20 (`EBADENGINE`) and
  broke the first v1.0.1 run, which was then on Node 20. The release job now runs Node 24 and keeps npm pinned to
  major 11 (>= 11.5.1 for OIDC; supports Node ^20.17 || >=22.9). Change the Node version and the npm pin together.
- `setup-node@v7` no longer exports the dummy `NODE_AUTH_TOKEN` (`XXXXX-...`). If OIDC fails now, the error may
  look different from the E404 described below, so check the Trusted Publisher status on npmjs.com first.
- A tag push runs the release.yml **from the tagged commit**. Re-running a failed release does not pick up a workflow
  fix; the tag must point at a commit that contains the fix.
- Trusted Publisher fields are case-sensitive and must match the workflow exactly (org, repo, filename).
- `package.json` `repository.url` must match the GitHub repo URL.
- Trusted-publisher configs created after 20 May 2026 must explicitly select at least one allowed action.
- **A new trusted-publisher config must publish successfully within 2 days, or it expires** (status "Expired";
  it can no longer be edited; delete it and create a new one). Create or recreate it only when a release is ready to
  go out the same day.
- **`E404 Not Found - PUT .../nodecrypt-jasypt` on publish means OIDC failed.** npm then silently falls back to the
  placeholder `NODE_AUTH_TOKEN` (`XXXXX-...`) that `setup-node` writes. Check the Trusted Publisher status on npmjs.com
  first. A job re-run is enough once the config is fixed, because the workflow file itself was not the problem.
- `npm warn publish "bin[nodecrypt]" script name dist/cli.js was invalid and removed` shows up with npm 11 (locally
  too), but the v1.0.1 tarball still contains `bin` and the `nodecrypt` shim installs. Verify from the registry rather
  than trusting the warning.
- Right after a publish, `npm view` / `npm install pkg@<new>` can report `notarget` for a few minutes (CDN-cached
  metadata). `https://registry.npmjs.org/nodecrypt-jasypt/<version>` updates first. When testing in a scratch folder
  under the home directory, check that `require.resolve('nodecrypt-jasypt')` points into that folder; otherwise Node
  may resolve a copy from a `node_modules` further up.

---

## 📦 Publish & Release Status

| Item | Status |
|------|--------|
| Published | ✅ v1.0.1 on npm (1.0.0 on 2024-12-28, 1.0.1 on 2026-11-19) |
| Install | `npm i nodecrypt-jasypt` |
| CI | ✅ GitHub Actions (Node 18/20/22/24/26, multi-OS) |
| Release | ✅ Auto-publish on `git tag v*` + push |
| Auth | ✅ OIDC Trusted Publishing (no token, no 90-day rotation) |
| Cross-language tested | ✅ Automated since Dec 2026 by the family matrix (github.com/farizfadian/crypt-family-compat): all six family libraries against each other, three modes, both directions, plus Java Jasypt 1.9.3, each installed from its published release; CI on every push and weekly. As of 10 Dec 2026: NodeCrypt 1.0.1 against the current releases, 0 FAIL. Strong mode ↔ Java Jasypt ❌ (Known Issue 4), and the matrix checks it stays unreadable. Current results: the matrix badge and its README. PyCrypt 1.0.0 (yanked on PyPI) cannot read the family's default mode; README tells users to use 1.0.1+ |

### How to release a new version:
```bash
# 1. Bump version (creates a commit + matching vX.Y.Z tag)
npm version patch        # or: minor / major

# 2. Push the commit and the tag
git push origin main --follow-tags

# GitHub Actions (release.yml) then publishes to npm automatically via OIDC.
# No token needed — authentication is handled by OIDC trusted publishing.
```

---

## 📋 Full Context Reference

For complete cross-language context, see:
the maintainer's private family context document (`JASYPT-MULTI-LANGUAGE-CONTEXT.md`, kept outside this repository)

---

<p align="center"><b>An idea from <a href="https://github.com/farizfadian">Fariz</a> and made with love by <a href="https://claude.ai">Claude AI</a></b></p>
