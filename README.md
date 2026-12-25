# blood-acme

Pure-Blood ACME v2 ([RFC 8555](https://datatracker.ietf.org/doc/html/rfc8555) / Let's Encrypt) automatic TLS certificate client.

> [!WARNING]
> **Early pre-alpha and unaudited.** Built for **Blood `0.0.22`** (pre-alpha; no backwards-compatibility guarantee before 1.0). Blood's cryptography and TLS packages (`std.crypto`, `pkg/tls`, `pkg/http`) and `blood-acme`'s pure-Blood NIST P-256 implementation have **not** been independently audited — **do not use in production**.

## Features

- **Full ACME v2 (RFC 8555) client lifecycle:**
  - Directory discovery (`GET /directory`, defaults to Let's Encrypt staging)
  - Anti-replay nonce management (`HEAD newNonce`, automatic `Replay-Nonce` caching across all responses, and automatic `badNonce` retry with configurable ceiling)
  - ES256 (NIST P-256 / RFC 6979 deterministic ECDSA) account key generation, PKCS#8/SEC 1 PEM persistence, and in-memory key wiping (`volatile_zero`)
  - Flattened JWS JSON Serialization (RFC 7515 §7.2.2 / RFC 8555 §6.2) with embedded `jwk` (for `newAccount`), `kid` (post-registration), empty-payload POST-as-GET (RFC 8555 §6.3), and generic `sign_jws_with` callback for custom algorithms (such as RS256)
  - Account registration/lookup (`newAccount`), certificate orders (`newOrder`), authorization & challenge inspection, challenge triggering, `Retry-After`-aware polling (delay-seconds and IMF-fixdate HTTP dates), PKCS#10 CSR finalization, PEM certificate chain download (`Accept: application/pem-certificate-chain`), and certificate revocation (`revokeCert`)
- **HTTP-01 & DNS-01 challenges (RFC 8555 §8.1 / §8.3 / §8.4):**
  - RFC 7638 canonical JWK thumbprint (EC P-256/P-384 and RSA)
  - HTTP-01 key authorization, strict path-traversal-safe token validation, `Http01FileResponder` (writes `<webroot>/.well-known/acme-challenge/<token>`), `Http01Store`, and `Http01App` (`http.App` layer for serving HTTP-01 challenges directly with Blood's `pkg/http`)
  - DNS-01 key authorization SHA-256 digest (`base64url(SHA-256(key_authorization))`) and `_acme-challenge.<domain>` record name helper (wildcard-aware; DNS publishing is left to the caller)
- **PKCS#10 CSR builder (RFC 2986) & X.509 renewal helper:**
  - Pure ASN.1 DER encoder/decoder and PKCS#10 CSR builder with Subject CN and DNS / IPv4 / IPv6 SAN extensions, plus CSR self-signature verification
  - Pure X.509 `notBefore`/`notAfter` and DNS SAN parser (`UTCTime` & `GeneralizedTime`) with renewal decision helpers (`needs_renewal`, `remaining_seconds`, `cert_needs_renewal_now`, defaulting to 30 days remaining)
- **Zero `unsafe`, zero FFI, explicit minimal capabilities:**
  - `acme.core` (`pkg/core`) declares `caps: []` and depends only on `std`
  - `acme` declares explicit minimal capabilities and routes all HTTP traffic through Blood's `http.Client` service seam so callers can test completely offline

## Installation

Add `blood-acme` to your Blood `0.0.22` project:

```sh
blood pkg add github:travisjeffery/blood-acme@v0.1.0
```

If you only need the zero-capability pure protocol, crypto, JWS/JWK, DER/CSR, PEM, challenge, and X.509 renewal library (`caps: []`, zero external dependencies):

```sh
blood pkg add github:travisjeffery/blood-acme@v0.1.0 --path pkg/core
```

Because `acme` depends on Blood's first-party `http` package, add its transitive capability grants to your `workspace.blood` (or `package.blood` if not using a workspace) and run `blood pkg lock`:

```blood
grants: [
    Grant { via: ["http", "schedule"], caps: [.Clock] }
    Grant { via: ["http", "tls"], caps: [.Fs] }
    Grant { via: ["http", "tls.io"], caps: [.Fs, .Net] }
]
```

## Usage

All examples default to **Let's Encrypt Staging** (`acme.LETS_ENCRYPT_STAGING_URL` = `https://acme-staging-v02.api.letsencrypt.org/directory`). Switch to `acme.LETS_ENCRYPT_PRODUCTION_URL` only after testing against staging.

### Pure `acme.core` (`caps: []`): JWK thumbprint, challenges, CSR, and renewal check

```blood
let key: acme.core.P256Key = acme.core.P256Key.from_array([0x2au8; 32])?
defer key.wipe()

let jwk: acme.core.Jwk = acme.core.Jwk.from_p256_key(key)
let thumbprint: str = jwk.thumbprint_b64()?

let token: str = "evaGxfADs6pSRb2LAv9IZf17Dt3juxGJ-PCt92wr-oA"
let key_auth: str = acme.core.key_authorization(token, jwk)?
let dns_name: str = acme.core.dns01_record_name("*.example.com")?
let dns_txt: str = acme.core.dns01_digest(token, jwk)?

let csr_req: acme.core.CsrRequest = acme.core.CsrRequest.for_dns_names(
    ["example.com", "www.example.com"],
    true,
)
let csr_der: Vec<u8> = acme.core.build_csr_p256(csr_req, key)?
let verified: acme.core.ParsedCsr = acme.core.verify_csr_p256_der(csr_der.view_of())?

// Decide renewal (default window: 30 days = 2_592_000 seconds)
let cert_info: acme.core.CertInfo = acme.core.parse_cert_pem(existing_pem)?
let should_renew: bool = acme.core.needs_renewal(cert_info, now_unix_seconds)
```

### ACME v2 issuance workflow (HTTP-01 + Let's Encrypt staging default)

```blood
// 1. Load or generate and persist an ES256 account key
let account_key: acme.core.P256Key = acme.load_or_generate_key("/etc/acme/account.key.pem")?
defer account_key.wipe()

// 2. Configure client (defaults to Let's Encrypt staging)
let cfg: acme.ClientConfig = acme.ClientConfig.default()
let client: acme.Client = acme.Client.new(move cfg, account_key)
defer client.wipe()

// 3. Register (or fetch existing) account
let account: acme.core.Account = client.register_account(acme.core.AccountOptions {
    contacts: ["mailto:ops@example.com"],
    terms_of_service_agreed: true,
})?

// 4. Create an order and solve HTTP-01 challenges
let order: acme.core.Order = client.new_order([acme.core.Identifier.dns("example.com")])?
let responder: acme.Http01FileResponder = acme.Http01FileResponder.new("/var/www/html")

for authz_url in order.authorizations {
    let authz: acme.core.Authorization = client.get_authorization(authz_url)?
    if authz.http01_challenge() is .Some(ch) {
        let key_auth: str = client.key_authorization(ch.token)?
        responder.publish(ch.token, key_auth)?
        defer { let _ = try responder.remove(ch.token) }

        let _ = client.respond_challenge(ch.url)?
        let _ = client.poll_authorization(authz_url)?
    }
}

// 5. Wait for order readiness, generate a domain CSR, finalize, and download the PEM chain
let ready: acme.core.Order = client.poll_order(order.url, false)?
let domain_key: acme.core.P256Key = acme.generate_p256_key()?
defer domain_key.wipe()
acme.save_key_pem("/etc/acme/example.com.key.pem", domain_key)?

let csr_der: Vec<u8> = acme.core.build_csr_p256(
    acme.core.CsrRequest.for_dns_names(["example.com"], true),
    domain_key,
)?
let _ = client.finalize_order(ready.finalize, csr_der.view_of(), ready.url)?
let valid: acme.core.Order = client.poll_order(order.url, true)?
if valid.certificate is .Some(cert_url) {
    let cert_pem: str = client.download_certificate(cert_url)?
    acme.save_cert_pem("/etc/acme/example.com.fullchain.pem", cert_pem)?
}
```

### Runnable Example

The `examples/basic` workspace member demonstrates key generation, JWK thumbprints, HTTP-01/DNS-01 key authorization, PKCS#10 CSR build/verification, and JWS signing (and optionally fetches the live Let's Encrypt staging directory when passed `--staging-directory`):

```sh
blood build acme_example.main -o ./acme-example
./acme-example
./acme-example --staging-directory
```

## API Overview

### `acme.core` (`pkg/core`, `caps: []`)

| Module | Key Public Items |
|---|---|
| `base64url.blood` | `base64url_encode`, `base64url_encode_into`, `base64url_decode`, `is_valid_base64url` |
| `p256.blood` | `P256Key` (`from_array`, `from_bytes`, `public_uncompressed`, `public_xy`, `sign_digest_raw`, `sign_message_raw`, `sign_digest_der`, `sign_message_der`, `to_pkcs8_der`, `to_pkcs8_pem`, `from_pkcs8_der`, `from_sec1_der`, `from_pem`, `wipe`), `p256_scalar_valid`, `p256_point_valid`, `p256_verify_*`, `ecdsa_raw_to_der`, `ecdsa_der_to_raw` |
| `jwk.blood` | `Jwk` (`.Ec`, `.Rsa`, `from_p256_key`, `from_p256_uncompressed`, `from_rsa_bytes`, `canonical_json`, `thumbprint`, `thumbprint_b64`, `to_p256_uncompressed`) |
| `jws.blood` | `FlattenedJws`, `ProtectedHeader`, `KidHeader`, `build_protected_header_jwk`, `build_protected_header_kid`, `sign_jws_with`, `sign_jws_jwk`, `sign_jws_kid`, `parse_protected_header`, `verify_jws_es256` |
| `der.blood` | `DerReader`, `DerItem`, `der_open`, `der_close`, `der_push_tlv`, `der_push_uint`, `der_push_bit_string`, `der_push_oid`, `der_read_uint`, `der_read_bit_string` |
| `pem.blood` | `PemBlock`, `pem_encode`, `pem_decode`, `pem_decode_all` |
| `csr.blood` | `SanEntry`, `CsrRequest`, `ParsedCsr`, `build_csr_info_der`, `build_csr_with`, `build_csr_p256`, `csr_to_pem`, `verify_csr_p256_der` |
| `challenge.blood` | `validate_challenge_token`, `key_authorization`, `key_authorization_p256`, `http01_path`, `http01_extract_token`, `dns01_digest`, `dns01_digest_p256`, `dns01_record_name` |
| `x509.blood` | `CertInfo`, `DEFAULT_RENEWAL_WINDOW_SECONDS`, `parse_x509_time`, `parse_cert_der`, `parse_cert_pem`, `remaining_seconds`, `needs_renewal`, `pem_needs_renewal` |
| `types.blood` | `LETS_ENCRYPT_STAGING_URL`, `LETS_ENCRYPT_PRODUCTION_URL`, `Directory`, `Identifier`, `Account`, `AccountOptions`, `Order`, `Authorization`, `Challenge`, `Problem`, `ProblemKind`, `RevocationReason`, `RetryAfter`, `parse_*`, `encode_*`, `parse_retry_after`, `parse_link_rel` |
| `state.blood` | `OrderTracker`, `order_transition_valid`, `authorization_transition_valid`, `challenge_transition_valid` |
| `error.blood` | `Error` |

### `acme` (root package)

| Module | Key Public Items |
|---|---|
| `client.blood` | `ClientConfig`, `Client` (`new`, `with_account_url`, `fetch_directory`, `fetch_nonce`, `register_account`, `new_order`, `get_order`, `get_authorization`, `respond_challenge`, `poll_authorization`, `finalize_order`, `poll_order`, `download_certificate`, `revoke_certificate`, `key_authorization`, `dns01_value`, `wipe`) |
| `key.blood` | `LETS_ENCRYPT_STAGING_URL`, `LETS_ENCRYPT_PRODUCTION_URL`, `generate_p256_key`, `save_key_pem`, `load_key_pem`, `load_or_generate_key`, `save_cert_pem`, `load_cert_pem`, `cert_needs_renewal_now` |
| `responder.blood` | `Http01FileResponder`, `Http01Store`, `http01_response_for_path`, `Http01App` (`http.App` layer) |
| `error.blood` | `Error` |

## Architecture

`blood-acme` is organized as a Blood workspace with strict capability boundaries:

- **`pkg/core` (`acme.core`, `caps: []`):** All pure cryptographic, encoding, parsing, challenge computation, X.509 renewal math, and RFC 8555 state-machine logic lives here with zero external dependencies and zero host capabilities.
- **Root package (`acme`):** Thin, effectful ACME v2 client, OS key generation/persistence, and HTTP-01 responders. All network operations depend solely on Blood's `http.Client` service (`needs { http.Client }`), allowing callers to plug in `http.Client.Host`, `http.ClientFetch`, or a deterministic in-memory stub/fake ACME server without touching sockets.
- **`examples/basic` (`acme-examples`):** Runnable example binaries live in a separate workspace member so downstream consumers fetching the library package are never forced to grant binary capabilities.

## Capabilities Required

| Package | `caps` | Why |
|---|---|---|
| `acme.core` (`pkg/core`) | `[]` | Pure computation over `std` only; zero I/O, zero clocks, zero randomness, zero FFI, zero `unsafe`. |
| `acme` (root) | `[.Clock, .Fs, .Net, .Process, .Random, .Scheduler]` | Direct usage: `.Net` (HTTPS via `http.Client`), `.Clock` (`Retry-After` polling, `cert_needs_renewal_now`), `.Random` (`generate_p256_key`), `.Fs` (key/cert PEM storage, `Http01FileResponder`). `.Process` and `.Scheduler` are passed through solely because Blood's first-party `http` manifest declares them; `acme` itself never requests `std.sys.Process` or `std.tasks.*`. |
| `acme-examples` (`examples/basic`) | `[.Clock, .Env, .Fs, .Net, .Process, .Random, .Scheduler, .Stdio]` | Adds `.Env` and `.Stdio` for CLI arguments and terminal output. |

## Testing & Verification

```sh
blood check
blood lint src/ pkg/core/src/ examples/basic/src/
BLOOD_NO_VERDICT_CACHE=1 blood test
blood build acme_example.main -o /tmp/acme-example
```

The test suite includes:
- **Standards test vectors:** RFC 4648 base64url, RFC 6979 Appendix A.2.5 deterministic P-256 ECDSA (`"sample"` and `"test"`), RFC 7638 §3.1 JWK thumbprint, and RFC 8555 directory/order/authorization/challenge/problem+json examples.
- **Differential cross-checks against Blood's `pkg/tls`:** Verifies P-256 public key derivation, RFC 6979 ECDSA DER signatures, and X.509 certificate validity/SAN extraction match `pkg/tls` byte-for-byte.
- **End-to-end offline fake ACME v2 server (`src/client_tests.blood`):** Implements a stateful RFC 8555 server over `http.Client` that verifies real ES256 JWS signatures, enforces single-use nonces, injects `badNonce` faults, checks POST-as-GET empty payloads, verifies submitted PKCS#10 CSRs, issues real X.509 PEM chains, tests `Retry-After` polling via `std.sys.Clock.Test`, and verifies revocation and error paths.
- **Model checking & property testing (`pkg/verify` in `pkg/core/src/spec_tests.blood`):** Exhaustive BFS `verify.spec` model checking of the RFC 8555 §7.1.6 order lifecycle with a `verify.breaks` mutation gate, plus randomized `verify.property` round-trip tests for base64url, DER integers, PEM blocks, and ECDSA raw/DER signature codecs.

## License

MIT — Copyright (c) 2026 Travis Jeffery. See [LICENSE](LICENSE).
