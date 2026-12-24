# Verifiable Trust DIDComm v2 Binding (vt-flow 2.0)

**Status:** DRAFT

**Binds:** [Verifiable Trust v5 Specification](https://verana-labs.github.io/verifiable-trust-spec/), section [VT-PROTO](https://verana-labs.github.io/verifiable-trust-spec/#vt-proto-verifiable-trust-protocol), as [VT-BIND](https://verana-labs.github.io/verifiable-trust-spec/#vt-bind-bindings) requires.

**Protocol URI:** `https://didcomm.org/vt-flow/2.0`

**Replaces:** [Verifiable Trust Flow Protocol 1.0](https://github.com/verana-labs/verana-spec/blob/main/v4/vt-flow-protocol/spec.md) (verana-spec v4). Version 2.0 is not compatible with version 1.0.

**Editors:**

~ [Ariel Gentile](https://www.linkedin.com/in/aogentile/), ([The Verana Foundation](https://veranafoundation.org))

**Contributors:**

~ [Fabrice Rochette](https://www.linkedin.com/in/fabricerochette), ([The Verana Foundation](https://veranafoundation.org))

**Participate:**

~ [GitHub repo](https://github.com/verana-labs/verifiable-trust-spec)

~ [File a bug](https://github.com/verana-labs/verifiable-trust-spec/issues)

~ [Commit history](https://github.com/verana-labs/verifiable-trust-spec/commits/main)

---

## Summary

This document is the binding of the Verifiable Trust Protocol ([VT-PROTO]) to [DIDComm Messaging v2](https://identity.foundation/didcomm-messaging/spec/v2.1/). It gives the DIDComm message that carries each abstract message of [VT-PROTO], the attachment formats of each credential container, the threads that correlate the messages of one exchange, and the problem report that carries an `error`.

The protocol is named `vt-flow`. Version 2.0 carries the exchanges of Verifiable Trust v5. It uses [Issue Credential 2.0](https://github.com/hyperledger/aries-rfcs/blob/main/features/0453-issue-credential-v2/README.md) to deliver a credential and [Present Proof 2.0](https://github.com/hyperledger/aries-rfcs/blob/main/features/0454-present-proof-v2/README.md) to deliver a presentation. All other messages are messages of `vt-flow`.

The rules of the exchanges (who sends what, in which order, with which checks) are in [VT-PROTO]. This document does not repeat them. It specifies only what [VT-BIND-1] gives to a binding:

1. the DID Document service type, and how a channel is opened from a DID ([VTB-DC-CHAN]);
2. how DIDComm v2 provides the properties of [VT-CHAN-1] and [VT-CHAN-3] ([VTB-DC-CHAN]);
3. the type identifier, the encoding and the correlation of every message of [VT-PROTO] ([VTB-DC-MSG], [VTB-DC-THREAD]);
4. the protocols and attachment formats that carry offers, credential requests, credentials, presentation requests and presentations, per container ([VTB-DC-ISS], [VTB-DC-PRES]);
5. how `error` is carried ([VTB-DC-ERR]);
6. the closed list of the algorithms of the signatures that it defines ([VTB-DC-MSG-5]).

## Conformance

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY in this document are to be interpreted as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) and [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) when, and only when, they appear in all capitals.

A party conforms to this binding when it sends and processes the messages of this document as specified, and when it applies the rules of [VT-PROTO] to their content. The JSON examples of this document are not normative. The sequence diagrams of this document are not normative.

## Motivation

Verifiable Trust v5 defines its exchanges as abstract messages, so that more than one trusted channel protocol can carry them. DIDComm Messaging v2 is the only trusted channel protocol of Verifiable Trust v5 ([VT-CHAN-2]). This binding is the first one, and every Verifiable Service and every Verifiable User Agent implements it ([VS-SVC-2], [VUA-REQ-4]).

Version 1.0 of `vt-flow` was one DIDComm protocol that carried the onboarding and the issuance of a credential for the VS Agent of Verana v4. Its states and its messages mixed the rules of the exchange with the rules of the wire. Verifiable Trust v5 moved the rules of the exchange into [VT-PROTO]. Version 2.0 keeps only the wire.

## Roles

The roles of this protocol are the roles of [VT-PROTO]. Each exchange has two parties:

- **applicant** and **validator**, in an onboarding process ([VT-PROTO-OP]);
- **holder** and **issuer**, in a credential issuance ([VT-PROTO-ISS]);
- **holder** and **verifier**, in a credential presentation ([VT-PRES-VS]);
- **sender** and **receiver**, for a notification ([VT-PROTO-NOTIF]).

A party is a Verifiable Service (VS) or a Verifiable User Agent (VUA). A VS can take every role. A VUA can be a holder, a verifier within [PRB-1], and the receiver of a notification. In the peer verification of a User Agent ([VT-PROTO-VERIF-2]), the VUA is the holder of its User Agent credential, and its peer is the verifier.

## Basic Walkthrough

A party opens a DIDComm v2 channel to its peer from the DID of the peer, or receives one. The channel authenticates the DID of each party ([VTB-DC-CHAN]). The parties verify each other as [VT-PROTO-VERIF] requires. Then each exchange runs in one DIDComm thread ([VTB-DC-THREAD]).

An onboarding process of a `HOLDER` entry, followed by the issuance of the credential:

```mermaid
sequenceDiagram
    participant A as Applicant VS
    participant V as Validator VS
    A->>V: vt-flow/2.0/onboarding-request (thid T)
    V->>A: vt-flow/2.0/validating (thid T)
    V->>A: vt-flow/2.0/information-request (thid T)
    A->>V: vt-flow/2.0/information (thid T)
    V->>A: vt-flow/2.0/validating (thid T)
    Note over V: Validate Onboarding on the VPR
    V->>A: vt-flow/2.0/onboarding-result (thid T, validated, tx_hash)
    V->>A: issue-credential/2.0/offer-credential (thid I, pthid T)
    A->>V: issue-credential/2.0/request-credential (thid I, exchange_id E)
    Note over V: Record Credential Issuance on the VPR
    V->>A: vt-flow/2.0/exchange-recorded (thid T, E, tx_hash)
    V->>A: issue-credential/2.0/issue-credential (thid I)
    A->>V: issue-credential/2.0/ack (thid I)
```

A presentation under `ON_REQUEST`, one credential, with an exchange:

```mermaid
sequenceDiagram
    participant R as Verifier VS
    participant H as Holder VS
    R->>H: vt-flow/2.0/request (thid T)
    H->>R: vt-flow/2.0/answer (thid T, exchange_id E)
    Note over R: Record Credential Presentation on the VPR
    R->>H: vt-flow/2.0/exchange-recorded (thid T, E, tx_hash)
    R->>H: present-proof/2.0/request-presentation (thid P, pthid T, E, nonce)
    H->>R: present-proof/2.0/presentation (thid P)
    R->>H: present-proof/2.0/ack (thid P)
```

A VUA opens a channel to a VS, and the VS verifies it ([VT-PROTO-VERIF-2]):

```mermaid
sequenceDiagram
    participant U as VUA
    participant S as VS
    U->>S: trust-ping/2.0/ping (response_requested true, from its did:peer)
    S->>U: trust-ping/2.0/ping-response
    S->>U: vt-flow/2.0/request (thid T, User Agent schemas)
    U->>S: vt-flow/2.0/answer (thid T, exchange_id E, exchange_required false)
    S->>U: present-proof/2.0/request-presentation (thid P, pthid T, E, anoncreds/proof-request)
    U->>S: present-proof/2.0/presentation (thid P, anoncreds/proof)
    Note over U,S: both verified
```

## States

The states of an exchange are given by the rules of [VT-PROTO]: the last message sent or received, and the state of the VPR. This binding adds no state of its own. The states of the Issue Credential 2.0 and Present Proof 2.0 threads are those of the two protocols.

For an onboarding process, each party is in one of these states:

- **requested**: the `onboarding-request` is sent, or received and checked;
- **validating**: the validator sent `validating` after the request, after an `information`, or after an out-of-band step;
- **information-requested**: an `information-request` is outstanding;
- **done**: `onboarding-result` or `withdraw` is sent or received, or the VPR validated the entry ([VT-PROTO-OP-3]).

For an issuance:

- **requested**: the `issuance-request` is sent or received;
- **information-requested**: an `information-request` of the issuer is outstanding ([VT-PROTO-ISS-1]);
- **offered**: the Issue Credential 2.0 thread is open, until `request-credential`;
- **recording**: `request-credential` is sent or received and `exchange_required` is true, until `exchange-recorded`;
- **done**: `issue-credential` is received and checked ([VT-PROTO-ISS-4]), or the exchange is refused.

For a presentation request:

- **requested**: the `request` is sent or received;
- **answered**: an `answer` is sent or received, and credentials are outstanding;
- **done**: every credential answered is presented, refused or declined, and no `more` is true.

## [VTB-DC-CHAN] Channel

- [VTB-DC-CHAN-1] **Service type.** A party that declares a trusted channel endpoint in its DID Document MUST declare a `service` of type `DIDCommMessaging`, as [VT-CHAN-2] gives it. Its `serviceEndpoint` is an object with `uri` and `accept`, and `accept` MUST contain `didcomm/v2`. The object MAY contain `routingKeys`, as DIDComm Messaging defines them.

```json
{
  "id": "did:webvh:QmS3...:example.com#didcomm",
  "type": "DIDCommMessaging",
  "serviceEndpoint": {
    "uri": "https://vs.example.com/didcomm",
    "accept": ["didcomm/v2"],
    "routingKeys": []
  }
}
```

- [VTB-DC-CHAN-2] **Opening a channel.** A party opens a channel to a DID without an invitation: it resolves the DID Document, selects a `DIDCommMessaging` service, and sends its first message to the `uri` of that service, encrypted to the key agreement keys of the DID. The first message is the first message of an exchange or, when the party has no exchange to begin, a [Trust Ping 2.0](https://identity.foundation/didcomm-messaging/spec/v2.1/#trust-ping-protocol-20) `ping` with `response_requested` true. A party MAY also open the channel from an [Out-of-Band 2.0](https://identity.foundation/didcomm-messaging/spec/v2.1/#out-of-band-messages) invitation whose `from` is the DID of its peer; its first message then carries the `id` of the invitation as `pthid`. In both cases the channel is bound to that DID ([VT-CHAN-3]).
- [VTB-DC-CHAN-3] **Authentication.** Every message of this binding MUST be sent with authenticated encryption (`authcrypt`), from a key of the `from` DID of the message. A party MUST NOT act on a message of this binding that is not authenticated. The `from` DID of the messages of a party is the DID of that party ([VTB-DC-CHAN-7]) or, for a VS, a `did:peer` asserted under it ([VTB-DC-CHAN-8]).
- [VTB-DC-CHAN-4] **A party without a resolvable DID.** A VUA MUST use a `did:peer` DID (numalgo 2 or 4) as its `from`. The DID carries its own DID Document, so the peer authenticates the keys of the channel from the DID alone. A VUA SHOULD use a different `did:peer` with each peer. A VUA keeps the same `did:peer` with a given peer for as long as it stays on the same channel with it: a message from another `did:peer` is on a new channel ([VTB-DC-CHAN-7]), whose VUA is verified again ([VS-CONN-VUA]) and which resumes no exchange of the former one ([VTB-DC-RES-2]).
- [VTB-DC-CHAN-5] **Rotation.** When the identifier of a VS is rotated ([VT-CHAN-5]), the VS opens new channels from its current identifier for every new exchange. It MAY carry the `from_prior` header of DIDComm Messaging in the first message that it sends from the new DID to a peer; the peer reads the rotation on the VPR whatever the header says ([VT-PROTO-NOTIF-4], [VT-PROTO-8]). The VS SHOULD send `service-state` over the channels established under the former identifier ([VT-PROTO-NOTIF-4]).
- [VTB-DC-CHAN-6] **Before verification.** Until both parties are verified ([VT-PROTO-VERIF-3]), a party MUST NOT send a message of this binding other than the messages of the presentation exchange of [VT-PROTO-VERIF-2], the messages that [VT-PROTO-VERIF-3] exempts, and the DIDComm core messages (Trust Ping, Report Problem, Discover Features, Out-of-Band, Routing).
- [VTB-DC-CHAN-7] **Channel.** A channel is a pair of parties, each a DID. The party of a VS is the DID of its verifiable service entry, whatever DID its messages are sent from ([VTB-DC-CHAN-8]); the party of a VUA is its `did:peer` ([VTB-DC-CHAN-4]). A channel is established when each party has received an authenticated message from the other. Two channels are the same channel when both parties are the same, and a channel is new when either party differs ([VTB-DC-RES-1]).
- [VTB-DC-CHAN-8] **Peer DID of a VS.** The first message that a VS sends on a channel is sent from the DID of its verifiable service entry. On a channel, a VS MAY then send its messages from a `did:peer` DID (numalgo 4) asserted under that DID: the first message from the `did:peer` carries the `from_prior` header of DIDComm Messaging, a JWT with `iss` the DID of the entry and `sub` the `did:peer`, signed by an authentication key of the DID of the entry ([VTB-DC-MSG-5]). The receiver MUST verify the JWT against the DID Document of its `iss`, and MUST accept the assertion only when `iss` is the party of the channel. It then addresses the VS at the `did:peer` and attributes its messages to the DID of the entry: the party of the channel does not change ([VTB-DC-CHAN-7], [VT-CHAN-3]), and [VT-CHAN-5], [VT-PROTO-8] and [VTB-DC-RES-2] apply to it. A VS MAY use a different `did:peer` on each channel. A receiver tells an assertion from a rotation ([VTB-DC-CHAN-5]) by the `sub` of the `from_prior` JWT: a `did:peer` is an assertion, verified as this rule gives it; any other DID is a rotation, and the receiver reads it on the VPR.
- [VTB-DC-CHAN-9] **Closing a channel.** A party closes a channel by rejecting every further message of its peer on the channel, whichever DID they are sent from. It MAY send a `problem-report` with code `e.p.trust` before it does. A party closes the channel when the verification of its peer fails ([VT-PROTO-VERIF-3], [VUA-CONN-VUA]).

## [VTB-DC-THREAD] Threads

- [VTB-DC-THREAD-1] **Exchange thread.** Each exchange of [VT-PROTO-2] runs in one DIDComm thread, the exchange thread. Its identifier is the `id` of the first message of the exchange:
  - for an onboarding process, the `onboarding-request`;
  - for an issuance that the holder asks, the `issuance-request`; for an issuance that the issuer begins ([VT-PROTO-ISS-1], [VT-PROTO-NOTIF-3]), the `offer-credential`;
  - for a presentation request, the `request`;
  - for a notification, the notification message itself.
- [VTB-DC-THREAD-2] **vt-flow messages.** Every `vt-flow` message of an exchange after the first one MUST carry the exchange thread identifier as `thid`. The first message MAY carry its own `id` as `thid`.
- [VTB-DC-THREAD-3] **Subthreads.** An Issue Credential 2.0 thread or a Present Proof 2.0 thread opened inside an exchange MUST carry the exchange thread identifier as `pthid`, in each of its messages. When the `offer-credential` is the first message of the exchange, the Issue Credential 2.0 thread is the exchange thread, and it carries no `pthid`.
- [VTB-DC-THREAD-4] **Nested exchanges.** A presentation exchange that a validator asks inside an onboarding process ([VT-PROTO-OP-2]) is an exchange of its own. Its `request` MUST carry the identifier of the onboarding process thread as `pthid`. The issuance that follows an onboarding process of a `HOLDER` entry ([VT-PROTO-OP-5]) runs in an Issue Credential 2.0 thread whose `pthid` is the identifier of the onboarding process thread.
- [VTB-DC-THREAD-5] **Identifiers of the exchange.** The `exchange_id` of an issuance or of a presentation, and the `accreditation_id` of an onboarding process, are fields of the messages, as [VT-PROTO] gives them. A party finds an exchange by these identifiers, and by the `thid`.
- [VTB-DC-THREAD-6] **One credential, several threads.** One `exchange_id` MAY be served by more than one Issue Credential 2.0 thread or Present Proof 2.0 thread over time: when an `offer` is voided ([VT-PROTO-ISS-5]), when a thread is abandoned, or when the exchange resumes over a new channel ([VTB-DC-RES]). Each new thread carries the same `pthid` and names the same `exchange_id`.

## [VTB-DC-MSG] Message Reference

- [VTB-DC-MSG-1] **Type identifiers.** The type of a `vt-flow` message is `https://didcomm.org/vt-flow/2.0/<name>`, where `<name>` is the name that [VT-PROTO] gives to the message.
- [VTB-DC-MSG-2] **Encoding.** The fields of a `vt-flow` message are the members of its `body`, with the names and the JSON types that this section gives. A boolean is a JSON boolean. A UUID, a DID, a text, a digest, a transaction hash, a VTJSC identifier (the `id` of the VTJSC, a URL, [VT-JSON-SCHEMA-CRED-W3C]) and an accreditation identifier are JSON strings. A date is a JSON string in the `date-time` format of [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339). A party MUST ignore a member of `body` that it does not know ([VT-PROTO-1]).
- [VTB-DC-MSG-3] **Headers.** Every message carries `id`, `type`, `from`, `to` and `created_time`. A message MAY carry `expires_time`. The thread headers follow [VTB-DC-THREAD].
- [VTB-DC-MSG-4] **Attachments.** Documents and presentations given as `proofs` are entries of `attachments`. Each entry MUST carry `id` and `media_type`, and MUST carry the data as `data.json`, `data.base64`, or `data.links` with `data.hash`. An entry that carries a presentation MUST carry `format`, with one of the presentation formats of [VTB-DC-PRES-FMT]. The `proofs` member of `body` lists the `id` of each attachment. An onboarding summary ([VT-PROTO-OP-4]) is an entry of `attachments` that carries its bytes as `data.base64`, and the `summary` member of `body` holds the `id` of that entry. The digest of the summary is the digest of those bytes.
- [VTB-DC-MSG-5] **Signatures.** A JWS of this binding (the `from_prior` JWT, a signed attachment) uses `EdDSA` ([RFC 8037](https://www.rfc-editor.org/rfc/rfc8037)) with an Ed25519 key, or an `alg` of [VT-SIG-6]. A `kid` names a `Multikey` ([VT-SIG-10]). A receiver MUST refuse any other JWS ([VT-BIND-1], [VT-SIG-12]).

| Message | Type | Section |
| --- | --- | --- |
| `onboarding-request` | `https://didcomm.org/vt-flow/2.0/onboarding-request` | [Onboarding Request](#onboarding-request) |
| `information-request` | `https://didcomm.org/vt-flow/2.0/information-request` | [Information Request](#information-request) |
| `information` | `https://didcomm.org/vt-flow/2.0/information` | [Information](#information) |
| `validating` | `https://didcomm.org/vt-flow/2.0/validating` | [Validating](#validating) |
| `onboarding-result` | `https://didcomm.org/vt-flow/2.0/onboarding-result` | [Onboarding Result](#onboarding-result) |
| `withdraw` | `https://didcomm.org/vt-flow/2.0/withdraw` | [Withdraw](#withdraw) |
| `issuance-request` | `https://didcomm.org/vt-flow/2.0/issuance-request` | [Issuance Request](#issuance-request) |
| `offer` | `https://didcomm.org/issue-credential/2.0/offer-credential` | [VTB-DC-ISS] |
| `credential-request` | `https://didcomm.org/issue-credential/2.0/request-credential` | [VTB-DC-ISS] |
| `credential` | `https://didcomm.org/issue-credential/2.0/issue-credential` | [VTB-DC-ISS] |
| `exchange-recorded` | `https://didcomm.org/vt-flow/2.0/exchange-recorded` | [Exchange Recorded](#exchange-recorded) |
| `request` | `https://didcomm.org/vt-flow/2.0/request` | [Request](#request) |
| `answer` | `https://didcomm.org/vt-flow/2.0/answer` | [Answer](#answer) |
| `next` | `https://didcomm.org/vt-flow/2.0/next` | [Next](#next) |
| `presentation-digest` | `https://didcomm.org/vt-flow/2.0/presentation-digest` | [Presentation Digest](#presentation-digest) |
| `presentation-request` | `https://didcomm.org/present-proof/2.0/request-presentation` | [VTB-DC-PRES] |
| `presentation` | `https://didcomm.org/present-proof/2.0/presentation` | [VTB-DC-PRES] |
| `credential-state` | `https://didcomm.org/vt-flow/2.0/credential-state` | [Credential State](#credential-state) |
| `accreditation-state` | `https://didcomm.org/vt-flow/2.0/accreditation-state` | [Accreditation State](#accreditation-state) |
| `service-state` | `https://didcomm.org/vt-flow/2.0/service-state` | [Service State](#service-state) |
| `error` | `https://didcomm.org/report-problem/2.0/problem-report` | [VTB-DC-ERR] |

### Onboarding Request

The `onboarding-request` of [VT-PROTO-OP]. The applicant sends it. Its `id` is the identifier of the onboarding process thread.

Fields of `body`:

- `accreditation_id`: (required) string, the identifier of the pending `Accreditation` entry of the applicant.
- `claims`: (optional) object, the information that the applicant gives at once.
- `proofs`: (optional) array of strings, the `id` of each attachment that supports the request ([VTB-DC-MSG-4]).

```json
{
  "id": "8a3f7c2b-9e4d-4b1a-8f6c-2e5a7d3b9c1f",
  "type": "https://didcomm.org/vt-flow/2.0/onboarding-request",
  "from": "did:webvh:QmS3...:applicant.example.com",
  "to": ["did:webvh:QmT7...:validator.example.com"],
  "created_time": 1765800000,
  "body": {
    "accreditation_id": "4821",
    "claims": { "legalName": "Example Corp" },
    "proofs": ["doc-1"]
  },
  "attachments": [
    {
      "id": "doc-1",
      "media_type": "application/pdf",
      "filename": "registration.pdf",
      "data": { "base64": "JVBERi0xLjcK..." }
    }
  ]
}
```

### Information Request

The `information-request` of [VT-PROTO-OP-2]. The validator sends it in an onboarding process. The issuer sends it in an issuance, before its offer ([VT-PROTO-ISS-1]). The sender sends it any number of times, in the exchange thread.

Fields of `body`:

- `items`: (required) object:
  - `description`: (required) string, what the sender needs.
  - `vtjscs`: (optional) array of strings, the VTJSC identifiers of the credentials whose presentation the sender asks. The presentation runs in a `request` of its own, with the identifier of this thread as `pthid` ([VTB-DC-THREAD-4]).
- `url`: (optional) string, an `https` URL for an out-of-band step. The URL MUST be unique to this exchange.
- `expires`: (optional) date, after which the `url` is not valid.

```json
{
  "id": "c1d2e3f4-0001-4b1a-8f6c-2e5a7d3b9c1f",
  "type": "https://didcomm.org/vt-flow/2.0/information-request",
  "from": "did:webvh:QmT7...:validator.example.com",
  "to": ["did:webvh:QmS3...:applicant.example.com"],
  "thid": "8a3f7c2b-9e4d-4b1a-8f6c-2e5a7d3b9c1f",
  "created_time": 1765800100,
  "body": {
    "items": {
      "description": "Upload a proof of address issued in the last three months.",
      "vtjscs": ["https://ecosystem.example.org/vtjsc/proof-of-address.json"]
    },
    "url": "https://validator.example.com/onboarding/8a3f7c2b/upload",
    "expires": "2026-12-31T23:59:59Z"
  }
}
```

### Information

The `information` of [VT-PROTO-OP-2]. The applicant, or the holder in an issuance ([VT-PROTO-ISS-1]), sends it in answer to an `information-request`.

Fields of `body`:

- `claims`: (optional) object, the information requested.
- `proofs`: (optional) array of strings, the `id` of each attachment that answers the request ([VTB-DC-MSG-4]).

```json
{
  "id": "c1d2e3f4-0002-4b1a-8f6c-2e5a7d3b9c1f",
  "type": "https://didcomm.org/vt-flow/2.0/information",
  "from": "did:webvh:QmS3...:applicant.example.com",
  "to": ["did:webvh:QmT7...:validator.example.com"],
  "thid": "8a3f7c2b-9e4d-4b1a-8f6c-2e5a7d3b9c1f",
  "created_time": 1765800200,
  "body": {
    "claims": { "address": "Calle 1 #2-3, Bogotá" },
    "proofs": ["doc-2"]
  },
  "attachments": [
    {
      "id": "doc-2",
      "media_type": "image/jpeg",
      "data": { "links": ["https://files.example.com/a1b2c3"], "hash": "uU0nuZNNPgilLlLX2n2r-sSE7-N6U4DukIj3rOLvzek" }
    }
  ]
}
```

### Validating

The `validating` of [VT-PROTO-OP]. The validator sends it after it accepts the request, after each `information`, and after each completed out-of-band step. In an issuance, the issuer sends it after each `information` and after each completed out-of-band step ([VT-PROTO-ISS-1]).

Fields of `body`:

- `comment`: (optional) string.

```json
{
  "id": "c1d2e3f4-0003-4b1a-8f6c-2e5a7d3b9c1f",
  "type": "https://didcomm.org/vt-flow/2.0/validating",
  "from": "did:webvh:QmT7...:validator.example.com",
  "to": ["did:webvh:QmS3...:applicant.example.com"],
  "thid": "8a3f7c2b-9e4d-4b1a-8f6c-2e5a7d3b9c1f",
  "created_time": 1765800300,
  "body": { "comment": "Documents received. Review in progress." }
}
```

### Onboarding Result

The `onboarding-result` of [VT-PROTO-OP]. The validator sends it.

Fields of `body`:

- `accreditation_id`: (required) string.
- `outcome`: (required) string, `validated` or `refused`.
- `tx_hash`: (required when `outcome` is `validated`) string, the hash of the Validate Onboarding transaction.
- `comment`: (optional) string.
- `summary`: (optional) string, the `id` of the attachment that carries the onboarding summary that the validator digested on the entry ([VT-PROTO-OP-4], [VTB-DC-MSG-4]).

```json
{
  "id": "c1d2e3f4-0004-4b1a-8f6c-2e5a7d3b9c1f",
  "type": "https://didcomm.org/vt-flow/2.0/onboarding-result",
  "from": "did:webvh:QmT7...:validator.example.com",
  "to": ["did:webvh:QmS3...:applicant.example.com"],
  "thid": "8a3f7c2b-9e4d-4b1a-8f6c-2e5a7d3b9c1f",
  "created_time": 1765800400,
  "body": {
    "accreditation_id": "4821",
    "outcome": "validated",
    "tx_hash": "9F86D081884C7D659A2FEAA0C55AD015A3BF4F1B2B0B822CD15D6C15B0F00A08",
    "summary": "summary-1"
  },
  "attachments": [
    {
      "id": "summary-1",
      "media_type": "application/pdf",
      "filename": "onboarding-summary.pdf",
      "data": { "base64": "JVBERi0xLjcK..." }
    }
  ]
}
```

### Withdraw

The `withdraw` of [VT-PROTO-OP]. The applicant sends it to end the process.

Fields of `body`:

- `accreditation_id`: (required) string.

```json
{
  "id": "c1d2e3f4-0005-4b1a-8f6c-2e5a7d3b9c1f",
  "type": "https://didcomm.org/vt-flow/2.0/withdraw",
  "from": "did:webvh:QmS3...:applicant.example.com",
  "to": ["did:webvh:QmT7...:validator.example.com"],
  "thid": "8a3f7c2b-9e4d-4b1a-8f6c-2e5a7d3b9c1f",
  "created_time": 1765800500,
  "body": { "accreditation_id": "4821" }
}
```

### Issuance Request

The `issuance-request` of [VT-PROTO-ISS]. The holder sends it. Its `id` is the identifier of the exchange thread.

Fields of `body`:

- `vtjsc`: (required) string, the VTJSC identifier of the schema.
- `exchange_id`: (required) string, a UUID that the holder generates ([CIT-5]).
- `claims`: (optional) object.
- `proofs`: (optional) array of strings, the `id` of each attachment that supports the request ([VTB-DC-MSG-4]).
- `replaces`: (optional) string, the `exchange_id` of the issuance of the credential whose re-issuance the holder asks ([VT-PROTO-NOTIF-3]).

```json
{
  "id": "d4e5f6a7-0001-4b1a-8f6c-2e5a7d3b9c1f",
  "type": "https://didcomm.org/vt-flow/2.0/issuance-request",
  "from": "did:webvh:QmS3...:holder.example.com",
  "to": ["did:webvh:QmU9...:issuer.example.com"],
  "created_time": 1765801000,
  "body": {
    "vtjsc": "https://ecosystem.example.org/vtjsc/quality-certification.json",
    "exchange_id": "f7e9c8a2-4b6d-4e1f-9a3c-5d8b2e7f1a4c",
    "claims": { "certificationLevel": "A" }
  }
}
```

### Exchange Recorded

The `exchange-recorded` of [VT-PROTO-3]. The party that recorded the exchange sends it, in the exchange thread.

Fields of `body`:

- `exchange_id`: (required) string.
- `tx_hash`: (required) string, the hash of the included `CredentialIssuance` or `CredentialPresentation` transaction.

```json
{
  "id": "d4e5f6a7-0004-4b1a-8f6c-2e5a7d3b9c1f",
  "type": "https://didcomm.org/vt-flow/2.0/exchange-recorded",
  "from": "did:webvh:QmU9...:issuer.example.com",
  "to": ["did:webvh:QmS3...:holder.example.com"],
  "thid": "d4e5f6a7-0001-4b1a-8f6c-2e5a7d3b9c1f",
  "created_time": 1765801300,
  "body": {
    "exchange_id": "f7e9c8a2-4b6d-4e1f-9a3c-5d8b2e7f1a4c",
    "tx_hash": "2CF24DBA5FB0A30E26E83B2AC5B9E29E1B161E5C1FA7425E73043362938B9824"
  }
}
```

### Request

The `request` of [VT-PRES-VS-MSG]. The verifier sends it. Its `id` is the identifier of the exchange thread.

Fields of `body`:

- `schemas`: (required) non-empty array of objects, each with:
  - `vtjsc`: (required) string.
  - `anchor`: (required) boolean, the verifier asks that the presentation be anchored ([VT-PRES-VS-9]).
- `purpose`: (optional) string.

```json
{
  "id": "e5f6a7b8-0001-4b1a-8f6c-2e5a7d3b9c1f",
  "type": "https://didcomm.org/vt-flow/2.0/request",
  "from": "did:webvh:QmV2...:verifier.example.com",
  "to": ["did:webvh:QmS3...:holder.example.com"],
  "created_time": 1765802000,
  "body": {
    "schemas": [
      { "vtjsc": "https://ecosystem.example.org/vtjsc/organization.json", "anchor": false },
      { "vtjsc": "https://ecosystem.example.org/vtjsc/proof-of-address.json", "anchor": true }
    ],
    "purpose": "Open a business account"
  }
}
```

### Answer

The `answer` of [VT-PRES-VS-MSG]. The holder sends it, in the exchange thread. A schema absent from `credentials`, an empty `credentials`, or no `answer` at all, is a decline ([VT-PRES-VS-MSG-1]).

Fields of `body`:

- `credentials`: (required) array of objects, each with:
  - `vtjsc`: (required) string.
  - `exchange_id`: (required) string, a UUID that the holder generates.
  - `issuer_did`: (required) string.
  - `exchange_required`: (required) boolean.
  - `anchored`: (required) boolean.
  - `more`: (optional) boolean, `ON_REQUEST` only.

```json
{
  "id": "e5f6a7b8-0002-4b1a-8f6c-2e5a7d3b9c1f",
  "type": "https://didcomm.org/vt-flow/2.0/answer",
  "from": "did:webvh:QmS3...:holder.example.com",
  "to": ["did:webvh:QmV2...:verifier.example.com"],
  "thid": "e5f6a7b8-0001-4b1a-8f6c-2e5a7d3b9c1f",
  "created_time": 1765802100,
  "body": {
    "credentials": [
      {
        "vtjsc": "https://ecosystem.example.org/vtjsc/organization.json",
        "exchange_id": "0b1c2d3e-4f50-4617-8899-aabbccddeeff",
        "issuer_did": "did:webvh:QmU9...:issuer.example.com",
        "exchange_required": true,
        "anchored": false,
        "more": false
      }
    ]
  }
}
```

### Next

The `next` of [VT-PRES-VS-MSG]. The verifier sends it, in the exchange thread, under `ON_REQUEST`.

Fields of `body`:

- `vtjsc`: (required) string.

```json
{
  "id": "e5f6a7b8-0006-4b1a-8f6c-2e5a7d3b9c1f",
  "type": "https://didcomm.org/vt-flow/2.0/next",
  "from": "did:webvh:QmV2...:verifier.example.com",
  "to": ["did:webvh:QmS3...:holder.example.com"],
  "thid": "e5f6a7b8-0001-4b1a-8f6c-2e5a7d3b9c1f",
  "created_time": 1765802600,
  "body": { "vtjsc": "https://ecosystem.example.org/vtjsc/organization.json" }
}
```

### Presentation Digest

The `presentation-digest` of [VT-PRES-VS-MSG]. The holder sends it, in the exchange thread, for an anchored presentation ([VT-PRES-VS-9]).

Fields of `body`:

- `exchange_id`: (required) string.
- `presentation_digest`: (required) string, the digest of the presentation that the holder will send ([VT-PRES-VS-9]), hashed with the schema's `digest_algorithm` and encoded as the `digestJCS` of the schema's container is encoded. The input is, for a W3C VTC, the Verifiable Presentation object, the one element of the `vp_token` array, canonicalized with JCS; for an SD-JWT VTC, the bytes of the string that is the one element of the `vp_token` array, the SD-JWT with its disclosures and its Key Binding JWT; for an AnonCreds VTC, the proof object, canonicalized with JCS.

```json
{
  "id": "e5f6a7b8-0004-4b1a-8f6c-2e5a7d3b9c1f",
  "type": "https://didcomm.org/vt-flow/2.0/presentation-digest",
  "from": "did:webvh:QmS3...:holder.example.com",
  "to": ["did:webvh:QmV2...:verifier.example.com"],
  "thid": "e5f6a7b8-0001-4b1a-8f6c-2e5a7d3b9c1f",
  "created_time": 1765802300,
  "body": {
    "exchange_id": "1c2d3e4f-5061-4728-99aa-bbccddeeff00",
    "presentation_digest": "n4bQgYhMfWWaL+qgxVrQFaO/TxsrC4Is0V1sFbDwCgg="
  }
}
```

### Credential State

The `credential-state` of [VT-PROTO-NOTIF]. The issuer sends it. It opens a thread of its own.

Fields of `body`:

- `exchange_id`: (required) string, the `exchange_id` of the issuance of the credential.
- `state`: (required) string: `revoked`, `suspended`, `reinstated`, `expiring` or `to-be-replaced`.
- `valid_until`: (required when `state` is `expiring`) date.
- `tx_hash`: (optional) string.
- `comment`: (optional) string.

```json
{
  "id": "f6a7b8c9-0001-4b1a-8f6c-2e5a7d3b9c1f",
  "type": "https://didcomm.org/vt-flow/2.0/credential-state",
  "from": "did:webvh:QmU9...:issuer.example.com",
  "to": ["did:webvh:QmS3...:holder.example.com"],
  "created_time": 1765803000,
  "body": {
    "exchange_id": "f7e9c8a2-4b6d-4e1f-9a3c-5d8b2e7f1a4c",
    "state": "revoked",
    "tx_hash": "6B86B273FF34FCE19D6B804EFF5A3F5747ADA4EAA22F1D49C01E52DDB7875B4B"
  }
}
```

### Accreditation State

The `accreditation-state` of [VT-PROTO-NOTIF]. The party that sent the transaction sends it. It opens a thread of its own.

Fields of `body`:

- `accreditation_id`: (required) string.
- `state`: (required) string: `revoked`, `effective-until-changed`, `slashed`, `excluded` or `exclusion-lifted`.
- `effective_until`: (required when `state` is `effective-until-changed`) date, the new value.
- `tx_hash`: (optional) string.
- `comment`: (optional) string.

```json
{
  "id": "f6a7b8c9-0002-4b1a-8f6c-2e5a7d3b9c1f",
  "type": "https://didcomm.org/vt-flow/2.0/accreditation-state",
  "from": "did:webvh:QmT7...:validator.example.com",
  "to": ["did:webvh:QmS3...:applicant.example.com"],
  "created_time": 1765803100,
  "body": {
    "accreditation_id": "4821",
    "state": "effective-until-changed",
    "effective_until": "2027-06-30T00:00:00Z"
  }
}
```

### Service State

The `service-state` of [VT-PROTO-NOTIF]. The VS whose identifier was rotated sends it, over the channels established under its former identifier. It opens a thread of its own.

Fields of `body`:

- `state`: (required) string: `rotated`.
- `vid`: (required) string, the new identifier.
- `transition_until`: (required) date, the end of the transition window of the former identifier.
- `tx_hash`: (optional) string.
- `comment`: (optional) string.

```json
{
  "id": "f6a7b8c9-0003-4b1a-8f6c-2e5a7d3b9c1f",
  "type": "https://didcomm.org/vt-flow/2.0/service-state",
  "from": "did:webvh:QmU9...:issuer.example.com",
  "to": ["did:webvh:QmS3...:holder.example.com"],
  "created_time": 1765803200,
  "body": {
    "state": "rotated",
    "vid": "did:webvh:QmW4...:issuer.example.com",
    "transition_until": "2027-01-15T00:00:00Z",
    "tx_hash": "D4735E3A265E16EEE03F59718B9B5D03019C07D8B6C51F90DA3A666EEC13AB35"
  }
}
```

## [VTB-DC-ISS] Credential Issuance

The `offer`, `credential-request` and `credential` of [VT-PROTO-ISS] are the `offer-credential`, `request-credential` and `issue-credential` messages of Issue Credential 2.0, carried in a DIDComm v2 envelope as [VTB-DC-ISS-1] gives it.

- [VTB-DC-ISS-1] **Envelope.** The `type` of each message is `https://didcomm.org/issue-credential/2.0/<name>`. The fields of the message (`goal_code`, `comment`, `credential_preview`) are members of `body`. Each attachment that Issue Credential 2.0 places in `offers~attach`, `requests~attach` or `credentials~attach` is an entry of the top-level `attachments`, with an `id`, a `media_type` of `application/json`, the format identifier in `format`, and the content in `data.json` or `data.base64`, as the DIDComm v2 section of RFC 0884 gives it. `body` carries no `formats`. The messages of one issuance share one `thid`, and carry `pthid` as [VTB-DC-THREAD-3] gives it.
- [VTB-DC-ISS-2] **Offer.** The `offer-credential` carries in `body`, in addition to the fields of Issue Credential 2.0: `vtjsc` (required, string), `issuer_did` (required, string), `exchange_required` (required, boolean), and `summary` (optional, string, the `id` of the attachment that carries the onboarding summary, [VT-PROTO-OP-4], [VTB-DC-MSG-4]). That attachment carries no `format`. `replaces` (optional, string, the `exchange_id` of the issuance this credential replaces, [VT-PROTO-NOTIF-3]) is a member of `body`; `replacement_id` of Issue Credential 2.0 is not used. The `comment` of [VT-PROTO-ISS] is the `comment` of Issue Credential 2.0. The format-specific offer is one attachment, in the format that [VTB-DC-ISS-FMT] gives for the container of the schema.
- [VTB-DC-ISS-3] **Credential request.** The `request-credential` carries `exchange_id` (required, string) in `body`. The format-specific request is one attachment, in the format that [VTB-DC-ISS-FMT] gives. When the format needs a signed attachment ([VTB-DC-ISS-W3C], [VTB-DC-ISS-SDJWT], [VTB-DC-MSG-5]), that attachment is a second entry of `attachments`, with `media_type` `application/json` and no `format`; its `id` is the `attachment_id` of the binding proof.
- [VTB-DC-ISS-4] **Credential.** The `issue-credential` carries the credential as one attachment, in the format that [VTB-DC-ISS-FMT] gives. The `exchange_id` of the `credential` of [VT-PROTO-ISS] is the `exchange_id` of the `request-credential` of the thread; `issue-credential` carries no member for it. The issuer SHOULD set `please_ack` on it. The holder sends `ack` of Issue Credential 2.0 once it has stored the credential ([VT-PROTO-ISS-4]). A holder that discards the credential sends `error` ([VTB-DC-ERR]) with the code that [VT-PROTO-ISS-4] gives, or nothing.
- [VTB-DC-ISS-5] **Proposal.** The `propose-credential` of Issue Credential 2.0 is not used. The holder asks for a credential with `issuance-request`.
- [VTB-DC-ISS-6] **New offer in one exchange.** When the issuer voids an offer and sends a new one under the same `exchange_id` ([VT-PROTO-ISS-5]), it ends the Issue Credential 2.0 thread with its `problem-report` and opens a new thread, with the same `pthid`. The holder sends its `request-credential` in the new thread, with the same `exchange_id`.

### [VTB-DC-ISS-FMT] Attachment Formats of an Issuance

| Container | Offer | Credential request | Credential |
| --- | --- | --- | --- |
| [VT-CRED-ANON] | `anoncreds/credential-offer@v1.0` | `anoncreds/credential-request@v1.0` | `anoncreds/credential@v1.0` |
| [VT-CRED-W3C] | `didcomm/w3c-di-vc-offer@v0.1` | `didcomm/w3c-di-vc-request@v0.1` | `didcomm/w3c-di-vc@v0.1` |
| [VT-CRED-SDJWT] | `didcomm/dc-sd-jwt-offer@v1.0` | `didcomm/dc-sd-jwt-request@v1.0` | `didcomm/dc-sd-jwt@v1.0` |

The formats are defined by [Aries RFC 0771](https://github.com/hyperledger/aries-rfcs/blob/main/features/0771-anoncreds-attachments/README.md), [Aries RFC 0809](https://github.com/hyperledger/aries-rfcs/blob/main/features/0809-w3c-data-integrity-credential-attachment/README.md) and [Aries RFC 0884](https://github.com/hyperledger/aries-rfcs/blob/main/features/0884-dc-sd-jwt-credential-attachment/README.md).

#### [VTB-DC-ISS-ANON] AnonCreds VTCs

- [VTB-DC-ISS-ANON-1] The offer attachment is the AnonCreds credential offer. The request attachment is the AnonCreds credential request. The credential attachment is the AnonCreds credential. The three carry `media_type` `application/json` and the data as `data.json` or `data.base64`.

#### [VTB-DC-ISS-W3C] W3C VTCs

- [VTB-DC-ISS-W3C-1] **Offer.** The offer attachment carries `data_model_versions_supported` with the one value `2.0` and `credential`: the credential to be issued, without its proof ([VT-PROTO-ISS]). The holder of a W3C VTC is its `credentialSubject.id`. For a `SERVICE` schema, `binding_required` is `false`, no binding method is used, and `credentialSubject.id` is the DID of the holder's verifiable service entry. For a `PERSON` schema, `binding_required` is `true` and `binding_method` carries `didcomm_signed_attachment` (`algs_supported`, from `EdDSA`, `ML-DSA-44` and `ML-DSA-65`, the algorithms of the keys of [VT-SIG-2]; `did_methods_supported` with the one value `key`; and a `nonce` that the issuer creates for this offer, from a cryptographically secure random source, with at least 120 bits of entropy); the offered `credential` carries no `credentialSubject.id`, and the holder chooses the subject DID ([VTB-DC-ISS-W3C-2]).
- [VTB-DC-ISS-W3C-2] **Request.** The request attachment carries `data_model_version` `2.0`. For a `SERVICE` schema, it carries no `binding_proof`. For a `PERSON` schema, it carries `binding_proof` with `didcomm_signed_attachment.attachment_id`: the `id` of a second attachment of the message ([VTB-DC-ISS-3]), whose `data.base64` is the JSON `{"nonce": "<nonce of the offer>"}` and whose `data.jws` is the signature of the holder over it, with a protected header that carries `alg` and `kid`, the DID URL of the key of a `did:key`. A party expands that `did:key` with the `Multikey` format: the method-specific identifier is the `publicKeyMultibase` of the key ([VT-SIG-10]). The issuer MUST verify the signature and the nonce before it signs the credential.
- [VTB-DC-ISS-W3C-3] **Credential.** The credential attachment carries `credential`: the credential with its Data Integrity proof ([VT-CRED-W3C]). For a `PERSON` schema, its `credentialSubject.id` is the DID of the `kid` of the binding proof, as RFC 0809 gives it.

```json
{
  "id": "d4e5f6a7-0002-4b1a-8f6c-2e5a7d3b9c1f",
  "type": "https://didcomm.org/issue-credential/2.0/offer-credential",
  "from": "did:webvh:QmU9...:issuer.example.com",
  "to": ["did:webvh:QmS3...:holder.example.com"],
  "thid": "d4e5f6a7-0002-4b1a-8f6c-2e5a7d3b9c1f",
  "pthid": "d4e5f6a7-0001-4b1a-8f6c-2e5a7d3b9c1f",
  "created_time": 1765801100,
  "body": {
    "vtjsc": "https://ecosystem.example.org/vtjsc/quality-certification.json",
    "issuer_did": "did:webvh:QmU9...:issuer.example.com",
    "exchange_required": true,
    "credential_preview": {
      "@type": "https://didcomm.org/issue-credential/2.0/credential-preview",
      "attributes": [{ "name": "certificationLevel", "value": "A" }]
    }
  },
  "attachments": [
    {
      "id": "offer-1",
      "media_type": "application/json",
      "format": "didcomm/w3c-di-vc-offer@v0.1",
      "data": {
        "json": {
          "data_model_versions_supported": ["2.0"],
          "binding_required": false,
          "credential": {
            "@context": ["https://www.w3.org/ns/credentials/v2"],
            "type": ["VerifiableCredential", "VerifiableTrustCredential", "QualityCertificationCredential"],
            "issuer": "did:webvh:QmU9...:issuer.example.com",
            "credentialSchema": { "id": "https://ecosystem.example.org/vtjsc/quality-certification.json", "type": "JsonSchemaCredential" },
            "credentialSubject": { "id": "did:webvh:QmS3...:holder.example.com", "certificationLevel": "A" }
          }
        }
      }
    }
  ]
}
```

For a `PERSON` schema, the offer carries the binding method and no `credentialSubject.id`:

```json
{
  "id": "b8c9d0e1-0002-4b1a-8f6c-2e5a7d3b9c1f",
  "type": "https://didcomm.org/issue-credential/2.0/offer-credential",
  "from": "did:webvh:QmU9...:issuer.example.com",
  "to": ["did:peer:4zQmXk..."],
  "thid": "b8c9d0e1-0002-4b1a-8f6c-2e5a7d3b9c1f",
  "pthid": "b8c9d0e1-0001-4b1a-8f6c-2e5a7d3b9c1f",
  "created_time": 1765803100,
  "body": {
    "vtjsc": "https://ecosystem.example.org/vtjsc/membership.json",
    "issuer_did": "did:webvh:QmU9...:issuer.example.com",
    "exchange_required": true,
    "credential_preview": {
      "@type": "https://didcomm.org/issue-credential/2.0/credential-preview",
      "attributes": [{ "name": "memberLevel", "value": "Gold" }]
    }
  },
  "attachments": [
    {
      "id": "offer-1",
      "media_type": "application/json",
      "format": "didcomm/w3c-di-vc-offer@v0.1",
      "data": {
        "json": {
          "data_model_versions_supported": ["2.0"],
          "binding_required": true,
          "binding_method": {
            "didcomm_signed_attachment": {
              "algs_supported": ["EdDSA", "ML-DSA-44", "ML-DSA-65"],
              "did_methods_supported": ["key"],
              "nonce": "hK3pQ8vT2mXwZ5rB9cNdYg"
            }
          },
          "credential": {
            "@context": ["https://www.w3.org/ns/credentials/v2"],
            "type": ["VerifiableCredential", "VerifiableTrustCredential", "MembershipCredential"],
            "issuer": "did:webvh:QmU9...:issuer.example.com",
            "credentialSchema": { "id": "https://ecosystem.example.org/vtjsc/membership.json", "type": "JsonSchemaCredential" },
            "credentialSubject": { "memberLevel": "Gold" }
          }
        }
      }
    }
  ]
}
```

The request carries the binding proof and the signed attachment. The `data.base64` of the signed attachment decodes to `{"nonce":"hK3pQ8vT2mXwZ5rB9cNdYg"}`, and the protected header of its `data.jws` to `{"alg":"EdDSA","kid":"did:key:z6Mkkw...#z6Mkkw..."}`:

```json
{
  "id": "b8c9d0e1-0003-4b1a-8f6c-2e5a7d3b9c1f",
  "type": "https://didcomm.org/issue-credential/2.0/request-credential",
  "from": "did:peer:4zQmXk...",
  "to": ["did:webvh:QmU9...:issuer.example.com"],
  "thid": "b8c9d0e1-0002-4b1a-8f6c-2e5a7d3b9c1f",
  "pthid": "b8c9d0e1-0001-4b1a-8f6c-2e5a7d3b9c1f",
  "created_time": 1765803200,
  "body": {
    "exchange_id": "3e5a7c91-2b4d-4f60-8a1c-9d7e6f5b4a32"
  },
  "attachments": [
    {
      "id": "request-1",
      "media_type": "application/json",
      "format": "didcomm/w3c-di-vc-request@v0.1",
      "data": {
        "json": {
          "data_model_version": "2.0",
          "binding_proof": {
            "didcomm_signed_attachment": { "attachment_id": "binding-1" }
          }
        }
      }
    },
    {
      "id": "binding-1",
      "media_type": "application/json",
      "data": {
        "base64": "eyJub25jZSI6ImhLM3BROHZUMm1Yd1o1ckI5Y05kWWcifQ",
        "jws": {
          "protected": "eyJhbGciOiJFZERTQSIsImtpZCI6ImRpZDprZXk6ejZNa2t3...",
          "signature": "3dZWsuru7QAVFUCtTd0s7uc1peYEijx4eyt5..."
        }
      }
    }
  ]
}
```

#### [VTB-DC-ISS-SDJWT] SD-JWT VTCs

- [VTB-DC-ISS-SDJWT-1] **Offer.** The offer attachment carries `binding_required` `true`, `binding_method` with `didcomm_signed_attachment` (`algs_supported`, from the algorithms of [VT-SIG-6]; `did_methods_supported`, which lists the DID method of the holder's verifiable service entry when the holder is a VS; `jwk_supported` `true` when the holder is a VUA; and a `nonce` that the issuer creates for this offer, from a cryptographically secure random source, with at least 120 bits of entropy), `selectively_disclosable_claims`, and `credential`: the claims of the credential to be issued, with `vct` and without `cnf` ([VT-PROTO-ISS-6]). The `summary` of [VT-PROTO-OP-4] is not a member of the offer attachment ([VTB-DC-ISS-2]).
- [VTB-DC-ISS-SDJWT-2] **Request.** The request attachment carries `binding_proof` with `didcomm_signed_attachment.attachment_id`: the `id` of a second attachment of the message, whose `data.base64` is the JSON `{"nonce": "<nonce of the offer>"}` and whose `data.jws` is the signature of the holder over it, with a protected header that carries `alg` and either `kid`, a DID URL of a verification method of the holder, or `jwk`, the public key. This signed attachment is the proof of possession of [VT-PROTO-ISS-6]: it is fresh because the nonce is the nonce of this offer. The issuer MUST verify the signature and the nonce before it signs the credential, and binds the key as `cnf.kid` or `cnf.jwk`.
- [VTB-DC-ISS-SDJWT-3] **Credential.** The credential attachment carries `credential`: the SD-JWT in compact serialization with all its disclosures and no Key Binding JWT, as the `credential` member of `data.json`, with `media_type` `application/json`.
- [VTB-DC-ISS-SDJWT-4] **Holder key.** When the holder is a VS, the signed attachment carries `kid`: a DID URL under the DID of its verifiable service entry, the party of the channel ([VTB-DC-CHAN-7]), in the `authentication` relationship of that DID Document; the issuer MUST verify that it is. When the holder is a VUA, the signed attachment carries `jwk`, and the credential binds the key as `cnf.jwk`.

## [VTB-DC-PRES] Credential Presentation

The `presentation-request` and `presentation` of [VT-PRES-VS-MSG] are the `request-presentation` and `presentation` messages of Present Proof 2.0, carried in a DIDComm v2 envelope as [VTB-DC-PRES-1] gives it. The `request`, `answer`, `next` and `presentation-digest` are `vt-flow` messages ([VTB-DC-MSG]).

- [VTB-DC-PRES-1] **Envelope.** The `type` of each message is `https://didcomm.org/present-proof/2.0/<name>`. The fields of the message (`goal_code`, `comment`, `will_confirm`) are members of `body`. Each attachment that Present Proof 2.0 places in `request_presentations~attach` or `presentations~attach` is an entry of the top-level `attachments`, with an `id`, a `media_type` of `application/json`, the format identifier in `format`, and the content in `data.json` or `data.base64`, as the DIDComm v2 section of RFC 0882 gives it. `body` carries no `formats`. The two messages of one presentation share one `thid`, and carry the identifier of the exchange thread as `pthid` ([VTB-DC-THREAD-3]).
- [VTB-DC-PRES-2] **Presentation request.** The `request-presentation` carries `exchange_id` (required, string) in `body`: the `exchange_id` of the credential answered. The request is one attachment, in the format that [VTB-DC-PRES-FMT] gives for the container of the schema. It carries the `nonce` of [VT-PRES-VS-MSG-2] where [VTB-DC-PRES-FMT] places it. One `request-presentation` asks one credential.
- [VTB-DC-PRES-3] **Presentation.** The `presentation` is one attachment, in the format that [VTB-DC-PRES-FMT] gives. It is the presentation of the `exchange_id` of its thread. The verifier SHOULD set `will_confirm` `true` in its request, and sends `ack` of Present Proof 2.0 after it verifies the presentation ([VT-PRES-VS-7]).
- [VTB-DC-PRES-4] **Verifier identifier.** Where a container names the verifier in the proof (the `aud` of a Key Binding JWT, the `domain` of a Verifiable Presentation, [VT-PRES-VS-MSG-3]), the identifier is the string `didcomm:` followed by the DID of the verifier, the party of the channel ([VTB-DC-CHAN-7]), with no path, query or fragment. For a VS, that DID is the DID of its verifiable service entry. For a VUA verifier ([PRB-1]), it is the `did:peer` of the VUA on the channel. The holder MUST verify that the DID in the identifier is the `from` of the `request-presentation` or the DID that `from` is asserted under ([VTB-DC-CHAN-8]), and MUST refuse the request otherwise.
- [VTB-DC-PRES-5] **Proposal.** The `propose-presentation` of Present Proof 2.0 is not used. The holder answers a `request` with `answer`.
- [VTB-DC-PRES-6] **Anchored presentation.** For an anchored presentation ([VT-PRES-VS-9]), the verifier sends `request-presentation` right after the `answer`, the holder sends `presentation-digest` in the exchange thread, the verifier sends `exchange-recorded` in the exchange thread, and the holder then sends `presentation` in the Present Proof 2.0 thread of the request.

### [VTB-DC-PRES-FMT] Attachment Formats of a Presentation

| Container | Presentation request | Presentation |
| --- | --- | --- |
| [VT-CRED-ANON] | `anoncreds/proof-request@v1.0` | `anoncreds/proof@v1.0` |
| [VT-CRED-W3C] | `didcomm/dcql-request@v1.0` | `didcomm/dcql-presentation@v1.0` |
| [VT-CRED-SDJWT] | `didcomm/dcql-request@v1.0` | `didcomm/dcql-presentation@v1.0` |

The formats are defined by [Aries RFC 0771](https://github.com/hyperledger/aries-rfcs/blob/main/features/0771-anoncreds-attachments/README.md) and [Aries RFC 0882](https://github.com/hyperledger/aries-rfcs/blob/main/features/0882-dcql-presentation-attachment/README.md). The DCQL credential format of a W3C VTC is `ldp_vc`, as RFC 0882 defines it. A presentation attached to the `proofs` of an `onboarding-request`, an `information` or an `issuance-request` uses a presentation format of this table.

#### [VTB-DC-PRES-ANON] AnonCreds VTCs

- [VTB-DC-PRES-ANON-1] **Request.** The request attachment is an AnonCreds proof request. Its `nonce` is the nonce of [VT-PRES-VS-MSG-2]: a decimal number of 80 bits that the verifier generates for this request. Its `requested_attributes` holds one entry whose `names` lists the attributes to disclose and whose `restrictions` is one entry that names the `schema_id` of the AnonCreds Schema of the VTJSC and nothing else. Its `requested_predicates` MAY name predicates, each with the same `restrictions`. When the credential definition of the issuer supports revocation ([TR-11]), the request carries `non_revoked` with `to` the time of the request, and the proof carries the non-revocation proof.
- [VTB-DC-PRES-ANON-2] **Presentation.** The presentation attachment is the AnonCreds proof, bound to that nonce.

#### [VTB-DC-PRES-W3C] W3C VTCs

- [VTB-DC-PRES-W3C-1] **Request.** The request attachment carries `dcql_query`: the DCQL query of [VT-PRES-VS-MSG-4], with one credential query of `format` `ldp_vc`, `meta.type_values` with one entry (`["https://www.w3.org/2018/credentials#VerifiableCredential"]`), and a `claims` entry whose `path` is `["credentialSchema", "id"]` and whose `values` holds the VTJSC identifier of the schema and nothing else; the schema is selected by that claim. It also carries `nonce`: the nonce of [VT-PRES-VS-MSG-2], encoded with the characters that RFC 0882 allows; and `audience`: the verifier identifier of [VTB-DC-PRES-4].
- [VTB-DC-PRES-W3C-2] **Presentation.** The presentation attachment carries `vp_token`: an object with one member, named by the `id` of the credential query, whose value is an array of one Verifiable Presentation. The presentation holds the credential whole in `verifiableCredential` ([VT-PRES-VS-7]) and one Data Integrity proof ([VT-SIG-2], [VT-SIG-3]), with `proofPurpose` `authentication`, `challenge` equal to the `nonce` of the request, `domain` equal to the `audience` of the request, and a `verificationMethod` that is a DID URL under the `credentialSubject.id` of the credential, in the `authentication` relationship of its DID Document. For a `SERVICE` schema, that DID is the DID of the holder's verifiable service entry, the party of the channel ([VTB-DC-CHAN-7]). For a `PERSON` schema, it is the `did:key` that the holder bound at issuance ([VTB-DC-ISS-W3C-2], [VTB-DC-ISS-W3C-3]), whatever `from` the VUA uses on the channel. A W3C VTC whose `credentialSubject` has no `id`, or an `id` that is not a DID, has no holder DID and cannot be presented over a trusted channel. The holder MAY set `expires` on the proof ([VT-PRES-VS-8]).
- [VTB-DC-PRES-W3C-3] **Holder binding.** The verifier sets `require_cryptographic_holder_binding` to `true`, or leaves it absent. A presentation without a proof is refused.

#### [VTB-DC-PRES-SDJWT] SD-JWT VTCs

- [VTB-DC-PRES-SDJWT-1] **Request.** The request attachment carries `dcql_query`: the DCQL query of [VT-PRES-VS-MSG-3], with one credential query of `format` `dc+sd-jwt`, `meta.vct_values` with the `vct` of the schema, and `claims`; `nonce`: the nonce of [VT-PRES-VS-MSG-2]; and `audience`: the verifier identifier of [VTB-DC-PRES-4].
- [VTB-DC-PRES-SDJWT-2] **Presentation.** The presentation attachment carries `vp_token`: an object with one member, named by the `id` of the credential query, whose value is an array of one presentation: the SD-JWT with the disclosures of the claims asked and its Key Binding JWT, whose `nonce` is the `nonce` of the request, whose `aud` is the `audience` of the request, and whose `sd_hash` is computed as SD-JWT VC defines it. The holder MAY set `exp` on the Key Binding JWT ([VT-PRES-VS-8]).

```json
{
  "id": "e5f6a7b8-0003-4b1a-8f6c-2e5a7d3b9c1f",
  "type": "https://didcomm.org/present-proof/2.0/request-presentation",
  "from": "did:webvh:QmV2...:verifier.example.com",
  "to": ["did:webvh:QmS3...:holder.example.com"],
  "thid": "e5f6a7b8-0003-4b1a-8f6c-2e5a7d3b9c1f",
  "pthid": "e5f6a7b8-0001-4b1a-8f6c-2e5a7d3b9c1f",
  "created_time": 1765802200,
  "body": {
    "exchange_id": "1c2d3e4f-5061-4728-99aa-bbccddeeff00",
    "will_confirm": true
  },
  "attachments": [
    {
      "id": "req-1",
      "media_type": "application/json",
      "format": "didcomm/dcql-request@v1.0",
      "data": {
        "json": {
          "dcql_query": {
            "credentials": [
              {
                "id": "org",
                "format": "dc+sd-jwt",
                "meta": { "vct_values": ["https://ecosystem.example.org/vct/organization"] },
                "claims": [{ "path": ["legalName"] }, { "path": ["registrationNumber"] }]
              }
            ]
          },
          "nonce": "Zm5kc2tqZmhza2pkZmhza2pkZmhzZGtqZmg",
          "audience": "didcomm:did:webvh:QmV2...:verifier.example.com"
        }
      }
    }
  ]
}
```

## [VTB-DC-ERR] Errors

- [VTB-DC-ERR-1] **Message.** The `error` of [VT-PROTO-4] is a `problem-report` of the [Report Problem 2.0](https://identity.foundation/didcomm-messaging/spec/v2.1/#problem-reports) protocol of DIDComm Messaging. Its `pthid` is the identifier of the exchange thread ([VTB-DC-THREAD-1]).
- [VTB-DC-ERR-2] **Code.** The `code` of the problem report is `e.p.vt-flow.<code>`, where `<code>` is a code of [VT-PROTO-4]: `malformed`, `out-of-order`, `unknown-exchange`, `mixed-request`, `no-longer-available`, `exchange-not-recorded`, `invalid-accreditation`, `invalid-schema` or `invalid-claims`.
- [VTB-DC-ERR-3] **Fields.** The `comment` of [VT-PROTO-4] is the `comment` of the problem report. When the error concerns one credential of an exchange, `args` holds its `exchange_id` as its first element, and `comment` MAY refer to it as `{1}`.
- [VTB-DC-ERR-4] **Other problem reports.** A problem report whose `code` has another scope or descriptor (for example `e.p.msg.unsupported` of DIDComm Messaging, or the problem reports of Issue Credential 2.0 and Present Proof 2.0 in their own threads) is not an `error` of [VT-PROTO-4]. A party processes it as the protocol that defines it specifies.
- [VTB-DC-ERR-5] **Decline.** A decline is not an error ([VT-PROTO-4]). A party that declines sends no problem report for it.

```json
{
  "id": "a7b8c9d0-0001-4b1a-8f6c-2e5a7d3b9c1f",
  "type": "https://didcomm.org/report-problem/2.0/problem-report",
  "from": "did:webvh:QmS3...:holder.example.com",
  "to": ["did:webvh:QmV2...:verifier.example.com"],
  "pthid": "e5f6a7b8-0001-4b1a-8f6c-2e5a7d3b9c1f",
  "created_time": 1765802700,
  "body": {
    "code": "e.p.vt-flow.no-longer-available",
    "comment": "The credential of exchange {1} is no longer presentable.",
    "args": ["0b1c2d3e-4f50-4617-8899-aabbccddeeff"]
  }
}
```

## [VTB-DC-RES] Resumption

- [VTB-DC-RES-1] **New channel.** A party resumes an exchange over a new channel with the same peer ([VT-PROTO-7], [VTB-DC-CHAN-7]) by sending, over that channel, the next message that the exchange awaits, with the `thid` of the exchange thread. The receiver finds the exchange by the `accreditation_id` or the `exchange_id` of the message, and by the `thid`. It continues from the last state it reached, and the state of the VPR prevails ([VT-PROTO-7]).
- [VTB-DC-RES-2] **Same peer.** The receiver MUST resume an exchange only on a channel whose peer is the party that began it ([VTB-DC-CHAN-7]): for a VUA, the same `did:peer`; for a VS, the same verifiable service entry, under its current identifier ([VT-PROTO-8]). A message that names the exchange from another party is answered with `error` `unknown-exchange`.
- [VTB-DC-RES-3] **Subthreads.** An Issue Credential 2.0 or Present Proof 2.0 thread does not continue over a new channel. The party that resumes opens a new thread with the same `pthid` and the same `exchange_id` ([VTB-DC-THREAD-6]): the issuer sends a new `offer-credential`, or the verifier a new `request-presentation`. An exchange that was recorded on the VPR is not recorded again ([VT-PROTO-3]): the issuer issues in the new thread the credential whose digest it anchored. When the digest of the presentation is recorded, the new `request-presentation` repeats the `nonce` and the `audience` of the request the holder digested against, which the verifier keeps with the exchange, and the holder sends exactly the presentation it digested. When no digest is recorded, the new request carries a new nonce ([VT-PRES-VS-MSG-2]).
- [VTB-DC-RES-4] **Rotation.** Within the transition window of a former identifier ([VT-CHAN-5]), a party completes or resumes an exchange begun under that identifier over a channel established with the current identifier, as [VT-PROTO-8] gives it. The `from_prior` header of [VTB-DC-CHAN-5] names the former DID that the new channel continues; the peer reads the rotation on the VPR whatever the header says ([VT-PROTO-NOTIF-4]).

## Implementations

| Name / Link | Implementation Notes |
| --- | --- |
| [VS Agent](https://github.com/2060-io/vs-agent) | Verana VS Agent, v5 generation. In progress. |
| [Hologram](https://hologram.zone) | Verifiable User Agent of 2060.io. In progress. |

## Endnotes

### Future Considerations

- **Binding of the proof of possession to the issuer.** The signed attachment of [VTB-DC-ISS-SDJWT-2] signs the nonce of the offer and names no issuer. Whether its payload must also carry the identifier of the issuer, and whether [VT-BIND-1] must require it of every binding, is open (verifiable-trust-spec issue [#83](https://github.com/verana-labs/verifiable-trust-spec/issues/83)).
- **DCQL for W3C VTCs.** The `ldp_vc` rules of RFC 0882 come from an open pull request ([aries-rfcs #887](https://github.com/decentralized-identity/aries-rfcs/pull/887)), and RFC 0882 marks its rules for W3C credentials experimental. [VTB-DC-PRES-W3C] follows that pull request. A change there changes this binding.
- **Application protocols.** The services carried over a trusted channel ([VT-PROTO-5]) are defined by application protocols, not by this binding. An application protocol over DIDComm v2 uses its own type identifiers and threads.
- **Registration.** Publish the protocol at [didcomm.org](https://didcomm.org) once the binding is stable.

### Changes from vt-flow 1.0

- DIDComm v2 only. The DIDComm v1 envelope is not supported.
- The states, the flow variants and the reconnection table of 1.0 are replaced by the rules of [VT-PROTO] and by [VTB-DC-RES].
- `participant_id` and `participant_session_id` are replaced by `accreditation_id` and `exchange_id`.
- `oob-link` is replaced by the `url` of `information-request`. `credential-state-change` is replaced by `credential-state`. `accreditation-state` and `service-state` are new.
- The presentation exchange (`request`, `answer`, `next`, `presentation-digest`, Present Proof 2.0) is new.
- Issue Credential 2.0 carries W3C VTCs with RFC 0809, AnonCreds VTCs with RFC 0771 and SD-JWT VTCs with RFC 0884. RFC 0593 is not used.
- Errors are Report Problem 2.0 messages with codes `e.p.vt-flow.<code>`, where `<code>` is a code of [VT-PROTO-4]. The `vt-flow.*` codes of 1.0 are retired.

### References

- [Verifiable Trust v5 Specification](https://verana-labs.github.io/verifiable-trust-spec/): [VT-CHAN](https://verana-labs.github.io/verifiable-trust-spec/#vt-chan-trusted-channels), [VT-PROTO](https://verana-labs.github.io/verifiable-trust-spec/#vt-proto-verifiable-trust-protocol), [VT-SIG](https://verana-labs.github.io/verifiable-trust-spec/#vt-sig-did-methods-signatures-and-keys), [VT-PRES-VS](https://verana-labs.github.io/verifiable-trust-spec/#vt-pres-vs-credential-presentation), [VT-BIND](https://verana-labs.github.io/verifiable-trust-spec/#vt-bind-bindings), [VT-CRED-ANON](https://verana-labs.github.io/verifiable-trust-spec/#vt-cred-anon-anoncreds-verifiable-trust-credential-vtc), [VT-CRED-W3C](https://verana-labs.github.io/verifiable-trust-spec/#vt-cred-w3c-w3c-verifiable-trust-credential-vtc), [VT-CRED-SDJWT](https://verana-labs.github.io/verifiable-trust-spec/#vt-cred-sdjwt-sd-jwt-verifiable-trust-credential-vtc), [CIT](https://verana-labs.github.io/verifiable-trust-spec/#cit-credential-issued-to), [PRB](https://verana-labs.github.io/verifiable-trust-spec/#prb-presentation-requested-by), [VS-CONN-VS](https://verana-labs.github.io/verifiable-trust-spec/#vs-conn-vs-requirements-for-a-vs-to-accept-a-connection-from-another-service), [VS-CONN-VUA](https://verana-labs.github.io/verifiable-trust-spec/#vs-conn-vua-requirements-for-a-vs-to-accept-a-connection-from-a-vua), [VUA-REQ](https://verana-labs.github.io/verifiable-trust-spec/#vua-req-requirements-for-a-user-agent-to-qualify-as-a-verifiable-user-agent-vua).
- [DIDComm Messaging v2.1](https://identity.foundation/didcomm-messaging/spec/v2.1/): message structure, threads, attachments, authenticated encryption, `from_prior`, Out-of-Band 2.0, Report Problem 2.0.
- [Peer DID Method Specification](https://identity.foundation/peer-did-method-spec/): `did:peer` numalgo 2 and 4.
- [The did:key Method](https://w3c-ccg.github.io/did-key-spec/): the subject DID of a W3C VTC of a `PERSON` schema.
- [Aries RFC 0453 Issue Credential 2.0](https://github.com/hyperledger/aries-rfcs/blob/main/features/0453-issue-credential-v2/README.md).
- [Aries RFC 0454 Present Proof 2.0](https://github.com/hyperledger/aries-rfcs/blob/main/features/0454-present-proof-v2/README.md).
- [Aries RFC 0771 AnonCreds Attachments](https://github.com/hyperledger/aries-rfcs/blob/main/features/0771-anoncreds-attachments/README.md).
- [Aries RFC 0809 W3C Data Integrity Credential Attachment](https://github.com/hyperledger/aries-rfcs/blob/main/features/0809-w3c-data-integrity-credential-attachment/README.md).
- [Aries RFC 0884 IETF SD-JWT VC Credential Attachment](https://github.com/hyperledger/aries-rfcs/blob/main/features/0884-dc-sd-jwt-credential-attachment/README.md).
- [Aries RFC 0882 DCQL Presentation Attachment](https://github.com/hyperledger/aries-rfcs/blob/main/features/0882-dcql-presentation-attachment/README.md).
- [IETF SD-JWT VC](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-sd-jwt-vc-19) and [OpenID4VP 1.0](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html) (DCQL).
- [Verifiable Trust Flow Protocol 1.0](https://github.com/verana-labs/verana-spec/blob/main/v4/vt-flow-protocol/spec.md) (verana-spec v4).
