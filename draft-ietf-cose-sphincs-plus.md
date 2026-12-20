---
title: "SLH-DSA for JOSE and COSE"
category: std

docname: draft-ietf-cose-sphincs-plus-latest
submissiontype: IETF
number:
date:
consensus: true
v: 3
area: "Security"
workgroup: "CBOR Object Signing and Encryption"
keyword:
 - JOSE
 - COSE
 - PQC
 - SPHINCS+
 - SLH-DSA

venue:
  group: "CBOR Object Signing and Encryption"
  type: "Working Group"
  mail: "cose@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/cose/"
  github: "cose-wg/draft-ietf-cose-sphincs-plus"
  latest: "https://cose-wg.github.io/draft-ietf-cose-sphincs-plus/draft-ietf-cose-sphincs-plus.html"

author:
 -
    fullname: "Michael Prorock"
    organization: mesur.io
    email: "mprorock@mesur.io"
 -
    fullname: "Orie Steele"
    organization: Tradeverifyd
    email: "orie@or13.io"
 -
    fullname: Hannes Tschofenig
    organization: University of the Bundeswehr Munich
    abbrev: UniBw M.
    city: Neubiberg
    country: Germany
    code: 85577
    email: hannes.tschofenig@gmx.net

contributor:
 -
    fullname: "Rafael Misoczki"
    organization: Meta
    email: "rafam@meta.com"
 -
    fullname: "Michael Osborne"
    organization: IBM
    email: "osb@zurich.ibm.com"
 -
    fullname: "Christine Cloostermans"
    organization: NXP
    email: "christine.cloostermans@nxp.com"

normative:
  RFC7515: JWS
  RFC7517: JWK
  RFC7518: JWA
  RFC9052: COSE
  RFC9053: COSE-Alg
  RFC9964: ML-DSA
  FIPS-205:
    title: "Stateless Hash-Based Digital Signature Standard"
    target: https://doi.org/10.6028/NIST.FIPS.205

informative:
  IANA.jose: IANA.jose
  IANA.cose: IANA.cose
  RFC9995:
  RFC8937:
  RFC8152:
  RFC9814:
  RFC9864:
  RFC9909:
  SLotH:
    title: "Accelerating SLH-DSA by Two Orders of Magnitude with a Single Hash Unit"
    author:
      - name: Markku-Juhani O. Saarinen
        ins: M-J. Saarinen
    date: 2024
    seriesinfo:
      "Cryptology ePrint Archive": "Paper 2024/367"
      DOI: 10.1007/978-3-031-68376-3_9
    target: https://eprint.iacr.org/2024/367
  Strenzke2026b:
    title: "A Kelsey-Kohno Attack Variant against SHA-2 Message Digests in HSS/LMS and XMSS"
    author:
      - name: Falko Strenzke
        ins: F. Strenzke
    date: 2026-10
    seriesinfo:
      "Cryptology ePrint Archive": "Paper 2026/2635"
    target: https://eprint.iacr.org/2026/2635
  Guo2026:
    title: "Provable Security of SHA-256-Based LMS Revisited in the Ideal-Cipher Model"
    author:
      - name: Chun Guo
        ins: C. Guo
      - name: Hao Cheng
        ins: H. Cheng
      - name: Bart Preneel
        ins: B. Preneel
      - name: Meiqin Wang
        ins: M. Wang
    date: 2026-10
    seriesinfo:
      "Cryptology ePrint Archive": "Paper 2026/2624"
    target: https://eprint.iacr.org/2026/2624
  Perlner2022:
    title: "Breaking Category Five SPHINCS+ with SHA-256"
    author:
      - name: Ray Perlner
        ins: R. Perlner
      - name: John Kelsey
        ins: J. Kelsey
      - name: David Cooper
        ins: D. Cooper
    date: 2022
    refcontent: "Post-Quantum Cryptography (PQCrypto 2022), LNCS 13512, pp. 501-522"
    seriesinfo:
      DOI: 10.1007/978-3-031-17234-2_23
    target: https://eprint.iacr.org/2022/1061
  RFC7519:
  RFC7959:
  RFC8778:
  RFC8792:
  RFC8900:
  RFC9110:
  RFC10008:
  Strenzke2026a:
    title: "Scaling of Memory and Bandwidth Requirements of Post-Quantum Signatures with Message Size"
    author:
      - name: Falko Strenzke
        ins: F. Strenzke
    date: 2026
    seriesinfo:
      "Cryptology ePrint Archive": "Paper 2026/617"
      DOI: 10.1007/978-3-032-28946-9_6
    target: https://eprint.iacr.org/2026/617
  TestVectors:
    title: "SLH-DSA for JOSE and COSE: Example Source Code and Test Vectors"
    author:
      - org: IETF COSE Working Group
    date: 2026
    target: https://github.com/cose-wg/draft-ietf-cose-sphincs-plus

---

--- abstract

Digital signatures are used within JSON Object Signing and Encryption (JOSE) and CBOR Object Signing and Encryption (COSE) to protect the integrity and authenticity of messages, such as JSON Web Signatures and signed COSE structures. This document specifies JOSE and COSE serializations for the Stateless Hash-Based Digital Signature Algorithm (SLH-DSA), a Post-Quantum Cryptography (PQC) digital signature scheme defined in US NIST FIPS 205 (Stateless Hash-Based Digital Signature Standard). The conventions for the associated algorithm identifiers, signatures, public keys, and private keys are also specified in this document.


--- middle

# Introduction

This document specifies JSON Object Signing and Encryption (JOSE) {{-JWS}} and CBOR Object Signing and Encryption (COSE) {{-COSE}} serializations for the Stateless Hash-Based Digital Signature Algorithm (SLH-DSA), a Post-Quantum Cryptography (PQC) based digital signature scheme standardized in {{FIPS-205}}. Readers may refer to {{Section 2 of RFC9814}} for an overview of the SLH-DSA hash-based signature algorithm.

This document builds on the Algorithm Key Pair (AKP) type, as defined in {{-ML-DSA}}. The AKP type enables flexible representation of keys used across different post-quantum cryptographic algorithms, including SLH-DSA. Some illustrative examples are provided in {{sec-examples}}.

{{sec-pos-cms}} clarifies the relationship to SLH-DSA in Cryptographic Message Syntax (CMS).

# Terminology

{::boilerplate bcp14-tagged}

The document makes use of the following notation:

`X || Y`: The concatenation of two arrays X and Y.

# The SLH-DSA Algorithm Family

This document registers two SLH-DSA parameter sets at US NIST security category 1.

This document registers the following algorithms in {{-IANA.jose}}:

| Registry Column | SLH-DSA-SHA2-128s | SLH-DSA-SHAKE-128s |
|-----------------|-------------------|--------------------|
| Algorithm Name | SLH-DSA-SHA2-128s | SLH-DSA-SHAKE-128s |
| Algorithm Description | SLH-DSA-SHA2-128s as described in FIPS 205 | SLH-DSA-SHAKE-128s as described in FIPS 205 |
| Algorithm Usage Location(s) | alg | alg |
| JOSE Implementation Requirements | Optional | Optional |
| Change Controller | IESG | IESG |
| Reference | RFC XXXX | RFC XXXX |
| Algorithm Analysis Document(s) | {{FIPS-205}} | {{FIPS-205}} |
{: #jose-algorithms align="left" title="JOSE Algorithms for SLH-DSA"}

This document registers the following algorithms in {{-IANA.cose}}:

| Registry Column | SLH-DSA-SHA2-128s | SLH-DSA-SHAKE-128s |
|-----------------|-------------------|--------------------|
| Name | SLH-DSA-SHA2-128s | SLH-DSA-SHAKE-128s |
| Value | TBD1 (requested assignment -61) | TBD2 (requested assignment -62) |
| Description | CBOR Object Signing Algorithm for SLH-DSA-SHA2-128s | CBOR Object Signing Algorithm for SLH-DSA-SHAKE-128s |
| Capabilities | `[kty]` | `[kty]` |
| Change Controller | IETF | IETF |
| Reference | RFC XXXX | RFC XXXX |
| Recommended | Yes | Yes |
{: #cose-algorithms align="left" title="COSE Algorithms for SLH-DSA"}

{{FIPS-205}} defines twelve parameter sets in total, across three US NIST
security categories (1, 3, 5), two hash function families (SHA2 and SHAKE),
and two size/speed tradeoffs (small `s` and fast `f`). This document
registers only the two US NIST Category 1, "small" parameter sets - one for
each hash function family. Limiting the initial registration to a small
set is intended to maximize interoperability among early implementations
and to keep the JOSE and COSE registries focused.

SLH-DSA is expected to be most relevant for deployments that specifically
need a stateless hash-based digital signature scheme, or that want algorithmic
diversity as a fallback for other post-quantum signature schemes. Firmware
signing in embedded systems is often cited as a primary use case for this
algorithm. Registration of these algorithms does not imply that every
general-purpose JOSE or COSE implementation is expected to support them.
The properties that determine whether SLH-DSA is suitable for a given
deployment are discussed in {{operational-considerations}}.

The algorithms registered in this document identify pure SLH-DSA, as
specified by `slh_sign` in Section 10.2.1 of {{FIPS-205}} and `slh_verify`
in Section 10.3 of {{FIPS-205}}, instantiated with the parameter set of the
same name from Table 2 of {{FIPS-205}}. The algorithms registered in this
document MUST NOT be used with `hash_slh_sign` or `hash_slh_verify`. This
restriction is explained in {{pre-hash-and-hashing-considerations}}.

Future documents may register additional SLH-DSA parameter sets, including
higher security categories or the "fast" variants, as deployment
experience identifies the need. Future documents may also register
algorithms that use SLH-DSA parameter sets with `hash_slh_sign` and
`hash_slh_verify`.

# SLH-DSA Keys

Private and public keys are produced to enable the sign and verify operations for each of the SLH-DSA algorithms.

The SLH-DSA algorithm family uses the AKP key type, as defined in {{-ML-DSA}}. Reusing AKP gives SLH-DSA keys the same JOSE and COSE parameter names, serialization rules, and thumbprint processing used by other algorithms that use AKP.

The specific algorithms for SLH-DSA, namely SLH-DSA-SHA2-128s and SLH-DSA-SHAKE-128s, are defined in this document and are used in the `alg` value of an AKP key representation to specify the corresponding algorithm.

Section 9.1 of {{FIPS-205}} represents an SLH-DSA public key as `PK = (PK.seed, PK.root)`,
where each component is `n` bytes. An SLH-DSA private key is represented as
`SK = (SK.seed, SK.prf, PK.seed, PK.root)`, where each component is `n`
bytes. The value of `n` for each parameter set is defined in Table 2 of
{{FIPS-205}}.

For SLH-DSA AKP keys, the `pub` parameter MUST contain the SLH-DSA public
key `PK.seed || PK.root`. The `priv` parameter, when present, MUST contain
the SLH-DSA private key `SK.seed || SK.prf || PK.seed || PK.root` and MUST
NOT be present in public keys.

For the two algorithms registered in this document, `n` is 16 bytes.
Therefore, `pub` MUST be 32 bytes and `priv`, when present, MUST be 64
bytes.

The compact size of SLH-DSA public keys can be useful when JSON Web Keys
(JWKs) {{-JWK}} are used to convey verification keys, including by protocols
that use JWKs independently of JWS signatures.

Thumbprints for SLH-DSA keys are computed according to the process described in {{-ML-DSA}}.

# Signing and Verification

Signatures are produced with `slh_sign` and verified with `slh_verify`, as
defined in {{FIPS-205}}. Both functions take a message `M` and a context
string `ctx` as input. For a JWS, `M` is the JWS Signing Input
({{Section 2 of RFC7515}}). For COSE, `M` is the CBOR-encoded
`Sig_structure` ({{Section 4.4 of RFC9052}}).

For the algorithms registered in this document, `ctx` MUST be the empty
string, that is, the zero-length byte string. Some cryptographic interfaces represent an
absent context as a nil or NULL value rather than as a zero-length byte
string. Where such a representation exists, it is equivalent to the empty
context string. Implementations MUST NOT substitute a placeholder value for
the empty context string. In particular, a single zero byte is a context
string of length one, not the empty context string.

As described in Sections 10.2.1 and 10.3 of {{FIPS-205}}, both functions
prepend a one-byte domain separator, a one-byte encoding of the length of
`ctx`, and `ctx` itself to `M`. For the algorithms registered in this
document, this prefix is two zero bytes. It does not change the JWS Signing
Input or the `Sig_structure`, and it does not appear in the JWS or COSE
message. Applications that call `slh_sign` and `slh_verify` do not add the
prefix themselves. Implementations that call `slh_sign_internal` or
`slh_verify_internal` directly have to add it.

{{fig-ctx-jose}} and {{fig-ctx-cose}} illustrate this for a JWS and for a
COSE_Sign1 structure with the payload "fake". Bytes are shown in
hexadecimal notation and "..." marks omitted content.

~~~
JWS Signing Input:

   eyJhbGci...ZmFrZQ

Message input constructed by SLH-DSA:

   00                      domain separator (pure SLH-DSA)
   00                      length of ctx (zero), no ctx bytes follow
   65 79 4a ... 72 5a 51   JWS Signing Input (ASCII), unchanged
~~~
{: #fig-ctx-jose title="Message Input for a JWS"}

~~~
Sig_structure:

   ["Signature1", h'...', h'', h'66616b65']

Message input constructed by SLH-DSA:

   00                      domain separator (pure SLH-DSA)
   00                      length of ctx (zero), no ctx bytes follow
   84 6a 53 ... 61 6b 65   CBOR-encoded Sig_structure, unchanged
~~~
{: #fig-ctx-cose title="Message Input for a COSE_Sign1 Structure"}

Signatures are encoded as the byte strings produced by the signature generation algorithms in {{FIPS-205}}.
When producing JSON Web Signatures, the signature byte strings are base64url encoded, as defined in {{Section 2 of RFC7515}}.
When producing COSE signatures, no further encoding is needed. See {{Section 4 of RFC9052}} for more details on how COSE signatures are created.
For the algorithms registered in this document, the signature byte string is
7856 bytes, as specified in Table 2 of {{FIPS-205}}. The corresponding
base64url-encoded JWS signature value is 10475 characters.

# Operational Considerations

The algorithms registered in this document have size and performance
characteristics that differ considerably from those of the traditional
signature algorithms used with JOSE and COSE, and from those of other
post-quantum signature algorithms such as ML-DSA {{-ML-DSA}}. Public and
private keys are small and signature verification is comparatively
inexpensive, but signatures are large and signature generation is slow.
This section describes the operational consequences of these properties to
help readers determine whether SLH-DSA is suitable for a given deployment.

## Signature Size

As described in {{signing-and-verification}}, a signature produced with
the algorithms registered in this document is 7856 bytes long, which
corresponds to 10475 characters when base64url encoded in a JWS. For
comparison, an ML-DSA-44 signature {{-ML-DSA}} is 2420 bytes long, and an
ECDSA signature using P-256 or an Ed25519 signature is 64 bytes long. The
size of the signature is independent of the size of the signed content.
For small payloads, the signature accounts for almost the entire size of
the JWS or COSE message, whereas for large payloads, such as firmware
images, the relative overhead is small.

The size of the signature has the following operational consequences:

* A JWS or COSE message carrying an SLH-DSA signature exceeds the maximum
  transmission unit (MTU) typically available on Internet paths and
  therefore does not fit into a single packet. Datagram-based protocols
  need to rely on IP fragmentation, which is fragile on the Internet
  {{RFC8900}}, or on an application-layer mechanism, such as block-wise
  transfers in CoAP {{RFC7959}}. On low-bandwidth, lossy, or
  energy-constrained networks, transferring a signature of this size can
  take considerable time and energy, particularly when every message
  carries a signature.

* A JWS, for example a JSON Web Token (JWT) {{RFC7519}}, is frequently
  conveyed in an HTTP header field, in a cookie, or in a URI. HTTP
  implementations and intermediaries limit the size of these protocol
  elements (see {{Section 5.4 of RFC9110}}), and the default limits of
  widely used implementations are often smaller than a JWS that uses the
  algorithms registered in this document. For example, such a JWS on its
  own exceeds the 8000 octets that {{Section 4.1 of RFC9110}} recommends as
  the minimum URI length to be supported. Deployments might need to raise
  these limits on every component along the path or convey the JWS in the
  content of the HTTP message instead, for example by using the QUERY
  method {{RFC10008}} for safe and idempotent requests.

* Systems that store signed objects, such as token stores, audit logs, and
  transparency services, need to account for the increased storage
  requirements. Size limits that were dimensioned for traditional
  signature algorithms, for example maximum message or token sizes
  enforced by libraries, database column sizes, and receive buffers of
  constrained devices, might need to be increased.

* Each SLH-DSA signature adds 7856 bytes in COSE or 10475 base64url
  characters in JWS, excluding headers and framing.

## Signing and Verification Performance

The "small" parameter sets registered in this document are optimized for
signature size at the expense of the speed of key generation and signature
generation. Signature generation requires a very large number of hash
function invocations and is typically slower by orders of magnitude than
signature generation with ML-DSA or with elliptic curve signature
algorithms. Signature verification is much less expensive than signature
generation, and the "small" parameter sets verify faster than the
corresponding "fast" parameter sets (see {{Section 1 of RFC9909}}).

The actual performance depends on the platform, on the implementation, and
on the availability of hardware acceleration for the underlying hash
function, which is SHA-256 for SLH-DSA-SHA2-128s and SHAKE256 for
SLH-DSA-SHAKE-128s. Since the two algorithms have identical key and
signature sizes, the choice between them can be based on which hash
function is supported, and ideally accelerated, by the platforms that
generate and verify signatures.

The cost of signature generation has the following operational
consequences:

* Applications that generate signatures at a high rate or under tight
  latency requirements, for example by issuing a signed token for each
  request, need to provision signing capacity accordingly. In many such
  cases SLH-DSA will not be a good fit.

* On constrained devices, such as microcontrollers, secure elements, and
  smart cards, generating a single signature can take from several seconds
  to minutes. Protocols in which such a device generates signatures
  interactively might need longer timeouts or might not be practical at
  all.

* Services that generate signatures on demand need to take into account
  that a peer able to trigger signature generation can consume
  considerable computational resources. Authenticating or rate limiting
  such requests can reduce this risk.

Because signature verification is comparatively inexpensive and the public
key is only 32 bytes long, verifying SLH-DSA signatures is feasible on
constrained devices, provided that the signature can be received and
processed as discussed in {{signature-size}}.

## Signing and Verifying Large Payloads

Pure SLH-DSA processes the message to be signed twice during signature
generation: once to derive the randomizer `R` and once to compute the
message digest, which takes `R` as an input ahead of the message (see
Section 9.2 of {{FIPS-205}}). A signer therefore needs access to the
entire JWS Signing Input ({{Section 2 of RFC7515}}) or COSE
`Sig_structure` ({{Section 4.4 of RFC9052}}) for both passes and cannot
generate a signature in a single pass over streamed content. When the
private key is held in a Hardware Security Module (HSM) or another
external signing module, the complete input has to be transferred to the
module, because pure SLH-DSA offers no means of computing a short
representative of the message outside of it {{Strenzke2026a}}. The amount
of data that such a module can receive and process might be limited.

During signature verification, the public key and `R`, which is taken from
the signature, are likewise processed ahead of the message (see Section
9.3 of {{FIPS-205}}).
The JWS Compact Serialization and the COSE_Sign1 and COSE_Sign structures
place the signature after the payload. A verifier that receives such an
object as a stream cannot start the verification before the signature has
arrived and consequently has to buffer the protected header and the
payload. Where the signature can be made available to the verifier ahead
of the content, for example when the payload is detached, the verifier can
process the content in a single pass.

Applications that sign large payloads, or that have signers or verifiers
with limited memory or interface capacity, can sign a digest of the
content instead of the content itself, for example by using COSE Hash
Envelope {{RFC9995}} or an application-specific payload that carries the
digest, as discussed in {{pre-hash-and-hashing-considerations}}. The
digest can then be computed in a single pass over the content, and only a
small structure needs to be processed by the signature algorithm. This is
comparable to the use of signed attributes, which {{Section 6 of RFC9814}}
recommends for the same purpose in CMS. Signing a digest makes the
security of the signature depend on the collision resistance of the hash
function used to compute the digest, a property on which pure SLH-DSA
otherwise does not rely {{Strenzke2026a}}.

## Key Management

Unlike stateful hash-based signature schemes, such as HSS/LMS {{RFC8778}},
SLH-DSA does not require the signer to maintain state between signature
generations. A private key can therefore be backed up, restored, and
replicated across several signing devices without the risk of reusing
state, which simplifies the operation of redundant or distributed signing
services. This property comes at the cost of the signature size and
signing performance described above.

The SLH-DSA parameter sets are designed to provide their claimed security
strength when a key pair is used to generate at most 2<sup>64</sup>
signatures. This number is very large: Section 11 of {{FIPS-205}} notes
that a key pair used to sign 10 billion messages per second would take
over 58 years to reach it. As described in {{Section 8 of RFC9909}}, an
operator that might nevertheless conceivably approach this limit can track
the number of signatures generated and retire the private key before the
limit is reached, or can limit the lifetime of the key such that the limit
cannot be exceeded at the achievable signing rate.

## Applicability

Considering the properties described in this section, the algorithms
registered in this document are best suited to deployments in which:

* signatures are generated infrequently and without tight latency
  requirements, for example offline or by a dedicated signing service;

* signatures are verified many times, possibly on constrained devices;

* the signature is small compared to the signed content, or the transport
  and storage in use can accommodate it; and

* reliance on the security of hash functions alone, or diversity with
  respect to other post-quantum signature algorithms, is worth the cost in
  signature size and signing performance.

Examples of such deployments are the signing of firmware and software
updates and of other long-lived artifacts.

The algorithms are a poor match for deployments that generate signatures
at high rates or under latency constraints, that convey signed objects in
size-limited protocol elements such as HTTP header fields or URIs, that
attach a signature to every message sent over a constrained network, or in
which constrained devices generate signatures. Other signature algorithms
registered for JOSE and COSE, such as ML-DSA {{-ML-DSA}}, are likely to be
more appropriate in those cases.

# Security Considerations

The security considerations of {{-JWS}}, {{-JWK}}, and {{-COSE-Alg}} apply to this specification as well.

A detailed security analysis of SLH-DSA is beyond the scope of this specification; see {{FIPS-205}} for additional details.

The following considerations apply to all parameter sets described in this specification.

## Pre-Hash and Hashing Considerations

{{FIPS-205}} defines two variants of the signature scheme: SLH-DSA, which
takes the message directly as input, and HashSLH-DSA, which applies an
external pre-hash to the message before invocation.
This document specifies only SLH-DSA for use with JOSE and COSE.
HashSLH-DSA is out of scope.

A key identified by an SLH-DSA algorithm identifier defined in this document
MUST NOT be used to generate or verify a HashSLH-DSA signature. Conversely,
a key identified for use with HashSLH-DSA, for example by one of the
HashSLH-DSA object identifiers defined in {{RFC9909}}, MUST NOT be used with
the algorithms registered in this document. {{Section 8 of RFC9909}}
describes the same constraint for X.509 deployments.

This document does not define or register separate `HashSLH-DSA` algorithm
identifiers for JOSE or COSE. Doing so would require distinct algorithm
registrations and would introduce additional implementation and
interoperability complexity.

For many JOSE and COSE use cases, this restriction is acceptable because the
application can already structure the signed content in a way that limits
the amount of data processed directly by the signature algorithm. In
particular, COSE applications that need to sign large payloads, detached
content, or remotely held content may use the COSE Hash Envelope mechanism
{{RFC9995}}. Detaching a JWS payload leaves the JWS Signing Input unchanged
({{Appendix F of RFC7515}}). To reduce the amount of data processed by
the signer, JOSE applications can define an
application-specific signed payload that carries the digest value, the
digest algorithm, and the rules for recomputing and comparing the digest.

Hash Envelope can provide operational properties similar to those sought
from a pre-hash signature mode, such as reduced data transfer to a signer,
reduced buffering requirements, and simplified remote-signing workflows.
However, Hash Envelope is not cryptographically equivalent to HashSLH-DSA.
HashSLH-DSA binds the identity of the pre-hash function into the signature
through a domain separator inside the signing algorithm; Hash Envelope
carries the digest and the digest algorithm at the COSE layer, outside the
signature's domain separator.

Signing a digest of the content, whether by means of Hash Envelope, an
application-specific digest payload, or HashSLH-DSA, also makes the
security of the signature depend on the collision resistance of the hash
function used to compute the digest. Pure SLH-DSA applied directly to the
content does not rely on collision resistance (see
{{Section 9 of RFC9909}}). To maintain the security strength of SLH-DSA,
Section 10.2 of {{FIPS-205}} states that such a digest needs to be
generated with a US NIST-approved hash function or extendable-output function (XOF)
that provides at least 8n bits of classical
security strength against both collision and second-preimage attacks. For
the algorithms registered in this document, this corresponds to 128 bits
of security strength and a digest length of at least 32 bytes.

Applications that use Hash Envelope, or an application-specific JOSE digest
payload, together with SLH-DSA need to ensure that the digest is recomputed
over the original content and compared with the signed digest before
treating the signature as valid for that content. Profiles that rely on
this construction MUST specify the permitted hash algorithms and the
verification procedure explicitly, and MUST ensure that the indication
that the payload is a digest, together with the digest algorithm, is
covered by the signature. Without such an indication, a signature over a
digest payload could be reinterpreted as a signature over content, or vice
versa {{Strenzke2026a}}. Hash Envelope provides this indication by
requiring the payload hash algorithm to be carried in the protected header
{{RFC9995}}. A JOSE profile can provide it, for example, by means of a
header parameter in the JWS Protected Header.

If future deployment experience shows clear demand for algorithm-level
pre-hash semantics in JOSE or COSE, separate registrations for HashSLH-DSA
could be defined in a future specification.

## SHA-2-Based Parameter Sets

The algorithms registered in this document are not affected by the known
attacks that exploit the 256-bit chaining state of SHA-256.

SHA-256 is a Merkle-Damgaard construction with a 256-bit chaining state.
A collision on this state can be found with about 2^128 hash computations,
regardless of the security level targeted by the scheme that uses SHA-256.
Attacks that exploit such collisions can therefore reduce the security of
hash-based signature schemes that use SHA-256 to target more than 128 bits
of security. Such a weakness was found in SPHINCS+ at security category 5
{{Perlner2022}}, and FIPS 205 therefore uses SHA-512 for the affected
functions in its SHA-2-based parameter sets for security categories 3 and 5
(see Appendix A of {{FIPS-205}}). Similar attacks have since been described
for the SHA-256-based parameter sets of the stateful hash-based signature
schemes HSS/LMS and XMSS {{Strenzke2026b}} {{Guo2026}}.

SLH-DSA-SHA2-128s, the only SHA-2-based algorithm registered in this
document, targets security category 1. Its security parameter `n` is 128
bits, half the width of the chaining state, so a collision on the chaining
state costs as much as the targeted security level and the attacks provide
no advantage. SLH-DSA-SHAKE-128s does not use a Merkle-Damgaard
construction.

## Validating Keys

Before using an SLH-DSA AKP key, implementations MUST validate all
algorithm-related key parameters. For the algorithms registered in this
document, the `alg` parameter MUST identify one of the SLH-DSA algorithms
registered in this document and the `pub` parameter MUST be present and MUST
have the length specified in {{slh-dsa-keys}}.
The key's `alg` identifies the algorithm used for the operation, even
when two algorithms have identical key lengths.

These checks correspond to the public key validation requirement in Section
3.1 of {{FIPS-205}}, which requires implementations to verify that the
public key is `2n` bytes in length. If assurance of private-key possession
is obtained via regeneration, the private key checks in Section 3.1 of
{{FIPS-205}} also apply: the private key is checked to be `4n` bytes in
length, `PK.root` is recomputed from `SK.seed` and `PK.seed`, and the
recomputed value is compared with the value in the private key.

When the `priv` parameter is present, implementations MUST also verify
that it has the length specified in {{slh-dsa-keys}} and that its last
`2n` bytes, which contain `PK.seed || PK.root`, are identical to the value
of the `pub` parameter.

If any of the checks described in this section fails, the key MUST be
rejected.

## Side-Channel Attacks

Implementations of the signing algorithm SHOULD protect the private key
from side-channel attacks. Not all parts of the signing operation need to
be constant time. Only the operations that process the private key, or
secret values derived from it, need this protection {{SLotH}}. In
addition, passive power and emissions side-channel attacks can leak the
SLH-DSA private key. Countermeasures against these attacks are described
in {{SLotH}}.

This protection can be omitted when an attacker cannot observe the
signing operation, for example when signing takes place on a physically
protected system that does not share hardware with untrusted code.

## Deterministic and Randomized Signing

{{FIPS-205}} permits both randomized (hedged) and deterministic signing.
The choice affects only the signer. Signatures produced under either mode
are verifiable with the same public key, and verifiers cannot and need not
distinguish them. Verification requires no randomness, so a device that
only verifies signatures, for example on firmware updates, does not need a
random number generator for this purpose.

The hedged variant is the default in Section 9.2 of {{FIPS-205}} and SHOULD
be used. It offers improved resistance to fault and side-channel attacks
that target the signing operation and requires fresh randomness for every
signature. The deterministic variant does not need randomness at signing
time. It is useful when signatures have to be reproducible, for example
for test vectors.

In line with Section 9.1 of {{FIPS-205}}, a key pair SHOULD be used with
only one of the two variants. Neither the key representation nor the
signature indicates the variant, so only the signer can ensure this.

## Randomness Considerations

All random values used for SLH-DSA key generation MUST originate from a
trusted and cryptographically secure source of randomness.
Sections 3.1 and 10.1 of {{FIPS-205}} specify three fresh 16-byte values
from an approved random bit generator with at least 128 bits of security
strength for the parameter sets registered here.

Implementations that use randomized (hedged) signing, as specified in
Section 9.2 of {{FIPS-205}}, MUST generate fresh per-signature randomness
using a cryptographically secure random bit generator.
Section 10.2 of {{FIPS-205}} specifies that the signing module generates
this randomness (16 bytes here) and that signing fails if generation fails.

{{RFC8937}} discusses the security risks associated with weak or compromised
random number generators and describes an approach to improving the
robustness of randomness generation.

# IANA Considerations

RFC Editor: Please replace TBD1 and TBD2 with the values assigned by IANA,
and "RFC XXXX" with the number assigned to this document. If the assigned
values differ from -61 and -62, the COSE examples in {{sec-cose-examples}}
also need to change.

The "Recommended" column of the "COSE Algorithms" registry and the "JOSE
Implementation Requirements" column of the "JSON Web Signature and
Encryption Algorithms" registry have different meanings. The former
indicates whether the IETF has a consensus recommendation to use an
algorithm ({{Section 16.4 of RFC8152}}, as updated by
{{Section 4.4 of RFC9864}}), while the latter indicates whether JOSE
implementations are expected to implement it
({{Section 7.1.1 of RFC7518}}). The values requested below, "Yes" and
"Optional", are therefore not in conflict and match those registered for
ML-DSA in {{-ML-DSA}}.

## New COSE Algorithms

IANA is requested to add the following entries to the "COSE Algorithms" registry under the "CBOR Object Signing and Encryption (COSE)" registry group.

The following registration templates are provided in accordance with the procedures described in {{-COSE-Alg}}.

### SLH-DSA-SHA2-128s

* Name: SLH-DSA-SHA2-128s
* Value: TBD1 (requested assignment -61)
* Description: CBOR Object Signing Algorithm for SLH-DSA-SHA2-128s
* Capabilities: `[kty]`
* Change Controller: IETF
* Reference: RFC XXXX
* Recommended: Yes

### SLH-DSA-SHAKE-128s

* Name: SLH-DSA-SHAKE-128s
* Value: TBD2 (requested assignment -62)
* Description: CBOR Object Signing Algorithm for SLH-DSA-SHAKE-128s
* Capabilities: `[kty]`
* Change Controller: IETF
* Reference: RFC XXXX
* Recommended: Yes

## New JOSE Algorithms

IANA is requested to add the following entries to the "JSON Web Signature and Encryption Algorithms" registry under the "JSON Object Signing and Encryption (JOSE)" registry group.

The following registration templates are provided as described in {{-JWA}}.

### SLH-DSA-SHA2-128s

* Algorithm Name: SLH-DSA-SHA2-128s
* Algorithm Description: SLH-DSA-SHA2-128s as described in FIPS 205.
* Algorithm Usage Location(s): alg
* JOSE Implementation Requirements: Optional
* Change Controller: IESG
* Specification Document(s): RFC XXXX
* Algorithm Analysis Documents(s): {{FIPS-205}}

### SLH-DSA-SHAKE-128s

* Algorithm Name: SLH-DSA-SHAKE-128s
* Algorithm Description: SLH-DSA-SHAKE-128s as described in FIPS 205.
* Algorithm Usage Location(s): alg
* JOSE Implementation Requirements: Optional
* Change Controller: IESG
* Specification Document(s): RFC XXXX
* Algorithm Analysis Documents(s): {{FIPS-205}}

--- back

# Relationship to SLH-DSA in CMS {#sec-pos-cms}

{{RFC9814}} specifies conventions for using SLH-DSA with the Cryptographic
Message Syntax (CMS). This document follows the same FIPS 205 definition of
SLH-DSA key material and signatures, but applies it to JOSE and COSE.

Both specifications use the FIPS 205 public key value `PK.seed || PK.root`
and private key value `SK.seed || SK.prf || PK.seed || PK.root`. In
{{RFC9814}}, these values appear as the SLH-DSA public and private key
contents associated with ASN.1 public key and private key containers. In this
document, the same values are carried in AKP `pub` and `priv` key parameters.

The main differences are protocol and registry choices:

* {{RFC9814}} uses the NIST object identifiers for all twelve FIPS 205 SLH-DSA
  parameter sets. This document registers only `SLH-DSA-SHA2-128s` and
  `SLH-DSA-SHAKE-128s` for JOSE and COSE.

* {{RFC9814}} identifies SLH-DSA algorithms with ASN.1 AlgorithmIdentifier
  object identifiers whose parameters are absent. This document identifies
  them with JOSE algorithm names and COSE algorithm values, and with the
  `alg` parameter in AKP keys.

* {{RFC9814}} defines CMS `SignedData` conventions, including how SLH-DSA is
  used when CMS signed attributes are present. This document does not define
  an equivalent signed-attributes construction. Applications that need to
  avoid signing large content directly can use COSE Hash Envelope or
  application-specific signed digest payloads as discussed in
  {{pre-hash-and-hashing-considerations}}.

* Both specifications use pure SLH-DSA with an empty context string for the
  algorithms they define, and neither defines HashSLH-DSA algorithm
  identifiers for its target protocol.

# Examples {#sec-examples}

These examples were generated using Cloudflare CIRCL and
cross-validated against the Trail of Bits go-slh-dsa implementation.
The source code used to generate these examples and the resulting test
vectors are available in the `examples/` and `testvectors/` directories of
the repository for this document {{TestVectors}}.

The example keys are for testing only.
The signatures were generated with the deterministic variant so that the
examples can be reproduced. Long lines are wrapped as described in
{{RFC8792}}.

## JOSE

### SLH-DSA-SHA2-128s

~~~json
{::include-fold testvectors/SLH-DSA-SHA2-128s/private-jwk.json}
~~~
{: #SLH-DSA-SHA2-128s-private-jwk title="Example SLH-DSA-SHA2-128s Private JSON Web Key"}

~~~json
{::include-fold testvectors/SLH-DSA-SHA2-128s/public-jwk.json}
~~~
{: #SLH-DSA-SHA2-128s-public-jwk title="Example SLH-DSA-SHA2-128s Public JSON Web Key"}

~~~
{::include-fold testvectors/SLH-DSA-SHA2-128s/jws.txt}
~~~
{: #SLH-DSA-SHA2-128s-jws title="Example SLH-DSA-SHA2-128s JWS"}

### SLH-DSA-SHAKE-128s

~~~json
{::include-fold testvectors/SLH-DSA-SHAKE-128s/private-jwk.json}
~~~
{: #SLH-DSA-SHAKE-128s-private-jwk title="Example SLH-DSA-SHAKE-128s Private JSON Web Key"}

~~~json
{::include-fold testvectors/SLH-DSA-SHAKE-128s/public-jwk.json}
~~~
{: #SLH-DSA-SHAKE-128s-public-jwk title="Example SLH-DSA-SHAKE-128s Public JSON Web Key"}

~~~
{::include-fold testvectors/SLH-DSA-SHAKE-128s/jws.txt}
~~~
{: #SLH-DSA-SHAKE-128s-jws title="Example SLH-DSA-SHAKE-128s JWS"}

## COSE {#sec-cose-examples}

### SLH-DSA-SHA2-128s

~~~~ cbor-diag
{::include-fold testvectors/SLH-DSA-SHA2-128s/cose-key.diag}
~~~~
{: #SLH-DSA-SHA2-128s-private-cose-key title="Example SLH-DSA-SHA2-128s COSE Key"}

~~~~ cbor-diag
{::include testvectors/SLH-DSA-SHA2-128s/cose-sign1.diag}
~~~~
{: #SLH-DSA-SHA2-128s-cose-sign1 title="Example SLH-DSA-SHA2-128s COSE Sign1"}

### SLH-DSA-SHAKE-128s

~~~~ cbor-diag
{::include-fold testvectors/SLH-DSA-SHAKE-128s/cose-key.diag}
~~~~
{: #SLH-DSA-SHAKE-128s-private-cose-key title="Example SLH-DSA-SHAKE-128s COSE Key"}

~~~~ cbor-diag
{::include testvectors/SLH-DSA-SHAKE-128s/cose-sign1.diag}
~~~~
{: #SLH-DSA-SHAKE-128s-cose-sign1 title="Example SLH-DSA-SHAKE-128s COSE Sign1"}

# Acknowledgments
{:numbered="false"}

We would like to thank Mike Bishop, Mohamed Boucadair, Deb Cooley, Charles Eckel,
Scott Fluhrer, Cedric Fournet, Vijay K. Gurbani, Russ Housley, Christopher Inacio,
Kris Kwiatkowski, Ilari Liusvaara, Emil Lundberg, Neil Madden, John Preuß Mattsson,
Michael P, Lucas Prabel, Anders Rundgren, Brian Sipos, Filip Skokan, Simo Sorce,
Ketan Talaulikar, Éric Vyncke, David Waite, and Roy Williams for their valuable
review feedback and contributions.
