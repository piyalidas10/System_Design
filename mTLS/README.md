# mTLS — Mutual TLS for Service-to-Service Security

> In ordinary TLS only the **server** proves its identity. In **mutual TLS (mTLS)** the **client also presents a certificate**, so both sides authenticate each other and the channel is encrypted.

## Table of Contents
1. [TLS vs mTLS](#1-tls-vs-mtls)
2. [The mTLS handshake](#2-the-mtls-handshake)
3. [Where mTLS is used](#3-where-mtls-is-used)
4. [Service mesh mTLS (Istio)](#4-service-mesh-mtls-istio)
5. [Workload identity: SPIFFE / SPIRE](#5-workload-identity-spiffe--spire)
6. [mTLS in OAuth (RFC 8705)](#6-mtls-in-oauth-rfc-8705)
7. [Certificate lifecycle](#7-certificate-lifecycle)
8. [mTLS vs alternatives](#8-mtls-vs-alternatives)
9. [Debugging with openssl / curl](#9-debugging-with-openssl--curl)
10. [Pitfalls](#10-pitfalls)
11. [Interview Q&A](#11-interview-qa)
12. [Key takeaways](#12-key-takeaways)
13. [Sources](#sources)

---

## 1. TLS vs mTLS

| | TLS (one-way) | mTLS (two-way) |
|---|---|---|
| Server authenticated | Yes (server cert) | Yes |
| Client authenticated | No (app-level login instead) | **Yes (client cert)** |
| Encryption + integrity | Yes | Yes |
| Typical use | Browser → website | Service ↔ service, B2B APIs, device ↔ cloud |
| Credential | Server certificate | Certificates on **both** sides |

```mermaid
flowchart LR
    subgraph TLS
      B1[Browser] -- verifies server cert --> S1[Server]
    end
    subgraph mTLS
      A[Service A<br/>client cert] <-- both verify each other<br/>against a trusted CA --> B[Service B<br/>server cert]
    end
```

Why it matters for a microservice estate: network position is no longer treated as proof of identity. A service inside the VPC still has to show a valid certificate — a core [Zero Trust](../Zero%20Trust/README.md) mechanism.

## 2. The mTLS handshake

TLS 1.3 flow with client authentication:

```mermaid
sequenceDiagram
    autonumber
    participant C as Client (Service A)
    participant S as Server (Service B)
    C->>S: ClientHello (versions, ciphers, key share)
    S-->>C: ServerHello (chosen cipher, key share)
    Note over C,S: Handshake traffic is now encrypted
    S-->>C: EncryptedExtensions
    S-->>C: CertificateRequest  ← server asks for a client cert
    S-->>C: Certificate (server cert chain)
    S-->>C: CertificateVerify (proof of private key)
    S-->>C: Finished
    C->>C: Validate server cert (chain, expiry, hostname/SAN, revocation)
    C->>S: Certificate (client cert chain)
    C->>S: CertificateVerify (signature with client private key)
    C->>S: Finished
    S->>S: Validate client cert (trusted CA, expiry, allowed identity)
    Note over C,S: Authenticated, encrypted application data
    C->>S: GET /api (over the mTLS channel)
```

The extra steps compared with one-way TLS: **CertificateRequest** from the server, then **Certificate + CertificateVerify** from the client. `CertificateVerify` proves the client really owns the private key (a copied certificate alone is useless).

## 3. Where mTLS is used

| Scenario | Why |
|---|---|
| Microservices / service mesh | Identity + encryption for east-west traffic with no app code |
| B2B / partner APIs | Strong client identity beyond API keys |
| Banking / open banking (FAPI) | Regulatory-grade client authentication |
| IoT / devices | Device certificate = device identity |
| Database / Kafka / etcd clusters | Peer-to-peer trust inside the cluster |
| OAuth clients | Client authentication and token binding (RFC 8705) |

## 4. Service mesh mTLS (Istio)

A mesh moves mTLS **out of application code** and into sidecar (or ambient) proxies. The control plane issues each workload a short-lived certificate and rotates it automatically.

Official Istio architecture diagram (control plane CA + proxies):

![Istio security architecture](https://istio.io/latest/docs/concepts/security/arch-sec.svg)

*Image: istio.io — Security concepts.*

Peer-authentication flow between two workloads:

![Istio mutual TLS authentication](https://istio.io/latest/docs/concepts/security/authn.svg)

*Image: istio.io — Security concepts.*

```mermaid
sequenceDiagram
    participant A as Service A
    participant PA as Envoy proxy A
    participant PB as Envoy proxy B
    participant B as Service B
    participant CA as istiod (CA)
    PA->>CA: CSR for workload identity
    CA-->>PA: Short-lived cert (identity: SPIFFE ID)
    PB->>CA: CSR
    CA-->>PB: Short-lived cert
    A->>PA: Plain HTTP (localhost)
    PA->>PB: mTLS (both verify certs)
    PB->>B: Plain HTTP (localhost)
```

Istio's `PeerAuthentication` policy controls the mode:

| Mode | Behaviour | Use |
|---|---|---|
| `PERMISSIVE` | Accepts both plaintext and mTLS | **Migration** phase |
| `STRICT` | Only mTLS | Target state |
| `DISABLE` | No mTLS | Special cases |

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system   # mesh-wide when in the root namespace
spec:
  mtls:
    mode: STRICT
```

Authentication says *who*; **`AuthorizationPolicy`** says *what that identity may do* (e.g. only `cluster.local/ns/shop/sa/cart` may call `GET /orders`).

## 5. Workload identity: SPIFFE / SPIRE

Certificates need an identity that is not an IP address. **SPIFFE** standardises it:

- **SPIFFE ID** — a URI such as `spiffe://example.org/ns/shop/sa/cart`.
- **SVID** (SPIFFE Verifiable Identity Document) — the credential proving the ID: **X.509-SVID** (cert, used for mTLS), **JWT-SVID** (token), and WIT-SVID.
- **Workload API** — local endpoint where a workload fetches its SVIDs and trust bundle with no secrets baked in.
- **SPIRE** — the reference implementation that attests workloads and issues short-lived SVIDs.

```mermaid
flowchart LR
    W[Workload] -- 1. Workload API (local socket) --> AG[SPIRE Agent]
    AG -- 2. attest workload<br/>(k8s SA, pod, node) --> W
    AG <--> SV[SPIRE Server / CA]
    SV -- 3. short-lived X.509-SVID --> AG
    AG -- 4. SVID + trust bundle --> W
    W -- 5. mTLS using SVID --> P[Peer workload]
```

Short lifetime (minutes–hours) plus automatic rotation largely replaces the need for revocation lists.

## 6. mTLS in OAuth (RFC 8705)

[RFC 8705](https://oauth.net/2/mtls/) uses mTLS in two ways:

1. **Client authentication** — the client authenticates to the token endpoint with its certificate instead of a shared secret (`tls_client_auth` for CA-issued certs, `self_signed_tls_client_auth` for pinned ones).
2. **Certificate-bound access tokens** — the token carries a confirmation claim with the cert thumbprint:

```json
{
  "iss": "https://as.example.com",
  "sub": "client-42",
  "scope": "payments.write",
  "cnf": { "x5t#S256": "bwcK0esc3ACC3DB2Y5_lESsXE8o9ltc05O89jdN-dg2" }
}
```

The resource server compares the thumbprint to the certificate used in the TLS connection. A stolen token is useless without the matching private key — **sender-constrained**. oauth.net notes this is recommended by **FAPI 2.0**, with **DPoP** as the alternative that works at the application layer.

See [OAuth](../OAuth/README.md#sender-constrained-tokens).

## 7. Certificate lifecycle

```mermaid
flowchart LR
    G[Generate key pair<br/>private key stays on workload] --> R[CSR]
    R --> CA[CA signs]
    CA --> D[Distribute cert + trust bundle]
    D --> U[Use for mTLS]
    U --> RT[Rotate before expiry]
    RT --> G
    U -. compromise .-> RV[Revoke / let short TTL expire]
```

| Practice | Why |
|---|---|
| Short TTL (hours–days) | Limits blast radius, reduces reliance on CRL/OCSP |
| Automated issuance + rotation | Manual expiry is the #1 mTLS outage cause |
| Private key never leaves the workload (HSM/TPM/KMS where possible) | Prevents theft |
| Private/internal CA, intermediates, offline root | Contain CA compromise |
| Monitor expiry (alert at 30/14/7 days) | Avoid surprise outages |

## 8. mTLS vs alternatives

| | mTLS | API key | JWT / OAuth token | IP allow-list |
|---|---|---|---|---|
| Strength of identity | High (key possession) | Low (bearer secret) | Medium (bearer unless bound) | Very low |
| Encrypts traffic | Yes | No | No | No |
| Per-request user context | No | No | **Yes** | No |
| Ops cost | Higher (PKI) | Low | Medium | Low |

They are complementary: **mTLS authenticates the service (transport layer); JWT carries user/permission context (application layer).**

## 9. Debugging with openssl / curl

```bash
# Call an mTLS endpoint
curl --cert client.crt --key client.key --cacert ca.crt https://service-b.internal/health

# Inspect what the server presents and requests
openssl s_client -connect service-b.internal:443 -cert client.crt -key client.key -CAfile ca.crt -showcerts

# Inspect a certificate (expiry, SAN, issuer)
openssl x509 -in client.crt -noout -subject -issuer -dates -ext subjectAltName
```

Common error: `tlsv13 alert certificate required` / `bad certificate` → the client sent no cert, or the server doesn't trust the issuing CA.

## 10. Pitfalls

| Pitfall | Fix |
|---|---|
| Expired certificates cause outages | Automate rotation; alert on expiry |
| Trusting **any** cert from the CA | Authorise on the **identity** (SAN / SPIFFE ID), not just "valid chain" |
| Long-lived certs and no revocation | Short TTLs |
| Going straight to `STRICT` | Use `PERMISSIVE` first, verify, then enforce |
| Terminating TLS at a load balancer and forgetting backend identity | Re-encrypt, or propagate verified identity securely |
| Clock skew | Sync NTP; certs are time-bound |
| Thinking mTLS = authorization | It only proves *who*; add authorization policy |

## 11. Interview Q&A

**Q: What does mTLS add over TLS?**
Client authentication via certificate, so the server knows *which* service is calling, not just that the channel is encrypted.

**Q: How do you manage certs for hundreds of microservices?**
Service mesh or SPIFFE/SPIRE: automatic issuance, short-lived certs, auto-rotation, identity based on workload attributes.

**Q: Why does `CertificateVerify` matter?**
It's a signature over the handshake with the client's private key — proves possession, so copying a public cert doesn't allow impersonation.

**Q: mTLS vs JWT for service auth?**
mTLS proves the *workload*, encrypts the channel; JWT carries claims/user context and survives hops through proxies. Use both.

**Q: How would you roll out mTLS safely?**
Inject proxies, `PERMISSIVE` mode, observe plaintext traffic dropping to zero, then switch to `STRICT`, then add authorization policies.

**Q: What is a certificate-bound access token?**
A token with a `cnf` thumbprint that is only valid when presented over a TLS connection using that client certificate (RFC 8705).

## 12. Key takeaways
- mTLS = **both sides present certificates** → mutual authentication + encryption.
- At scale, use a **mesh or SPIFFE/SPIRE** for automatic, short-lived identities.
- Authenticate **identity**, then **authorize** with policy.
- In OAuth, mTLS gives **client authentication** and **sender-constrained tokens**.
- The biggest operational risk is **certificate expiry** — automate everything.

---

## Sources
- OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens (RFC 8705) — <https://oauth.net/2/mtls/>
- SPIFFE overview — <https://spiffe.io/docs/latest/spiffe-about/overview/>
- Istio security concepts — <https://istio.io/latest/docs/concepts/security/> (both Istio diagrams)

> **Note on provenance:** The RFC 8705 description (client authentication, `cnf`/`x5t#S256`, FAPI 2.0 recommendation, DPoP as alternative) is from oauth.net; SPIFFE/SVID/Workload API/SPIRE descriptions are from the SPIFFE overview; the two Istio images are from istio.io and both returned HTTP 200 when checked. The TLS 1.3 handshake detail, `PeerAuthentication` YAML, openssl/curl commands, pitfalls table and Q&A are general knowledge/author synthesis — the Istio page content I could fetch was mostly navigation, so the YAML and modes follow Istio's documented API from memory and should be checked against the current docs before production use. Cloudflare's mTLS page returned 403 and was not used.
