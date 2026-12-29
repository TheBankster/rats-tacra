---
title: Trustworthy Acquisition of Credentials via Remote Attestation
abbrev: TACRA
category: info

docname: draft-novak-rats-tacra-latest
submissiontype: IETF
number:
date:
# consensus: true
v: 3
area: "Security"
workgroup: "Remote ATtestation ProcedureS"
keyword:
 - trustworthy workload identity
 - remote attestation
 - credential enrollment
 - credential retrieval
venue:
  group: "Remote ATtestation ProcedureS"
  type: "Working Group"
  mail: "rats@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/rats/"
  github: "TheBankster/rats-tacra"
  latest: "https://TheBankster.github.io/rats-tacra/draft-novak-rats-tacra.html"

author:
 - ins: M. Novak
   name: Mark F. Novak
   org: J.P. Morgan Chase & Co.
   email: mark.f.novak@jpmchase.com

 - ins: M. Richardson
   name: Michael Richardson
   org: Sandelman Software Works
   email: mcr+ietf@sandelman.ca

 - ins: H. Birkholz
   name: Henk Birkholz
   org: Fraunhofer SIT
   email: Henk.Birkholz@ietf.contact

 - ins: S. Nikolaichuk
   name: Serhii Nikolaichuk
   org: The Capital Index LLC
   email: nikolaichuk.s.f@gmail.com

normative:
  RFC4648:
  RFC5280: PKIX
  RFC5480:
  RFC5958:
  RFC6234:
  RFC7518: JWA
  RFC8259:
  RFC8610: CDDL
  RFC8785: JCS
  RFC9180: HPKE
  RFC9334: RATS
  RFC9741:
  RFC9999: CMW

informative:
  RFC5198: NET-UNICODE
  RFC6973:
  RFC7030: EST
  RFC7252: CoAP
  RFC7519: JWT
  RFC8555: ACMEv2
  RFC9162:
  RFC9266:
  WIMSE: I-D.ietf-wimse-workload-creds
  CSR-ATTEST: I-D.ietf-lamps-csr-attestation
  INTERACTION-MODELS: I-D.ietf-rats-reference-interaction-models
  ATTESTATION-FRESHNESS: I-D.ietf-lamps-attestation-freshness
  HPKE-PQ: I-D.ietf-hpke-pq
  TWISIGCharter:
    target: https://github.com/confidential-computing/governance/blob/main/SIGs/TWI/TWI_Charter.md
    title: Trustworthy Workload Identity (TWI) Special Interest Group - Charter
    author:
      org: Confidential Computing Consortium Trustworthy Workload Identity SIG
  TWISIGDef:
    target: https://github.com/confidential-computing/twi/blob/main/TWI_Definitions.md
    title: Trustworthy Workload Identity (TWI) Special Interest Group - Definitions
    author:
      org: Confidential Computing Consortium Trustworthy Workload Identity SIG
  TWISIGReq:
    target: https://github.com/confidential-computing/twi/blob/main/TWI_Requirements.md
    title: Trustworthy Workload Identity (TWI) Special Interest Group - Requirements
    author:
      org: Confidential Computing Consortium Trustworthy Workload Identity SIG
  SPIFFE:
    target: https://github.com/spiffe/
    title: Secure Production Identity Framework for Everyone
    author:
      org: spiffe.io
  SPIRE:
    target: https://spiffe.io/docs/latest/spire-about/spire-concepts/
    title: SPIRE Concepts
    author:
      org: spiffe.io
  ENVOY:
    target: https://envoyproxy.io
    title: The Envoy Proxy
    author:
      org: Envoy
...

--- abstract

There is a large class of "RATS-Unaware" Relying Parties (RUPs) that Attesters nevertheless need to interoperate with.
Existing deployed services, which precede the introduction of Remote Attestation, are often difficult to change/update in significant ways due to, among other reasons, organizational friction, technological inertia, and regulatory policies.
There are significant advantages if workloads can be incrementally updated in the trustworthiness of the platform, without disrupting their clients and servers.

This document describes an architecture by which Remote Attestation is utilized for providing Attesters with Identity Documents (keys or credentials) to authenticate to RUPs.
This architecture is intended to work with common credential acquisition protocols and mechanisms such as EST, SPIFFE/SPIRE, ACMEv2, and many others.

Another important but separate goal is to encapsulate the Attester-side complexity of Remote Attestation and credential acquisition.
This allows Attesters to be implemented in a way that abstracts away the details of credential acquisition: both the protocols used and the Credential Acquisition Mechanisms employed, whether minting new (Enrollment), or requesting existing (Retrieval) credentials.
Likewise, the choice between RATS Passport and Background Check models is made opaque to the Attester, further simplifying its development.

--- middle

# Introduction {#intro}

Success of a technology is ultimately measured by its adoption.
The Remote ATtestation procedureS (RATS) Architecture {{!RFC9334}} requires that RATS Relying Parties understand Attestation Results, execute Appraisal Policy for Attestation Results, and have trust in Verifiers.
A change in Evidence may lead to a change in either the Attestation Results or Appraisal Policy for Attestation Results.
One key requirement for successful deployment of Remote Attestation-capable workloads is minimal blast radius: so long as a change in the workload is authorized, the clients and servers it interacts with should not notice any difference.
The minimum blast radius requirement comes from real-world deployments: it is common for authentication and authorization policies on Relying Parties to remain static for long periods of time.
It is therefore impractical to have the Relying Party make complex decisions based on the credential's changing content.

When a workload is moved from a legacy to a remotely attestable Trusted Execution Environment, that workload can use Remote Attestation to obtain a stable and trustworthy Identity Document, while its clients and servers do not notice anything different.
For that, a mechanism is required by means of which a Secret Vault or a Credential Authority takes on the role of RATS Relying Party.
This provides an intermediation between Attestation Results and the RATS-Unaware Relying Parties whose authentication and authorization policies may precede the introduction of Remotely Attestable Workloads and remain static for long periods of time.
For the RATS-Unaware Relying Parties, these adoption barriers are eliminated, as these RUPs are capable of authenticating their clients utilizing Identity Document types they are already familiar with.

In summary, rather than using Remote Attestation directly against the RUP, the Attester uses it to obtain from the RATS Relying Party a key, bearer token or proof-of-possession credential that is compatible with the RUP.
This document details an Architecture by which legacy Identity Document issuance mechanisms are replaced or modified such that functionally identical Identity Documents are issued, but with the additional prerequisite of successful Remote Attestation of the workloads in question.

## Reasons for RATS-Unaware Relying Party Immutability

The most important and most common scenario addressed here is that of a workload that employs Remote Attestation but whose Relying Party has no capacity to process Attestation Results or execute Appraisal Policy for Attestation Results.
This RATS-Unaware Relying Party is typically unable to make the corresponding changes for a number of reasons:

* It may be a compiled object or container provided by a third party
* It may be implemented in a language not easily changed or upgraded with new capabilities
* Such a system may require extensive and significant review by an authority before changes to the core algorithm can be made
* The reluctance to change may come from organizational friction within an enterprise where the remotely attesting workload is organizationally separate from its Relying Party and different priorities of different parts of organization prevent them from moving in lockstep

In all of these cases, it is assumed that the remotely attesting workload can make the necessary changes to perform remote attestation, and that interoperability with the RUP will be preserved so long as the pre-shared key, bearer token, or proof-of-possession credential obtained by the workload following Remote Attestation matches that expected by the RUP.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

* Proof-of-Possession Credential: a credential that requires a private asymmetric signing key to sign statements using this credential
    * PKIX certificate {{RFC5280}}
    * WIMSE Workload Identity Certificate (WIC) and Workload Identity Token (WIT) {{WIMSE}}
    * etc.
* Bearer Token Credential: a credential that does not require proof of possession of a secret to use:
    * Pre-shared symmetric key
    * API key
    * JSON Web Token JWT {{RFC7519}}
    * etc.
* Credential Type: a catch-all term for any concrete credential type from the two lists above
* Credential, a.k.a. Identity Document: an instance of a Credential Type
* Credential Type Identifier: the name of a Credential Type in a Credential Acquisition Mechanism and in the container of {{container}}:
    * `x509`: a PKIX certificate
    * `wic`: a WIMSE Workload Identity Certificate
    * `wit`: a WIMSE Workload Identity Token
    * `jwt`: a JSON Web Token used as a bearer token
    * `api-key`: an API key
    * `psk`: a pre-shared symmetric key
* Credential Acquisition Mechanism: one of any number of existing or future mechanisms for acquiring credentials, such as {{RFC7030}}, {{SPIFFE}}/{{SPIRE}}, {{RFC8555}}, etc.
* Credential Acquisition System (CAS): a client-server architecture comprising a CAS Client and a CAS Server which implements a Credential Acquisition Mechanism
* Credential Acquisition Mode: one of
    1. Credential Enrollment (minting new proof-of-possession credential), or
    2. Credential Retrieval (retrieving an existing, pre-provisioned credential of any Credential Type)
* Replica workloads: workloads that are functionally indistinguishable from the point of view of clients that authenticate to them or servers that they authenticate to; typical in "horizontal scale-out" scenarios where multiple identical workload instances are launched to handle the load in parallel
* Target: an octet string that identifies the RATS-unaware Relying Party for which the Attester seeks credentials.
  Two Targets are the same only when those octets are identical.
  This document does not assign a character encoding or a Unicode normalization.
  A protocol profile specifies how a configured name is encoded into that octet string.
  A profile that starts from Unicode text uses UTF-8 in Normalization Form C ({{RFC5198}}), so the Attester and the RATS Relying Party produce the same octets from the same name.
  Examples of such names are a URI and a SPIFFE ID ({{SPIFFE}}).
* Credential Hint: optional, implementation-defined information supplied by the Attester about the credential it expects.
  The Attester MAY obtain the hint from runtime configuration.
  A RATS Relying Party MAY use the hint, ignore it, or reject the request.
  This document does not specify the hint's syntax or meaning.
* CSK: Credential Signing Key for proof-of-possession credentials; CSKpri and CSKpub refer to the private and public portions, respectively
* CEK: Credential Encryption Key for retrieved secrets; CEKpri and CEKpub refer to the private and public portions, respectively
* Freshness Handle: a Handle as defined in {{INTERACTION-MODELS}} (for example an attestation nonce or an Epoch Marker), bound into Evidence to demonstrate freshness
* Freshness Kind: how freshness is established for one credential acquisition exchange; see {{freshness-kind}}

Note: WITs are JWTs that require key confirmation.
That makes them proof-of-possession credentials, whereas JWTs are used without key confirmation and are thus considered bearer tokens.

## Freshness Kind {#freshness-kind}

This document classifies Evidence freshness for a credential-acquisition exchange by combining the methods in Section 10 of {{RFC9334}} with whether Initiate-Credential-Acquisition ({{Initiate-Credential-Acquisition}}) returns a Freshness Handle.

* `present-*` kinds return a Freshness Handle. The Attester binds that Handle into Evidence ({{binding}}).
* `absent-*` kinds return no Handle. The Attester binds a timestamp from a trusted clock or an epoch marker already held locally, or makes no freshness claim.

The Freshness Kind is one of:

* `absent-timestamp`: no Freshness Handle is returned; the Attester binds a timestamp from a trusted clock into Evidence ({{RFC9334}}, Section 10.1)
* `absent-none`: no Freshness Handle is returned; Evidence carries no freshness claim
* `absent-epoch`: no Freshness Handle is returned; the Attester binds an epoch marker already held locally into Evidence ({{RFC9334}}, Section 10.3)
* `present-nonce`: Initiate-Credential-Acquisition returns a single-use nonce as the Freshness Handle; the Attester binds that Handle into Evidence ({{RFC9334}}, Section 10.2)
* `present-epoch`: Initiate-Credential-Acquisition returns the current epoch marker as the Freshness Handle; the Attester binds that Handle into Evidence and retries Initiate-Credential-Acquisition if the epoch has moved ({{RFC9334}}, Section 10.3)

It is NOT RECOMMENDED to use the `absent-none` Freshness Kind as it creates an opportunity of an unlimited replay of Evidence against the RATS Relying Party.

A Freshness Handle has a lifetime, set by its originator, after which the originator no longer accepts it.
Initiate-Credential-Acquisition MAY return the lifetime with the Handle.
The lifetime SHOULD leave the Attester time to produce the Evidence that carries the Handle: a platform may rate-limit attestation requests, so that an Attester waits several seconds for one report.
A Freshness Handle originator SHOULD NOT set a lifetime below 60 seconds.

A `present-nonce` Freshness Handle is unpredictable (Section 10.2 of {{RFC9334}}): its originator MUST generate it with at least 128 bits of entropy, issue it once and never reuse it.
Its length is set by the protocol profile.
Initiate-Credential-Acquisition takes no requested length.
The Handle enters the Evidence through the digest ({{binding}}), not as the user data itself, so no platform needs a Handle of a particular size.

Under `absent-timestamp`, the RATS Relying Party accepts Evidence whose timestamp is no older than the maximum age its policy sets, and no later than its own clock by more than the skew it tolerates.
Initiate-Credential-Acquisition MAY return that maximum age, so that the Attester knows it.
Section 10.1 of {{RFC9334}} notes that in many TEEs a clock is only available outside the TEE and cannot be trusted by it.
On such a platform the timestamp bounds the age of the Evidence by a clock set by whoever serves the Attester the current time: Evidence made with that clock set ahead is accepted once the RATS Relying Party's clock reaches the timestamp, less the skew, and for the maximum age after that.
A RATS Relying Party that needs a bound on the real age of Evidence uses a `present-*` Freshness Kind, or requires the Attester's time to be attested.

# Design Goals

This architecture is a result of work by the Confidential Computing Consortium's Trustworthy Workload Identity (TWI) SIG {{TWISIGCharter}} which has published a set of Definitions {{TWISIGDef}} and Requirements {{TWISIGReq}}.
The requirements published by the TWI SIG are deliberately high-level.
The design goals specified here are motivated by the TWI SIG requirements, while focusing on a portable and extensible implementation.

1. Must support mechanisms for enrolling (minting new) as well as retrieving (pre-existing) credentials; the workload knows what Credential Type it will need when it launches, but discovers whether it will have to retrieve an existing or enroll a new credential at runtime
2. Must support current and future credential formats:
   * X.509 Certificates
   * WIMSE Workload Identity Certificates (WICs)
   * WIMSE Workload Identity Tokens (WITs)
   * Bearer tokens (JWTs, API Keys)
   * Pre-shared keys
   * Future formats through architectural extensibility
3. Should limit the trust boundary expansion of the Attesting Environment to the minimum
4. Must support, transparently to the Attester, most current and future Credential Acquisition Mechanisms:
   * EST (RFC 7030)
   * SPIFFE/SPIRE
   * ACMEv2 (RFC 8555)
   * Future mechanisms through architectural extensibility
5. Must support Workloads utilizing different Credential Acquisition Mechanisms per-target
6. Must support both Background Check and Passport RATS modes, indistinguishably from the point of view of the Attester
7. Must support most current and future RATS Verifiers, Credential Authorities, and Secret Vaults, transparently to the Attester
8. Must not assume that the Attester has network access
9. Must be compatible with all existing and future Confidential Computing platforms meeting minimum requirements around secure cryptography and evidence generation
10. Should restrict visibility of fetched secrets to the Attester, specifically excluding visibility by the CAS Client and CAS Server

# Architecture

## Attester's Role

1. At the Attester level, all work is performed by a new Acquire-Credential call through a dedicated ENVOY-like {{ENVOY}} Credential Acquisition Interface (CAI) which handles all the underlying complexity; this maximally simplifies Attester development.
2. To acquire credentials, CAI always uses a two-phase sequence:
    1. It requests and obtains a Freshness Kind ({{freshness-kind}}); freshness MAY come from the Verifier, or the Relying Party, or MAY even be empty {{INTERACTION-MODELS}} {{ATTESTATION-FRESHNESS}}
    2. It then generates and sends out Evidence, which is how the Attester demonstrates its security, possession of cryptographic key material, and capabilities
3. The Attester receives either an error or a newly acquired credential

## Required Modifications to Existing Credential Acquisition Mechanisms

It is not a goal, and, at any rate, it is not possible, to leave credential acquisition protocols and mechanisms (EST, SPIFFE/SPIRE, etc.) unmodified.
These mechanisms currently do not support Remote Attestation, for the following reasons:

1. None of the existing broadly deployed Credential Acquisition Mechanisms support this two-phase sequence.
2. The credentials that these existing mechanisms return are typically visible in plaintext to the control plane (the CAS Client and the CAS Server), whereas it is a common requirement to keep the knowledge of authentication secrets to the Attesters and a small number of trusted services, such as Secret Vaults and HSMs.

CAS protocols that are supported must therefore be able to carry Initiate-Credential-Acquisition, and must be capable of fetching and returning sealed, rather than plaintext, secrets.
All Credential Acquisition Mechanisms examined to date appear extensible to accommodate such changes without a lot of additional effort, and without risking backwards compatibility.

## Architecture Overview

At the high level, the TACRA architecture allows an Attester to obtain credentials from either a Credential Authority or a Secret Vault, both RATS Relying Parties, by interacting with these Relying Parties and the Verifier through an untrusted Credential Acquisition System (CAS).
The CAS can be any existing system, such as Enrollment over Secure Transport (EST), Secure Production Identity Framework for Everyone (SPIFFE/SPIRE), Automated Certificate Management Environment (ACMEv2), etc., extended with additional commands related to Remote Attestation.
The job of the Credential Acquisition System is to carry messages between the Attester and these back-end services using the Credential Acquisition System's own protocol.
This is illustrated below.

~~~~ ascii-art
                                      Enroll     +------------+
                               +-----------------> Credential |
                               |  +--------------+ Authority  |
                               |  |  Credential  +----+--^----+
             Initiate/         |  |                   |  |
             Enroll/           |  |                   |  |
+----------+ Retrieve  +-------+--v----+         +----v--+----+
|          +----------->  Credential   +--------->            |
| Attester |           |  Acquisition  |         |  Verifier  |
|          <-----------+    System     <---------+            |
+----------+ Initiate- +-------+--^----+         +----+--^----+
             Response/         |  |                   |  |
             Credential        |  |                   |  |
                               |  |  Credential  +----v--+----+
                               |  +--------------+   Secret   |
                               +----------------->   Vault    |
                                     Retrieve    +------------+
~~~~
{: #fig-hla title="High-Level TACRA Architecture"}

A more detailed architecture is illustrated below.

~~~~ ascii-art
{::include tacra_architecture.txt}
~~~~
{: #fig-tacra title="Detailed TACRA architecture"}

The CAS comprises a client and a server.
The CAS Client is presumed to be running on the Attester's system, but outside the Attesting Environment.
The CAS Server is a remote service invoked by the CAS Client over the CAS protocol.
Which CAS protocol is used MUST remain opaque to the Attester.

The Attester (the workload) runs inside an Attesting Environment, such as a Confidential Computing Trusted Execution Environment or TEE.
It obtains credentials by invoking the Credential Acquisition Interface (CAI), defined in this document.
CAI insulates the Attester from all the details of platform-specific and protocol-specific aspects and services involved in Remote Attestation and credential enrollment/retrieval.
The CAI MAY be a statically or dynamically linked library, an Envoy-style sidecar, or any other mechanism, but it MUST be part of the Attesting Environment.

CAI interacts with the outside world on behalf of the Attester via two channels:

1. With the underlying hardware platform to utilize its platform-specific functions, such as generating keys and obtaining evidence, via the platform-type-specific plugin, and
2. With the Credential Acquisition System Client, via the well-defined Credential Acquisition API (CAAPI), also outlined later in this document.

## Architecture Meeting Design Goals {#design-goals-mapping}

In the text that follows, numbers in the format "(Goal #)" refer to the corresponding numbered items in the list of Design Goals in the opening section of this document.

CAAPI and the Platform Plug-in being the only two communication mechanisms needed to interact with the outside world, no network or storage stack are needed by the Attester (Goal 8).
The server side of CAAPI is part of the CAS Client.
There can be as many Credential Acquisition Client implementations as there are Credential Acquisition Mechanisms (Goal 4): EST Client, SPIRE Agent, etc.
There is no restriction against multiple Credential Acquisition Mechanisms collectively serving the same Attester, with different mechanisms utilized for different targets (Goal 5).
Existing CAS Clients are extended to support Remote Attestation via dedicated CAS Client Plug-ins.

The Credential Acquisition System controls which Credential Types and which Credential Acquisition Mode (enrollment, retrieval) can be offered to the Attester for any Attester-supplied target, without the Attester's knowledge or involvement (Goal 1).
If a Credential Type specified by the Attester is unavailable due to Credential Acquisition System limitations, an error will result.
It is an administrative error to pair an Attester with a Credential Acquisition System that is unable to supply it with the Credential Type(s) it requires.

The Credential Acquisition Server implements the server side of the corresponding Credential Acquisition Mechanism and interacts with the RATS Verifier, the Identity Provider (e.g., a Credential Authority for minting new certificates) and the Secret Vault for fetching existing keys or credentials, on the Attester's behalf (Goal 7).
For authenticated Retrieval, the Attester holds a Secret Vault verification key or PKIX trust anchor rather than connecting to a specific Secret Vault endpoint; using a PKIX trust anchor with `x5c` ({{container}}) keeps individual Secret Vault instances and key rotations transparent to the Attester (Goal 7).
The Credential Types supported by this Architecture are limited only by what the Credential Acquisition System can support (Goal 2).
Existing Credential Acquisition Servers are extended to support Remote Attestation via dedicated CAS Server Plug-ins.
The CAS Server's interactions with the Verifier are those of a conduit, not of a Relying Party.
When Initiate-Credential-Acquisition returns a Verifier-originated or RATS Relying Party-originated Freshness Handle, the CAS Server obtains that Handle and forwards it; it MUST NOT generate `present-nonce` or `present-epoch` values.
In the Passport model, the CAS Server forwards Evidence to the Verifier and forwards the resulting Attestation Results to the Credential Authority or Secret Vault, which take on the role of the Relying Parties that execute Appraisal Policy for Attestation Results.
In the Background Check model, the Relying Party typically obtains Attestation Results from the Verifier directly; the CAS Server need not be on that path.
The CAS Server MUST NOT appraise, modify, or replace Attestation Results.
These Verifier exchanges are opaque to the Attester.

This arrangement shields the Attester developers from having to know the details of the platform on which the Attester runs (Goal 9).
It restricts the unavoidable expansion of the Attesting Environment to the smallest possible amount (Goal 3).
There is no difference, from the standpoint of the Attester, whether the RATS Passport or Background Check model is being used (Goal 6).

Under the covers and opaquely to the Attester, the Credential Acquisition Interface discovers and utilizes one of two Credential Acquisition Modes: Enrollment and Retrieval.
Enrollment corresponds to minting new proof-of-possession credentials, and Retrieval is used to fetch preshared keys, bearer tokens and shared proof-of-possession credentials (e.g., for Replica workloads).
In both cases, the associated secrets remain opaque to the CAS at all times (Goal 10) even if the credential, such as an X.509 certificate, is public and can be returned in plaintext.

* Enrollment: the Credential Acquisition Interface generates a CSK and a CSR. The CSR carries CSKpub and, being self-signed, proves possession of CSKpri. The CSR MUST be bound to the Evidence as specified in {{binding}}, so that the Credential Authority can be sure the CSR was produced on the Attester's platform that the Evidence describes. Carrying Evidence inside the CSR ({{CSR-ATTEST}}) does not replace this binding.
* Retrieval: the Credential Acquisition Interface generates an asymmetric encryption key CEK. CEKpub MUST be bound to the Evidence as specified in {{binding}}. The resulting secrets are sealed to CEKpub so that only the Attester in possession of CEKpri can read them, and signed by the Secret Vault so that the Attester can authenticate the sealer ({{container}}).

During both Enrollment and Retrieval, the Attester MAY supply a Credential Hint.
During Enrollment, a Credential Authority MAY use the Credential Hint when assigning a Subject Alternative Name or other certificate properties.
During Retrieval, a Secret Vault maps the Attestation Results to a credential group: stable for replica workloads, and distinct across security domains, tenants and the credentials it releases.
That mapping is performed per the RATS Relying Party's policy; this document does not specify the identifier.
An example of a mapping, not a requirement: SHA-256 over the length-prefixed concatenation, as {{binding}} prefixes, of an octet string the Secret Vault derives from the Attestation Results, the Target and an octet string that names the release policy.
It is derived from the Attestation Results and not from the Evidence, so that freshness does not change the group.

A Secret Vault MAY use the Credential Hint to select among the credentials that mapping allows for the attested context.
The hint MUST NOT enlarge that set: a CAS that rewrites it obtains nothing the policy would not release, for that Target, to the attested workload the Attestation Results describe.
The RATS Relying Party MAY reject the request if it will not honor the hint.

A Credential Authority MAY include information from the Attestation Results in the credential, for parties that accept the credential and can act on that information.
In that case, the Credential Authority is responsible for ensuring that what it adds does not break RATS-unaware Relying Parties.
For example, it keeps the addition small and, in a certificate, places it in a non-critical extension, which a certificate-using system that does not recognize may ignore (Section 4.2 of {{RFC5280}}).
Attestation Results can reveal much about the Attester's platform (Section 11 of {{RFC9334}}), and every party the credential is presented to can read what it carries, so the Credential Authority SHOULD limit what it adds to what those parties need.

## Binding Credential Keys to Evidence {#binding}

The Evidence of a credential-acquisition exchange MUST carry a digest of four values in its user data, the field of the Evidence whose content the Attester chooses:

1. the freshness element of the Freshness Kind ({{freshness-kind}}): the Freshness Handle for the `present-*` kinds, the locally held epoch marker for `absent-epoch`, the Attester's timestamp for `absent-timestamp`, and the empty string for `absent-none`;
2. the Target of the corresponding Initiate-Credential-Acquisition call;
3. the subject: for Enrollment, the CSR, which carries CSKpub and proves possession of CSKpri; for Retrieval, CEKpub;
4. the acceptable algorithms: the list that the corresponding Initiate-Credential-Acquisition call returned, in the order in which it returned them: for Enrollment, the signature algorithms the Credential Authority accepts for the CSK; for Retrieval, the HPKE suites the Secret Vault accepts.

The digest is computed over the octet string

~~~
binding_input = len32(freshness) || freshness
             || len32(target)    || target
             || len32(subject)   || subject
             || len32(ciphers)   || ciphers
~~~

where:

* `len32(x)` is the length of `x` in octets, as a 32-bit big-endian unsigned integer;
* `freshness` is the freshness element; a timestamp is an 8-octet big-endian unsigned count of seconds since 1970-01-01T00:00:00Z;
* `target` is the Target octet string; it is not recoded or normalized when the digest is computed: the octets the Attester bound are the octets the RATS Relying Party recomputes over;
* `subject` is, for Enrollment, the DER encoding of the CSR; for Retrieval, CEKpub in the encoding the Credential Acquisition Mechanism carries it in, which the protocol profile specifies.
* `ciphers` is the list of acceptable algorithms: for each algorithm, in the order of the list, `len32(name) || name`, where `name` is the name of the algorithm in the octets the Credential Acquisition Mechanism carries it in, which the protocol profile specifies; a name is not recoded or normalized, and the list is not reordered.

The length prefixes make the encoding unambiguous: no two different sequences of values produce the same octets.
The digest is SHA-512 ({{RFC6234}}) where the user data is 64 octets, e.g., REPORT_DATA of AMD SEV-SNP and REPORTDATA of Intel TDX.
For a field of another size, a protocol profile specifies a hash whose output is the size of the field.

A configured target name that is not already an octet string, such as a URI typed into Attester runtime configuration, is encoded once, by the rule the protocol profile sets, before it is supplied as the Target of Initiate-Credential-Acquisition, Enroll-Credential or Retrieve-Credential.
The RATS Relying Party applies that same rule to the Target in its policy.
Look-alike Unicode strings remain distinct Targets; a profile that uses DNS names specifies how those names are prepared.

The list of acceptable algorithms is in the order of preference of the Credential Authority or Secret Vault that accepts them, the most preferred algorithm first.
The Attester MUST generate the CSK or the CEK for the first algorithm of the list that it supports, and MUST NOT continue the exchange when it does not support any of them.
The list reaches the Attester through the CAS, which carries it and does not choose from it.

The Verifier MUST report in the Attestation Results the value of the user data of the Evidence it appraised.
Where the expected value of the user data is submitted with the Evidence, as in challenge-response appraisal, it is that value, after the Verifier has checked that the Evidence carries it.
The Credential Authority (Enrollment) or Secret Vault (Retrieval) MUST recompute the digest from the freshness element and the Target of the request, the CSR or CEKpub it received, and the list of algorithms it accepts for that request, in the order in which it returns them at Initiate-Credential-Acquisition.
It MUST reject the request unless the result equals the value reported in the Attestation Results.
A list that changes between the two calls of an exchange fails that exchange in the same way, and the Attester can initiate again.
This is the same in the Passport and the Background Check model: either way, the Relying Party compares against a value the Verifier took from, or checked against, the appraised Evidence, never one it has from the CAS alone.

The Freshness Kind reaches the Attester through the CAS, so the Relying Party MUST take the Freshness Kind for a Target from its own policy, not from the request.
The freshness element MUST be checked under that kind before a credential is issued or released.
For the `absent-*` kinds, which return no Freshness Handle, the Relying Party makes that check.
For the `present-*` kinds, the Freshness Handle is either Verifier-originated or RATS Relying Party-originated.
The party that issues a Freshness Handle checks it.
A party, the Verifier included, MUST NOT issue a Freshness Handle that it cannot check:

* Verifier-originated: the Verifier issues the Handle and checks it, and the Relying Party relies on the Verifier's check, never on the request alone. The Evidence carries the digest, not the Handle. The Verifier therefore either recomputes the digest from the four values or, in the Background Check model, checks at the Relying Party's request the same Handle the Relying Party used to recompute the digest.
* RATS Relying Party-originated: the Credential Authority (Enrollment) or Secret Vault (Retrieval) issues the Handle and checks it itself. A `present-nonce` Handle is one it issued and has not been used before. A `present-epoch` Handle is the current epoch marker.

Because the CAS is untrusted ({{untrusted-cas}}), each value mitigates a threat:

* without the Target, the CAS could initiate, at the intended Relying Party, for a Target the Attester did not ask for;
* without the freshness element, it could replay;
* without the CSR or CEKpub, it could substitute a key.
* without the list of acceptable algorithms, it could remove the stronger algorithms from the list or reorder it, and the Attester would use a weaker algorithm that the Relying Party still accepts.

The digest shows that the attested environment chose this CSR or CEKpub.
The private keys generated inside the Attesting Environment, CSKpri and CEKpri, MUST NOT leave it.
The digest does not prove it: a public key or its hash in platform Evidence does not by itself demonstrate where its private key is (Section 6.1 of {{CSR-ATTEST}}).
For Enrollment the subject is the finished CSR, so Evidence that carries this digest cannot travel inside that CSR, as the attribute of {{CSR-ATTEST}} does, and {{CSR-ATTEST}} does not replace this binding.
A CSR MAY carry further attestations about its key under {{CSR-ATTEST}}.
A Credential Authority that relies on such further attestations ensures that their binding to the key has been validated, as Section 6.1 of {{CSR-ATTEST}} requires.

The binding carries no Relying Party identifier.
Which RATS Relying Party serves the Attester, and what a deployment does about it, is described in {{untrusted-cas}}.

Producing the binding is the responsibility of the Platform Plug-in, because where the user data lives is platform-specific.
It takes one of three forms:

* Direct: the Attesting Environment writes the digest into a guest-chosen field of the hardware Evidence. Examples are REPORT_DATA of an AMD SEV-SNP attestation report, REPORTDATA of an Intel TDX quote, and the user data of an AWS Nitro attestation document.
* Nested: a lower layer owns that field (for example, a paravisor that sets it at boot), and the digest travels in a nested attestation whose user data the guest controls, such as a vTPM quote.
* Provider-scoped: the Evidence is signed by a key shared across a provider's fleet and identifies the provider's key domain rather than a device. The binding holds, but a Relying Party whose policy requires a per-device identity rejects such Evidence.

A Relying Party MUST NOT assume the Direct form; it learns the form from the Attestation Results or from its appraisal policy.

This binding ties the CSR or CEKpub to the Attester's platform, to the intended Relying Party and Target, and to freshness.
It ties the algorithm of that key to the list it was chosen from.
It does not by itself tie the exchange to the channel over which the credential is acquired.
It does not cover the Credential Type or the Credential Hint, which the CAS can change.
A RATS Relying Party MUST NOT issue or release a credential beyond what its policy allows for the attested context.

## Sealing the Released Credential {#container}

In Retrieval, the Secret Vault releases a credential bundle inside a container sealed to CEKpub ({{binding}}).
The CAS carries CEKpub and the container, and it is not trusted ({{untrusted-cas}}).
Sealing keeps the bundle confidential from the CAS, but encryption to CEKpub alone does not tell the Attester who sealed the container: anyone who saw CEKpub could seal a container of its own choosing.
To authenticate the sealer across both classical and post-quantum KEMs, the Secret Vault signs the sealed container.
HPKE Auth mode (Section 5.1.3 of {{RFC9180}}) is not used because post-quantum and hybrid KEMs such as MLKEM768-P256 ({{HPKE-PQ}}) do not support Diffie-Hellman `AuthEncap`; signing the container keeps origin authentication independent of the HPKE suite.

The container is an agreement between the Secret Vault that seals it and the Attester that opens it.
The Credential Acquisition Mechanism carries it and does not read it, so this document specifies it, and a protocol profile names only the suites a Secret Vault accepts.
The construction is as follows.

1. The Secret Vault seals the bundle to CEKpub with HPKE in base mode (Section 5.1.1 of {{RFC9180}}), with the `info` and the associated data below.
2. `info` is the length-prefixed concatenation, as in {{binding}}, of the label `tacra hpke-base v1`, the Target and the freshness element of the request. The label is ASCII, without a terminating NUL.
3. The associated data names the credential group, the Target, the freshness element and the Credential Hint of the request, in the encoding below. The AEAD authenticates it, and the Attester checks that it names what its Evidence bound.
4. The container carries the encapsulated key, the ciphertext and the associated data, and names its suite.
5. For authenticated Retrieval (required when releasing secrets), the Secret Vault signs the container over `sig_input` below with its container-signing key and carries the result in the `signature` member.

The mandatory HPKE suite is KEM DHKEM(P-256, HKDF-SHA256) (identifier 0x0010), KDF HKDF-SHA256 (0x0001) and AEAD AES-256-GCM (0x0002), all of {{RFC9180}}.
Implementations MUST support it.
A Secret Vault and an Attester MAY use another suite of the HPKE registries ({{RFC9180}}), named as those registries name its KEM, KDF and AEAD, the hybrid KEM MLKEM768-P256 of {{HPKE-PQ}} for instance.
Which suites a Secret Vault accepts, the Credential Acquisition Mechanism tells the Attester at Initiate-Credential-Acquisition.

The container is a JSON object ({{RFC8259}}), the `encrypted-credential-bundle` below, in CDDL ({{RFC8610}}).
A byte string is carried as a text string holding its unpadded base64url encoding (Section 5 of {{RFC4648}}), as the control operator `.b64u` defines it (Section 2.1 of {{RFC9741}}).
The associated data is the JSON Canonicalization Scheme serialization ({{RFC8785}}) of the `aad` object, and the plaintext is the JCS serialization of a `credential-bundle` object.
In `aad`, `target` is the Target octet string of the request.
`handle` is the freshness element and is present when the request carried one, and `credential_hint` is present when the request carried one.
The Attester compares the decoded `target` octets to the Target of the request; they are the same Target only when those octets are identical.

~~~ cddl
encrypted-credential-bundle = {
  container: "hpke-base",
  suite: {
    kem: text,
    kdf: text,
    aead: text,
  },
  enc: text .b64u bytes,
  ciphertext: text .b64u bytes,
  aad: {
    group_id: text,
    target: text .b64u bytes,
    ? handle: text .b64u bytes,
    ? credential_hint: text,
  },
  ? signature: container-signature,
}

container-signature = {
  alg: text,
  sig: text .b64u bytes,
  ? kid: text,
  ? x5c: [+ text .b64u bytes],
}

credential-bundle = {
  credential_items: [+ credential-item],
  ? metadata: { * text => any },
}

credential-item = {
  type: text,
  value: text .b64u bytes,
  ? format: text,
  ? kid: text,
  ? purpose: [+ text],
  ? algorithm: text,
  ? exportable: bool,
  ? shared: bool,
}
~~~

Each credential item carries a Credential Type as its `type` and the credential as its `value`, the unpadded base64url of the credential's octets.
Those octets are a DER certificate for `x509` and `wic`, the key octets for `psk`, and the UTF-8 encoding of the token for `wit`, `jwt` and `api-key`.
`format`, when present, names another encoding of those octets, which the Secret Vault and the Attesters it serves agree on out of band.
When the Secret Vault releases an `x509` or `wic` credential together with its private key, the private key is a separate credential item in the same bundle.
The `type` of that item is the Credential Type of the certificate, its `format` is `pkcs8`, and its octets are a DER PrivateKeyInfo ({{RFC5958}}).
`kid`, `purpose`, `algorithm`, `exportable` and `shared` are the key-block attributes the Secret Vault's policy sets.
`metadata` MAY carry `validity_seconds` (integer) and `secret_version` (string).

In `container-signature`, `alg` names the signature algorithm using the IANA JSON Web Signature and Encryption Algorithms registry ({{RFC7518}}).
Implementations MUST support `ES256` (ECDSA using P-256 and SHA-256, with the fixed-length `R || S` signature encoding of Section 3.4 of {{RFC7518}}).
A Secret Vault and an Attester MAY use other signature algorithms from that registry, including post-quantum signature algorithms such as ML-DSA.
The signature `sig` is computed over the length-prefixed octet string (using `len32` as in {{binding}}):

~~~
sig_input = len32(label)       || label
         || len32(alg)         || alg
         || len32(cek_pub)     || cek_pub
         || len32(bundle_body) || bundle_body
~~~

where:

* `label` is the ASCII string `tacra container-sig v1`, without a terminating NUL;
* `alg` is the UTF-8 encoding of `signature.alg`;
* `cek_pub` is the CEKpub octet string of the Retrieve-Credential request, in the exact encoding bound in {{binding}};
* `bundle_body` is the JCS serialization ({{RFC8785}}) of the `encrypted-credential-bundle` object with the `signature` member omitted.

Binding `cek_pub` into `sig_input` ties the Secret Vault's signature to the Attester's specific ephemeral key.
A container sealed and signed for a different CEKpub therefore fails signature verification before decryption, even when its `aad` matches.
`kid`, when present, identifies the Secret Vault's verification key.
`x5c`, when present, carries a leaf-first PKIX certificate chain ({{RFC5280}}) whose leaf public key corresponds to the signing key, with each DER certificate encoded using `.b64u`.

To preserve Design Goal 7 (Secret Vaults transparent to the Attester) and Design Goal 8 (no network access assumed at the Attester), the Attester obtains Secret Vault verification material out of band, either globally for its deployment or scoped per Target:

* Configured Secret Vault public keys (matched directly or via `kid`); or
* Configured PKIX trust anchors ({{RFC5280}}), allowing Secret Vault instances to change or rotate container-signing keys transparently without reconfiguring Attesters when `x5c` is included (Goal 7).
  When validating `x5c`, the Attester MUST validate the chain to a configured trust anchor per {{RFC5280}}, verify that the leaf certificate authorizes digital signatures, and enforce an identity constraint on the leaf certificate (such as a Subject Alternative Name or dedicated Extended Key Usage), unless the trust anchor is dedicated exclusively to Secret Vault container-signing keys.

Secret Vault verification material (public keys, trust anchors, and identity constraints) MUST be part of the software or configuration that the Evidence attests (for example, measured image or attested configuration).
Where a deployment supplies or modifies that verification material through an input not covered by the Evidence, whoever controls that input can replace the key or anchor and sign a container of its own ({{untrusted-cas}}).

Validation per {{RFC5280}} depends on the current time.
Where the Attester's clock is an input that the Evidence does not cover ({{freshness-kind}}), the party that sets it can make an expired certificate validate again, and the Attester does not fetch revocation status (Goal 8).
On such platforms, a deployment retires a container-signing key by updating the verification material (public keys or trust anchors) that the Evidence attests.

When Retrieval releases bearer tokens, private keys, pre-shared keys, or any other secret whose substitution by the CAS would compromise the Attester (such as a key-encryption key), the Secret Vault MUST include `signature`.
The Attester MUST hold attested Secret Vault verification material and MUST verify `signature` before unsealing the ciphertext with CEKpri.
This authenticates that the container was sealed by the Secret Vault rather than forged by the CAS to the Attester's CEKpub.
Unauthenticated Retrieval (omitting `signature` and Secret Vault verification material) MUST NOT be used for secrets; it is restricted to public material whose authenticity the Attester verifies independently (for example, a public certificate chaining to a trusted CA).

The Attester, through its Credential Acquisition Interface, MUST perform the following checks in order:

1. Before opening `ciphertext` with CEKpri, refuse a container whose `aad` does not name its Target, its freshness element and its Credential Hint, or whose `suite` it does not support.
2. When Secret Vault verification material is configured, before opening `ciphertext` with CEKpri, refuse a container that omits `signature`, uses an unsupported or unconfigured `alg`, fails `x5c` validation (including its identity constraint), or fails signature verification over `sig_input`.
3. Only after steps 1 and 2 pass, unseal `ciphertext` using CEKpri.
4. When no Secret Vault verification material is configured (unauthenticated Retrieval), refuse any `credential-item` in the unsealed bundle that carries a secret (including `psk`, `api-key`, `jwt`, or an item with `format` `pkcs8`), since `Credential Type` `x509`, `wic`, or `wit` alone does not indicate before unsealing whether a private key item is present.

A container that the Secret Vault sealed for a different request fails step 1 when its `aad` differs; when its `aad` matches, it fails step 2 where verification material is configured (because `cek_pub` does not match) and fails to unseal under CEKpri in any case.
A container sealed by the CAS to the Attester's CEKpub fails step 2 when verification material is configured, because the CAS does not possess the Secret Vault's container-signing key ({{untrusted-cas}}).

CEKpub travels in the encoding its KEM defines, and those octets are the subject of the binding ({{binding}}).
For a Diffie-Hellman KEM that is the DER encoding of a SubjectPublicKeyInfo ({{RFC5280}}).
For DHKEM(P-256, HKDF-SHA256) it is one for id-ecPublicKey on prime256v1 ({{RFC5480}}), whose subjectPublicKey holds the uncompressed point (Section 2.2 of {{RFC5480}}).
Those 65 octets are the recipient public key that HPKE deserializes (Section 7.1.1 of {{RFC9180}}).
For the KEMs of {{HPKE-PQ}}, which have no SubjectPublicKeyInfo form, it is the encapsulation key itself.
The Attesting Environment MUST generate a brand new CEK for each Retrieve-Credential request.

## Conveyance of RATS Conceptual Messages {#conveyance}

Section 12.2 of {{RFC9334}} states that a relaying entity that is neither the Attester nor the intended Verifier should not expect to have access to Evidence.
TACRA deliberately augments that model by defining the CAS Client and CAS Server, at the logical architecture level, as a Conveyance Relay.
Because the Attester is not assumed to have network access (Goal 8) and does not know which Verifier or RATS Relying Party serves a Target (Goal 7), RATS Conceptual Messages travel through the CAS over hop-by-hop secure channels: local CAAPI between the Attester and the CAS Client, and authenticated, encrypted transport between the CAS Client, CAS Server, Verifier, and RATS Relying Party.
In the logical Conveyance Relay role, the CAS Client and CAS Server do not assume the RATS Attester, Verifier, or Relying Party roles and MUST NOT appraise Evidence or Attestation Results; because Evidence and Attestation Results are signed by the Attester and Verifier respectively, the CAS cannot undetectably modify or fabricate them, and it MUST forward the outer CMW unmodified.
In the Background Check model, the Conveyance Relay carries Evidence only; in the Passport model, the CAS Server also carries Attestation Results from the Verifier to the RATS Relying Party.

As Section 6 of {{RFC9334}} permits, a concrete deployment MAY aggregate the logical Conveyance Relay role with one or more back-end Trusted Service roles (Secret Vault, Credential Authority, Verifier, or any combination of them) inside a single deployed entity when operational or integration constraints require it.
More generally, any back-end Trusted Service (a Secret Vault, a Credential Authority, or a Verifier) that is difficult to modify can be split into a TACRA-aware adapter ("Head") and an unmodified core ("Backend"), with the Head placed either inside the Trusted Service's security boundary or co-located with the CAS Server, in any combination.
{{fig-cas-colocation}} illustrates these two security-boundary options:

~~~~ ascii-art
Option 1 (co-located adapter):
+------------------------------+       +--------------+
| +------------+   +---------+ |       |              |
| | CAS Server |-->| TS Head |-------->|  TS Backend  |
| +------------+   +---------+ |       |              |
+------------------------------+       +--------------+

Option 2 (separate boundaries; preferred per Goal 10):
+--------------+       +------------------------------+
|              |       | +---------+   +------------+ |
|  CAS Server  |-------->| TS Head |-->| TS Backend | |
|              |       | +---------+   +------------+ |
+--------------+       +------------------------------+

TS = Trusted Service (Secret Vault, Credential Authority, or
Verifier). Outer boxes denote security boundaries; inner boxes
denote functional components within the same boundary.
~~~~
{: #fig-cas-colocation title="Security boundaries for CAS Server role co-location"}

Whenever a deployed entity aggregates a Trusted Service role or Head with the CAS Server, that combined entity inherits the trust requirements and data visibility of every role it hosts: for a Secret Vault, Option 1 exposes plaintext retrieved secrets to the combined CAS Server and Secret Vault Head before sealing to CEKpub (relaxing Design Goal 10) and therefore requires trusting that combined entity as a Secret Vault rather than as an untrusted conduit, whereas Option 2 keeps the CAS Server strictly outside the Secret Vault's security boundary and is preferred (Goal 10).
The same trust-boundary consequence holds whenever the CAS Server is co-located with a Credential Authority, a Verifier, or any combination of those Trusted Services.

To keep attestation payloads portable across Credential Acquisition Mechanisms (Goals 4 and 5) so that workloads and back-end services can switch between or combine mechanisms (such as EST, SPIFFE/SPIRE, and ACMEv2) without per-protocol Evidence framing, Evidence conveyed between the Attester, the CAS, and the Verifier (or RATS Relying Party), as well as Attestation Results relayed by the CAS Server in the Passport model, MUST be encapsulated in a RATS Conceptual Message Wrapper ({{RFC9999}}).
A CMW record (Section 3.1 of {{RFC9999}}, carrying the media type or CoAP content format of {{RFC7252}}, the conceptual message bytes, and an optional conceptual message indicator) carries a single Evidence or Attestation Results object; a CMW collection (Section 3.3 of {{RFC9999}}) MAY be used when a composite or layered Attester ({{binding}}, such as a hardware quote paired with a nested vTPM quote) produces multiple pieces of Evidence.
Protocol profiles MUST specify the CMW serialization (`application/cmw+json` or `application/cmw+cbor`, Section 3 of {{RFC9999}}) and how the CMW is carried in the profile's messages.
The CAS Client and CAS Server MUST treat the payload inside a CMW as opaque and forward the CMW unmodified; they MAY inspect outer wrapper metadata (such as media type or size) only to enforce profile policy or size limits.

In baseline TACRA conveyance, the Evidence inside a CMW is signed rather than encrypted, so the Conveyance Relay can inspect it in transit ({{untrusted-cas}}).
Deployments that cannot permit the CAS to read Evidence (and therefore require the confidentiality property of Section 12.2 of {{RFC9334}}) MAY use a profile that wraps Evidence encrypted end to end to the Verifier's public key (for example, as an encrypted media type carried inside a CMW), keeping CMW conveyance and CAS routing unchanged.
Credential Acquisition Mechanisms are not required to interpret encrypted Evidence; a mechanism that carries CMWs supports it as long as its policy permits the encrypted media type.
Whether the Attester (through CAI) encrypts Evidence for a given Target, and under which Verifier public key, MUST be determined by attested configuration rather than an unattested CAS discovery response, so an untrusted CAS cannot downgrade encrypted Evidence to plaintext.
End-to-end Evidence encryption avoids shared symmetric keys across Attesters, but it requires provisioning and rotating an attested Verifier public encryption key or trust anchor at the Attester, which reduces Verifier transparency (Goal 7) and introduces the same attested-configuration requirement as Secret Vault verification material ({{container}}).

## Summary of RATS Roles

| TACRA Component | RATS Role | Remarks |
| :--- | :--- | :--- |
| Attester | Attester | Attesting Environment extended and complemented by CAI, CAAPI, Platform Plug-in |
| CAI | Part of Attester | Library or Sidecar assisting Attester in obtaining credentials |
| Platform Plug-in | Part of Attester | Invoked by CAI to perform platform-specific Remote Attestation and key generation operations |
| CAAPI Client | Part of Attester | Invoked by CAI to communicate with CAS Client |
| CAS Client | Conveyance Relay (augments {{RFC9334}}) | CAS Client extended by Remote Attestation Plug-in; carries {{RFC9999}} CMWs without appraising; SHOULD be outside the Attester's trust boundary and, wherever it runs, is trusted for nothing beyond carrying messages ({{conveyance}}, {{untrusted-cas}}) |
| CAS Server | Conveyance Relay (augments {{RFC9334}}) | CAS Server extended by Remote Attestation Plug-in; logically forwards Freshness Handles and {{RFC9999}} CMWs carrying Evidence (and, in Passport mode, Attestation Results) without appraising; in deployment, MAY be co-located with a CA, Verifier, or Secret Vault sealing front-end per Section 6 of {{RFC9334}} ({{conveyance}}) |
| Secret Vault | RATS Relying Party | Invoked in the Retrieval variant of this architecture; seals what it releases to CEKpub and signs the container, opaquely to CAS Client and CAS Server ({{container}}) |
| Credential Authority | RATS Relying Party | Invoked in the Enrollment variant of this architecture |
| Verifier | Verifier | No changes in RATS Verifier role or implementation |
| RATS-Unaware Relying Party | None | No changes in RUP role or implementation |
{: #tab-rats-roles title="RATS roles in TACRA"}

# Credential Acquisition API (CAAPI)

The Credential Acquisition API allows the Attester to communicate with the Credential Acquisition System.
These APIs are invoked by the Credential Acquisition Interface, covered in the next section.
CAAPI can be implemented using any mechanism suitable for interprocess communication, including but not limited to Protobuf/gRPC.
Here only the high-level description is provided.

## Initiate-Credential-Acquisition {#Initiate-Credential-Acquisition}

Initiates the credential acquisition process by obtaining Freshness and validating that the indicated Target name, Credential Type, and Credential Hint, if any, are supported by the CAS.

Parameters:

* Target name: the octet string of the Target definition, for example a profile-encoded URI of the RUP
* Credential Type the Attester plans to use with this Target
* Credential Hint (optional) the Attester wishes to communicate when obtaining the credential

Returns:

* On success:
    * Credential acquisition mechanism: "enroll" or "retrieve"
    * Freshness Kind ({{freshness-kind}}): one of `absent-timestamp`, `absent-none`, `absent-epoch`, `present-nonce`, or `present-epoch`
    * Freshness Handle, when the Freshness Kind is `present-nonce` or `present-epoch`
    * Lifetime of the Freshness Handle, when one is returned (optional, {{freshness-kind}})
    * Maximum Evidence age, when the Freshness Kind is `absent-timestamp` (optional, {{freshness-kind}})
    * The signature algorithms the Credential Authority accepts for the CSK, in its order of preference, the most preferred first, when the Credential Acquisition Mode is Enrollment
    * The HPKE suites of the container ({{container}}) the Secret Vault accepts, in its order of preference, the most preferred first, when the Credential Acquisition Mode is Retrieval
* On failure: enumerated reason for failure, such as:
    * Invalid Target
    * Unsupported Target
    * Unsupported Credential Type
    * Invalid Credential Hint
    * Server error: permission failure
    * Server error: server too busy; try again later
    * Server error: server unreachable

The list of signature algorithms or of HPKE suites is the fourth value of the binding ({{binding}}): the Attester chooses from it, and the CAS cannot tamper with it.

## Enroll-Credential

Enrolls (mints) a new proof-of-possession credential.

Parameters:

* Target name matching that of the corresponding Initiate-Credential-Acquisition call
* Credential Type matching that of the corresponding Initiate-Credential-Acquisition call
* Freshness element of {{binding}}: the Freshness Handle returned by the corresponding Initiate-Credential-Acquisition call, the locally held epoch marker, or the Attester's timestamp; absent for `absent-none`
* Evidence carrying the binding of {{binding}}
* CSR bound to the Evidence as specified in {{binding}}; the CSR carries CSKpub and proves possession of CSKpri
* Credential Hint (optional) matching that of the corresponding Initiate-Credential-Acquisition call

Returns:

* On success: plaintext newly enrolled (minted) credential of the requested type
* On failure: enumerated reason for failure, such as:
    * Invalid Target
    * Unsupported Target
    * Unsupported Credential Type
    * Rejected or unsupported Credential Hint
    * Server error: Remote Attestation failure
    * Server error: permission failure
    * Server error: server too busy; try again later
    * Server error: server unreachable

## Retrieve-Credential

Retrieves (fetches pre-existing) credential.

Parameters:

* Target name matching that of the corresponding Initiate-Credential-Acquisition call
* Credential Type matching that of the corresponding Initiate-Credential-Acquisition call
* Freshness element of {{binding}}: the Freshness Handle returned by the corresponding Initiate-Credential-Acquisition call, the locally held epoch marker, or the Attester's timestamp; absent for `absent-none`
* Evidence carrying the binding of {{binding}}
* CEKpub bound to the Evidence as specified in {{binding}}
* Credential Hint (optional)

Returns:

* On success: wrapped (encrypted to CEKpub and, for secret retrieval, signed by the Secret Vault; {{container}}) credential of the requested type
* On failure: enumerated reason for failure, such as:
    * Invalid Target
    * Unsupported Target
    * Unsupported Credential Type
    * Rejected or unsupported Credential Hint
    * Server error: permission failure
    * Server error: Remote Attestation failure
    * Server error: server too busy; try again later
    * Server error: server unreachable

## CAAPI Invocation Sequence

The caller (normally the Credential Acquisition Interface) first decides which Target it wishes to authenticate to, using which Credential Type.
CAAPI offers no facilities for discovering these; they are decided out of band, for example from Attester runtime configuration.

The typical invocation flow is:

1. CAAPI: Initiate-Credential-Acquisition(Target, Credential Type, Credential Hint)
    * Returns Freshness kind, the Credential Acquisition Mode and the list of acceptable algorithms for this Target and Credential Type
2. Platform Plug-in: Generate keys and Evidence for the Credential Acquisition Mode and Freshness kind returned in step 1, with the binding of {{binding}}, whose freshness element is:
    * Freshness kind of `present-nonce` or `present-epoch`: the Freshness Handle
    * Freshness kind of `absent-timestamp`: a timestamp from a trusted clock ({{RFC9334}}, Section 10.1)
    * Freshness kind of `absent-epoch`: the locally held epoch marker
    * Freshness kind of `absent-none`: empty (no freshness claim)
    * In all cases, the keys correspond to the first algorithm of the list returned in step 1 that the Platform Plug-in supports, and the binding covers the CSR (enrollment) or CEKpub (retrieval) and that list
3. CAAPI: Depending on which Credential Acquisition Mode is returned, either
    * Enroll-Credential(Target, Credential Type, Credential Hint, freshness element, CSR, Evidence)
    * Retrieve-Credential(Target, Credential Type, Credential Hint, freshness element, CEKpub, Evidence)
4. CAI examining Enroll-Credential or Retrieve-Credential results:
    * If Enroll-Credential or Retrieve-Credential fails because a `present-epoch` marker has moved (or a `present-nonce` is no longer valid), it retries from Initiate-Credential-Acquisition.
    * These retries are not visible to the Attester.

# Credential Acquisition Interface (CAI)

The Credential Acquisition Interface can be implemented using any mechanism suitable for local communication, including but not limited to statically linked calls and Protobuf/gRPC.
Here only the high-level description is provided.
The CAI consists of a single Acquire-Credential API, outlined below.
The Acquire-Credential implementation follows the recommended CAAPI invocation sequence.

## Acquire-Credential

Orchestrates an opaque-to-Attester process by which the Attester acquires a credential that it would need to authenticate to a given Target utilizing the given Credential Type.

Parameters:

* Target name: the octet string of the Target definition, for example a profile-encoded URI of the RUP
* Credential Type the Attester plans to use with this Target
* Credential Hint (optional)

All of these parameters the Attester MAY learn from runtime configuration.

Returns:

* On success: newly acquired credential of the requested type
* On failure: enumerated reason for failure, such as:
    * Invalid Target
    * Unsupported Target
    * Unsupported Credential Type
    * Rejected or unsupported Credential Hint
    * Server error: Remote Attestation failure
    * Server error: permission failure
    * Server error: server too busy; try again later
    * Server error: server unreachable

# Security Considerations {#security}

## Undesirability and Inevitability of Bearer Tokens

This specification supports but discourages the use of bearer token credentials.
They are supported in the interest of maximizing compatibility.
While the specification takes care to deliver bearer token credentials to the Attester securely, subsequent usage, such as using them in authentication against the RUP, still risks leaking them.

## Trust Model: the Credential Acquisition System as an Untrusted Conduit {#untrusted-cas}

This section exists because in this architecture the Attester never communicates with the Verifier or the RATS Relying Party directly.
Instead, all messages between the Attester and these services flow through the Credential Acquisition System, and, aside from Secret Vault verification material held for authenticated Retrieval ({{container}}), the Attester need not know what those entities are.
Transport security is therefore not end to end.
There is a secure channel between the CAS Client and the CAS Server, and another between the CAS Server and the Verifier or the RATS Relying Party.
The CAAPI between the Attester and the CAS Client is local to the Attester's system.
This architecture seeks to protect credentials acquired by the Attester from disclosure to the Credential Acquisition System.
For that reason, the Attester does not treat the Credential Acquisition System as anything other than a conduit between itself and the services needed for Remote Attestation and credential issuance.
The CAS Client and the CAS Server hold no RATS role and no credential, and they are not assumed to be benevolent.
What a malicious CAS that delays, replays, rewrites or redirects messages can do is restricted as follows.

What each party holds, and what bounds it:

* The Attester, with its Credential Acquisition Interface, holds CSKpri or CEKpri inside the environment its Evidence attests, and, for authenticated Retrieval, holds attested Secret Vault verification keys or PKIX trust anchors and identity constraints ({{container}}).
  It can produce Evidence over any value it chooses as the user data, and ask for any Target.
  The Verifier appraises its platform and the software it runs, and the Credential Authority or Secret Vault decides by its policy, not by what the Attester asks.
* The CAS Client and the CAS Server see every message in transit: the Freshness Handle, the list of acceptable algorithms, the Evidence, the CSR or CEKpub, the Credential Type and the Credential Hint, and the credential or the sealed container.
  In the Passport model, the CAS Server also sees the Attestation Results.
  The CAS Client and CAS Server can delay, replay and reorder messages.
  They can obtain a Freshness Handle from any RATS Relying Party for any Target, carry a request to another RATS Relying Party, and change what the binding ({{binding}}) does not cover.
  In the Passport model, they can also choose the Verifier.
  What bounds them:
  * the binding, recomputed by the RATS Relying Party;
  * the freshness element;
  * the RATS Relying Party's policy;
  * the Verifier(s) the RATS Relying Party trusts;
  * the container sealed to CEKpub and signed by the Secret Vault ({{container}}).
* The Verifier holds Reference Values, the hardware vendors' roots and, when it originates them, Freshness Handles.
  It appraises Evidence and reports the user data it read. It decides nothing about credential issuance or retrieval.
* The Credential Authority and the Secret Vault hold the issuance policy, the signing key or the secrets, and the Verifiers they trust.
  Each recomputes the binding from the request and from what it holds ({{binding}}), and checks the freshness element under the Freshness Kind of its policy.
  The Secret Vault seals what it releases to CEKpub and signs the container with its container-signing key ({{container}}).

The various attacks the CAS is capable of and their mitigations are listed below:

* Substitution of a value.
  If the CAS changes a request by modifying its Target, CSR, CEKpub, or freshness element, that request would be refused by the RATS Relying Party: the digest the RATS Relying Party recomputes no longer equals the one the Verifier read from the Evidence ({{binding}}).
* Downgrade of an algorithm.
  The list of acceptable algorithms reaches the Attester through the CAS, which can remove the stronger algorithms from it, reorder it, or pass on a single algorithm of its own choice.
  The Attester binds the list as it received it and uses the first algorithm that it supports, and the RATS Relying Party recomputes the binding over the list as it returns it ({{binding}}).
  A request made under a changed list is therefore refused, as is a request with a substituted value.
  What an Attester supports is a property of the software its Evidence attests, or of its runtime configuration.
  That configuration comes from the control plane, which is not trusted.
  A control plane that removes the stronger algorithms from that configuration makes the Attester use a weaker algorithm that the RATS Relying Party still accepts.
  The Evidence therefore needs to attest that configuration as well.
  An Attester that does not support the first algorithm of the list uses a later one; the RATS Relying Party sees which from the CSR or CEKpub, and its policy decides whether to accept it.
* Substitution of the Attester.
  The CAS can replace the Evidence the Attester supplied with Evidence from a platform of its choosing.
  It obtains nothing for the Attester's keys:
  * a platform that is not genuine: its Evidence does not chain to the vendor's root;
  * a genuine platform running other software: it fails the Reference Values the policy sets for that Target;
  * a genuine platform running the same software: it is another instance of the attested workload, with its own keys, and what it obtains is a credential for those keys.
* Replay at the same RATS Relying Party.
  The RATS Relying Party keeps no record of a CSR or CEKpub it served. Only the freshness element can refuse a second offer of the same request:
  * `present-nonce`: one Evidence serves once, as the Handle is consumed on first use;
  * `present-epoch` and `absent-epoch`: the same request is served again until the epoch moves;
  * `absent-timestamp`: the same request is served again within the window the RATS Relying Party accepts;
  * `absent-none`: the same request is served again without limit.

  What the CAS obtains is a second credential, or a second release, for the Attester's key.
  A deployment that counts or audits credentials uses `present-nonce`.
* Redirection to another RATS Relying Party.
  The CAS can offer Evidence made for one Credential Authority or Secret Vault to another that trusts the same Verifier and serves a Target of the same name.
  Whatever that RATS Relying Party issues or releases is bound to the Attester's keys, so the CAS obtains nothing it can use.
  What is at stake is which RATS Relying Party serves the Attester, and who chooses it:
  * This document binds no Relying Party identifier ({{binding}}).
    Binding one would make the second RATS Relying Party refuse every Freshness Kind, including a Freshness Handle it originated itself.
  * As it is, the CAS Server chooses among the RATS Relying Parties that trust the same Verifier and serve that Target name.
    `present-nonce` keeps one Evidence from serving a second RATS Relying Party, but not the one the CAS Server started the exchange at.
  * The binding does not bind the channel.
    A channel binding, such as a TLS exporter ({{RFC9266}}), would have to reach the Attesting Environment from the CAS Client, which this architecture does not assume (Design Goal 8).
    The binding names the Target, not the RATS Relying Party, and Evidence can reach any RATS Relying Party.
  * The CAS Server picks which Credential Authority or Secret Vault to use as the RATS Relying Party.
    A Credential Acquisition Mechanism MAY name that choice, the optional path segment of EST for instance (Section 3.2.2 of {{RFC7030}}), and such a name is not the Target.
    For authenticated Retrieval, the CAS Server's choice of Secret Vault is bounded by the Secret Vault verification keys or PKIX trust anchors and identity constraints the Attester holds ({{container}}).
* Substitution of the response.
  In Retrieval, the CAS can try to return a container of its own making, sealed to CEKpub (which it saw in the request), or a Secret Vault's container from another request.
  A container from another request fails step 1 when its `aad` differs; when its `aad` matches, it fails signature verification before decryption where verification material is configured (because `cek_pub` does not match), and fails to unseal under CEKpri in any case.
  A container forged by the CAS, or returned by a Secret Vault the Attester does not trust, fails `signature` verification against the Attester's attested Secret Vault verification keys or PKIX trust anchors and identity constraints before CEKpri is used ({{container}}).
  Where a deployment lets an input that the Evidence does not cover supply or modify that verification material, the party that controls that input can substitute a key and sign a container of its own.
  Only if a deployment omits Secret Vault verification material (unauthenticated Retrieval) can the CAS substitute a container of its choosing, which is why {{container}} prohibits unauthenticated Retrieval for bearer tokens, private keys, pre-shared keys, and any other secret whose substitution would compromise the Attester (and requires the Attester to refuse secret items after unsealing when no verification material is configured).
* The choice of Verifier in the Passport model.
  The CAS Server chooses the Verifier it sends Evidence to, and relays the Attestation Results.
  A RATS Relying Party MUST accept Attestation Results only from a Verifier it trusts, and MUST check that the user data they report equals its own recomputation of the binding ({{binding}}).
  Any other Verifier chosen by the CAS is therefore of no use to it.
* What the binding does not cover.
  The Credential Type and the Credential Hint travel unbound, and a CAS can change them.
  Two things limit the impact of such substitution:
    1. The RATS Relying Party's policy issues or releases nothing beyond what it allows for the attested context, whatever the request says.
    2. The Attester sees whether the credential it receives is the one it asked for ({{binding}}, {{credential-hint}}, {{credential-scope}}).

  The Freshness Kind is set by the RATS Relying Party's policy for the Target, not by the request ({{binding}}).
  The Freshness Handle, for the `present-*` kinds, is originated by the Verifier or by the RATS Relying Party ({{binding}}).
* Denial of service.
The CAS can delay or drop any message, and obtain Freshness Handles it never uses.
This is mitigated by the CAS Client authenticating to the CAS Server, and the CAS Server authenticating to the Verifier and to the RATS Relying Party.
Whichever of them originates Freshness Handles can then bound what it originates per client ({{cas-client-auth}}).

What the CAS reads.
In the baseline conveyance mode ({{conveyance}}), Evidence inside a {{RFC9999}} CMW is signed rather than encrypted, so the CAS Client and the CAS Server can read it in transit.
In the Passport model, the CAS Server can also inspect the Attestation Results it relays to the RATS Relying Party; in the Background Check model, Attestation Results travel directly between the Verifier and the RATS Relying Party and are not exposed to the CAS.
Evidence identifies the platform, its firmware level and the launched software, and may identify the device (Section 7.2 and Section 11 of {{RFC9334}}).
As {{conveyance}} explains, this is a deliberate augmentation of Section 12.2 of {{RFC9334}} driven by Design Goals 7 and 8; deployments that cannot allow the CAS to read Evidence can use a profile that wraps Verifier-encrypted Evidence inside CMW, at the cost of provisioning and rotating an attested Verifier public encryption key or trust anchor at the Attester.
Because an Attester can use multiple Credential Acquisition Mechanisms in parallel for different Targets (Goal 5) and produces essentially the same platform Evidence in each exchange, encrypting Evidence on only one mechanism (for example, Enrollment) while another mechanism on the same Attester (for example, Retrieval) sends plaintext Evidence still exposes that Evidence to the CAS Client (and to any shared CAS Server).
Deployments relying on end-to-end Evidence encryption to keep Evidence from the CAS therefore need to enforce it consistently across all Credential Acquisition Mechanisms used by that Attester.
What the CAS cannot read in any logical Conveyance Relay deployment is CSKpri, CEKpri, and the secret the Secret Vault seals to CEKpub.
See {{privacy}} for the privacy analysis of this exposure and the corresponding mitigations.

The CAS Client SHOULD be outside the Attester's trust boundary.
Outside it, the CAS Client is not attested as part of the Attester, and this architecture relies on it for nothing beyond carrying messages.
Inside it, as when the CAS Client runs in the same Confidential VM, it shares the Attester's environment and can inspect the secrets the Attester generates and the secrets the CAS Server returns.
Design Goal 10 recommends keeping secret sealing inside the Secret Vault's security boundary (Option 2 of {{conveyance}}) so the CAS Server never sees plaintext secrets; deployments that co-locate a sealing front-end with the CAS Server to front an unmodified Secret Vault backend (Option 1 of {{conveyance}}) expand the trusted boundary to include that combined entity, which is no longer an untrusted conduit.

A compromised platform attestation key breaks every guarantee above.
The Verifier's defences are the vendor's root, which the platform attestation key must chain to, and the TCB level the Evidence reports, which the Verifier's policy can require to be current.
Under `absent-timestamp`, Evidence carries the current value of the Attester's clock, and its freshness is only as good as that clock ({{freshness-kind}}).
Where a credential is honoured once issued or released is set by the Credential Authority's or Secret Vault's policy, as for any credential, and not by the binding, which only keeps Evidence for one Target from obtaining a credential for another ({{credential-scope}}).

## Credential Hint

The Credential Hint is a request, not an authorization.
A Credential Authority or Secret Vault MAY use it when selecting issued credential properties, or locating a stored credential, and MAY ignore or reject it.
The hint MUST NOT cause issuance or release of a credential that Appraisal Policy for Attestation Results or local issuance policy would otherwise deny.

## Credential Scope {#credential-scope}

The binding ({{binding}}) ensures that Evidence produced for one Target does not obtain a credential for another.
It does not limit where the credential is honored once issued or released: that is the credential's scope, set, as for any credential, by the policy of the Credential Authority or Secret Vault and by the RATS-unaware Relying Parties that accept the credential.
A certificate, for example, is bound to the identities in its subject alternative names (Section 4.2.1.6 of {{RFC5280}}), and a JSON Web Token can name its intended recipients in its audience claim, which a recipient not named there rejects (Section 4.1.3 of {{RFC7519}}).
The scope comes from that policy and not from the request: the Credential Type and the Credential Hint, which the binding does not cover, cannot widen it ({{binding}}, {{credential-hint}}).
A deployment that needs a credential usable only at the requested Target issues or releases it with that scope.

## CAS Client Authentication to CAS Server {#cas-client-auth}

In this architecture, Remote Attestation is used to authenticate the Attester to the services (Secret Vault or Credential Authority) involved in Credential Issuance.
In any given implementation, the CAS Client MAY still authenticate to the CAS Server.

Whether CAS Client authentication must be bound to Attester authentication is left to protocol profiles.

## Credential and Key Lifetime {#key-lifetime}

A credential remains usable after the Evidence it was issued on has aged:

* A certificate remains valid until expired or revoked (Section 6.1.3 of {{RFC5280}}).
* A JSON Web Token that carries an "exp" claim, remains valid until that time (Section 4.1.4 of {{RFC7519}}).

Short-lived certificates are an alternative to revocation ({{?RFC8739}}), and the CA can reissue them automatically from the same CSR.
A credential re-acquired through Acquire-Credential is instead re-attested each time, limited only by the time at which the Attester's Evidence is no longer accepted.
Issuance conditioned on Remote Attestation adds a trigger for revocation: when a platform vulnerability leads the Verifier to reject Evidence it used to accept, for example Evidence from affected firmware versions.
As noted above, credentials already issued based on such Evidence stay valid until they expire or are revoked (Section 3.3 of {{RFC5280}}).
Revoking credentials requires the Credential Authority to know which Attestation Results each credential was issued on, from its own records or from the credential itself.
Once retrieved, a credential cannot be recalled from an Attester that has received it: when the Evidence it was released on is later found untrustworthy, the credential has to be revoked or replaced, in the Secret Vault and at the RATS-unaware Relying Parties that accept it, which affects every Attester that shares it.
Deleting CSKpri and CEKpri happens inside the Attesting Environment and is outside the scope of this document.

# Privacy Considerations {#privacy}

Remote attestation inherently trades some privacy for trustworthiness assurance (Section 11 of {{RFC9334}}).
TACRA introduces additional privacy surfaces beyond baseline RATS because the Credential Acquisition System (CAS Client and CAS Server) relays RATS Conceptual Messages ({{conveyance}}) alongside credential-acquisition metadata (Target, Credential Type, Credential Hint, CSRs, CEKpub, and Retrieval container metadata).
Following {{RFC6973}} (Section 5 and Section 6), this section summarizes what each role observes and pairs each privacy consideration (surveillance, stored data compromise, correlation, identification, secondary use, and disclosure) with its available mitigations.

## Data Visibility by Role

{{tab-privacy-visibility}} summarizes the plaintext visibility of each role in a separated Conveyance Relay deployment (Option 2 of {{conveyance}}) using baseline conveyance.

| Role | Plaintext Data Observed | Not Observed |
| :--- | :--- | :--- |
| CAS Client and CAS Server | Evidence (in baseline conveyance), Passport-model Attestation Results (CAS Server only), freshness element (including Freshness Handle), Target, Credential Type, Credential Hint, request timing, CSR and issued credential (Enrollment), CEKpub, acceptable algorithm lists, Retrieval `aad` (including `group_id`), and Secret Vault `kid` / `x5c` | CSKpri, CEKpri, sealed secret bundle, Background Check Attestation Results, Evidence payload (when Verifier-encrypted CMW is used) |
| Verifier | Evidence (including platform, firmware, software claims, and any device identifier), bound digest, Freshness Handle (when Verifier-originated); also Target, CSR or CEKpub, and acceptable algorithm list when recomputing a Verifier-originated Handle in the Passport model ({{binding}}) | CSKpri, CEKpri, issued or retrieved credentials; Target, CSR or CEKpub, and algorithm list except when recomputing a Verifier-originated Handle in the Passport model |
| Credential Authority or Secret Vault (RATS Relying Party) | Attestation Results, freshness element, Target, Credential Type, Credential Hint, CSR (Enrollment) or CEKpub (Retrieval), issued or released credentials; also Evidence in the Background Check model (when unencrypted) | CSKpri, CEKpri, Evidence (in the Passport model or when Verifier-encrypted) |
| RATS-Unaware Relying Party (RUP) | Presented credential (X.509 certificate, WIMSE WIC/WIT, JWT, or other token), including any Attestation Result claims embedded by the Credential Authority ({{design-goals-mapping}}) | Raw Evidence, Freshness Handles, CEKpub, internal CAS exchanges |
| Public / External Observers | Any X.509 certificate logged to public Certificate Transparency logs ({{RFC9162}}) when a publicly trusted Credential Authority is used, including Subject Alternative Names and embedded extensions | Private credentials, Retrieval bundles, internal enterprise certificates not submitted to public logs |
{: #tab-privacy-visibility title="Plaintext data visibility by role in separated baseline TACRA"}

When a deployment aggregates the CAS Server with one or more back-end Trusted Services (Option 1 of {{conveyance}}, such as a CAS Server co-located with a Credential Authority or a Secret Vault Head), that combined entity inherits the union of plaintext visibility from every role it hosts.
In particular, a CAS Server co-located with a Credential Authority or Secret Vault receives Attestation Results under both the Passport and Background Check models, and a CAS Server co-located with a Secret Vault Head also sees plaintext retrieved secrets before sealing.
Similarly, if the CAS Client runs inside the Attester's trust boundary rather than outside it ({{untrusted-cas}}), it shares the Attester's environment and can also observe CSKpri, CEKpri, and unsealed credentials.

## Exposure to the Conveyance Relay {#privacy-cas}

In baseline TACRA conveyance ({{conveyance}}), the CAS Client and CAS Server can inspect Evidence in transit, and in the Passport model the CAS Server can also inspect relayed Attestation Results ({{untrusted-cas}}).
Evidence can reveal hardware vendor and model, firmware and TCB versions, launched software measurements, and device-identifying keys or certificates (Section 11 of {{RFC9334}}).
Even when Evidence is encrypted end to end to the Verifier, the CAS still observes operational metadata: which Attester requests credentials for which Target, the Credential Type and Credential Hint, request timing and renewal cadence, the CSR and issued certificate in Enrollment, the acceptable algorithm lists, and the unencrypted Retrieval container metadata (`aad`, including `group_id`, and the Secret Vault's `kid` and `x5c` signing-key metadata in {{container}}).
While `kid` and `x5c` identify Secret Vault signing infrastructure rather than the Attester, `aad` carries Attester-facing routing and grouping metadata.

In the terminology of Section 5 of {{RFC6973}}, this visibility raises the following privacy considerations and mitigations:

* Surveillance and secondary use: the CAS (or a party that compromises it) can construct a service-dependency graph (which Attesters obtain credentials for which Targets and when), infer fleet size and renewal schedules, or observe firmware and software levels (in baseline conveyance) to identify hosts running older versions.
  Where withholding Attestation Results from the CAS Server is a priority and the CAS Server is separated from the RATS Relying Party (Option 2 of {{conveyance}}), deployments SHOULD prefer the Background Check model so Attestation Results remain on the direct Verifier-to-RATS-Relying-Party path ({{untrusted-cas}}); this does not hide Attestation Results when the CAS Server is co-located with a Credential Authority or Secret Vault (Option 1 of {{conveyance}}).
  Where CAS inspection of Evidence is unacceptable, profiles MAY wrap Verifier-encrypted Evidence inside a {{RFC9999}} CMW ({{conveyance}}), trading reduced Verifier transparency (Design Goal 7) and attested Verifier key provisioning for Evidence confidentiality; deployments relying on this mitigation SHOULD enforce it consistently across all Credential Acquisition Mechanisms used by the Attester ({{untrusted-cas}}).
  Because routing and container metadata remains visible to the CAS even with encrypted Evidence, deployments SHOULD keep sensitive tenant, user, or internal topology information out of Target names, Credential Hint values, and `aad.group_id`.
* Stored data compromise: if a CAS Client or CAS Server logs raw Evidence, Attestation Results, CSRs, or Credential Hints for diagnostics or auditing, a later compromise of those logs exposes historical platform inventories and workload communication patterns.
  CAS Client and CAS Server implementations SHOULD NOT log raw Evidence, Attestation Results, CSRs, or Credential Hints in normal operation.
* Role co-location amplification: deployments that aggregate the CAS Server with a Credential Authority, Secret Vault Head, or Verifier (Option 1 of {{conveyance}}) concentrate routing metadata, attestation claims, and credential records inside a single security boundary, increasing the blast radius of stored data compromise.
  Deployments that want to limit data aggregation SHOULD prefer separate security boundaries (Option 2 of {{conveyance}}), particularly for Secret Vaults (Design Goal 10), when operational constraints permit.

## Cross-Exchange Correlation and Identification

Multiple fields can allow the CAS, Verifier, or colluding RATS Relying Parties to correlate an Attester across Targets, credentials, and time (Section 5.2.1 of {{RFC6973}} and Section 11 of {{RFC9334}}):

* Persistent attestation identities: hardware-backed attestation keys or endorsement certificates unique to a chip or host allow any party that observes plaintext Evidence (the Verifier, the CAS in baseline conveyance, or a RATS Relying Party in the Background Check model) to link separate credential acquisitions to the same physical device.
  Where supported by the Attesting Environment, deployments SHOULD use privacy-preserving attestation schemes (such as group signatures, Direct Anonymous Attestation, or short-lived, pseudonymous attestation keys per Section 11 of {{RFC9334}}) rather than exposing persistent device-unique identifiers across unrelated Targets.
  Deployments can combine these schemes with end-to-end Evidence encryption ({{privacy-cas}}) to withhold Evidence identifiers from the CAS.
* Cross-mechanism correlation: when an Attester uses multiple Credential Acquisition Mechanisms in parallel for different Targets (Design Goal 5, for example one mechanism for Enrollment and another for Retrieval), persistent hardware identifiers in Evidence let a shared CAS Server, shared Verifier, or colluding RATS Relying Parties correlate identities and Targets across mechanisms (a host operator running multiple CAS Clients can already correlate local CAAPI callers directly).
  Mitigating remote correlation across mechanisms requires applying privacy-preserving attestation schemes and, where CAS-side correlation is a concern, consistent end-to-end Evidence encryption across all mechanisms used by the Attester ({{privacy-cas}}, {{untrusted-cas}}).
* Stable `group_id` values: in Retrieval ({{container}}), `aad.group_id` is intentionally stable across replica workloads and renewals so replicas map to the same credential group, which lets the CAS link all Attesters that share a group even though the secret remains sealed.
  Secret Vaults SHOULD derive `aad.group_id` as an opaque or hashed identifier (for example, as illustrated in {{design-goals-mapping}}) rather than embedding readable tenant, workload, or policy names.
* Freshness and algorithm metadata: `absent-timestamp` ({{freshness-kind}}) exposes the Attester's clock and clock skew across exchanges, while distinctive acceptable algorithm lists or fallback selections ({{binding}}) can fingerprint Attester software or platform capabilities.
  Deployments concerned about this correlation SHOULD prefer nonce- or epoch-based Freshness Kinds (`present-nonce`, `present-epoch`, or `absent-epoch`) over `absent-timestamp` where available and configure consistent acceptable algorithm lists across comparable Targets.

## Downstream Exposure in Issued Credentials and Logs

Privacy exposure can persist after credential acquisition completes:

* Embedded Attestation Results: a Credential Authority MAY include information derived from Attestation Results in an issued certificate or token ({{design-goals-mapping}}).
  Every RATS-unaware Relying Party that receives that credential (and any passive observer if the credential is presented without confidentiality protection) can read those fields, propagating platform or software details beyond the Verifier and RATS Relying Party.
  Verifiers SHOULD emit only the Attestation Result claims required by the RATS Relying Party's appraisal policy, and Credential Authorities SHOULD omit attestation details from issued credentials unless required by RUP policy.
* Public Certificate Transparency logs: when a publicly trusted Credential Authority issues X.509 certificates logged to Certificate Transparency ({{RFC9162}}), such as in public ACMEv2 deployments, any attestation claims, workload identifiers, or Subject Alternative Names derived from a Credential Hint embedded in the certificate become permanently public and globally searchable.
  Internal enterprise Credential Authorities (such as internal EST or SPIFFE/SPIRE deployments) typically do not submit certificates to public logs, avoiding public exposure though not RUP visibility.
  Credential Authorities SHOULD NOT embed raw Evidence, device-unique hardware identifiers, or sensitive platform measurements in certificates submitted to public Certificate Transparency logs.
* Revocation correlation records and credential lifetime: supporting attestation-triggered revocation ({{key-lifetime}}) requires the Credential Authority to correlate issued credentials with the Attestation Results used to authorize them.
  Retaining that mapping creates a stored-data privacy risk (Section 5.1.2 of {{RFC6973}}) if kept indefinitely or without strict access controls.
  Credential Authorities SHOULD restrict access to revocation correlation records and retain them no longer than the corresponding credential lifetimes and applicable audit requirements.
  Short-lived credentials ({{RFC8739}}) shrink or eliminate long-lived revocation databases, trading reduced stored-data retention against more frequent re-attestation exchanges visible to the CAS.

# IANA Considerations {#iana}

This document has no IANA actions.

--- back

# Acknowledgments
{:numbered="false"}

The authors thank the Confidential Computing Consortium's Trustworthy Workload Identity (TWI) Special Interest Group {{TWISIGCharter}} for the definitions {{TWISIGDef}} and requirements {{TWISIGReq}} that motivated this work.
