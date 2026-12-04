# WICI
## World Identity Consensus Infrastructure
### Planetary Decentralized Identity Infrastructure

**Architecture Proposal — Version 1.3**  
**Designed and proposed by LAEV**

---

## 1. Overview

WICI (World Identity Consensus Infrastructure) is a proposed planetary infrastructure designed to support personal identity continuity, human evidence verification, cryptographic interoperability, and recognition across different jurisdictions, networks, entities, and institutions.

Its purpose is to establish a framework through which individuals can maintain independently operated personal identity nodes, preserve their cryptographic continuity, manage their evidence, and participate in a coordinated planetary infrastructure.

WICI is not simply a digital identity application, a centralized identity database, or a replacement for every existing identification system.

It is an infrastructure that connects independently operated personal nodes through a larger collective and planetary structure for communication, verification, consensus, jurisdictional consultation, and interoperability.

A fundamental distinction governs the architecture:

**Personal nodes belong to individuals. The 199 collective nodes are formed by groups of verified personal nodes. The planetary infrastructure coordinates these collective nodes through a broader functional structure.**

The 199 collective nodes are based on the existing planetary jurisdictional composition, represented by 199 country-level identification and jurisdictional contexts. However, they are not governments, institutions, or national identification authorities.

Each collective node is formed by multiple independently operated personal nodes whose associated personal identification credentials have been verified and certified under WICI's defined procedures.

These individual nodes work together and participate in the administration of their corresponding collective node.

WICI therefore introduces a hierarchy of coordination without making personal identity dependent on institutional ownership.

---

### 1.1 The Three Applications of the WICI Ecosystem

WICI is composed of three independent applications with distinct responsibilities, permissions, and interaction boundaries. Together, they form one decentralized electronic ecosystem. They must not be described as interchangeable modules or as three interfaces to a single application.

The three applications are:

#### Application 1 — WICI Personal Identity Client

The WICI Personal Identity Client is the individual's entry point into the WICI ecosystem.

Its responsibilities include:

- Creating and operating an individual's logical personal node.
- Managing personal cryptographic identity, keys, authorization, and continuity.
- Registering and managing personal identification credentials and their references.
- Collecting, organizing, and presenting the evidence required by WICI verification procedures.
- Supporting the verification, corroboration, and recognition of personal identification nodes.
- Recording verification outcomes, certifications, limitations, and node status.
- Determining whether a personal node satisfies the requirements to become eligible for participation in WICI Network.
- Showing the number and status of personal nodes that have successfully completed the required procedures and are eligible to access WICI Network.

Installing the client does not establish that a real human being has been verified. Creating a cryptographic node does not, by itself, prove that a unique human person controls it. The client must preserve the distinction between an unverified node, a node with incomplete evidence, a node under review, a verified and recognized node, and a node that is not accepted.

**Passing the applicable verification and recognition procedures in Application 1 is a prerequisite for a personal node to qualify for participation in Application 2.** Merely downloading, installing, or running the client does not grant network membership.

#### Application 2 — WICI Network

WICI Network is the planetary network and infrastructure application. It provides the operational environment and tools for the network of worldwide personal-identification-document nodes and their collective and planetary coordination structures.

Its scope includes:

- Communication between eligible personal nodes, collective nodes, and planetary infrastructure components.
- The 199 collective-node structure and its coordination procedures.
- Continental, intercontinental-section, and World Consensus processes.
- The Mother Node's program-code integrity and version-management functions.
- Node discovery, network status, authorization, and participation management.
- Defined verification, corroboration, interoperability, and jurisdictional communication services.
- Network tools and infrastructure services required by participating nodes.
- Handling requests for the generation and delivery of cryptographic proof payloads or scannable proof codes, under the applicable authorization and privacy rules.

**WICI Network participation is gated by Application 1.** A personal node must present a valid, verifiable recognition or eligibility result issued through the WICI Personal Identity Client procedures before it can be admitted to the corresponding network functions. Network admission must be auditable and must not be inferred merely from possession of an application binary or network address.

WICI Network coordinates the infrastructure; it does not become the owner of personal identities, personal private keys, or the original evidence held by individuals.

#### Application 3 — WICI ZKP Reader

The WICI ZKP Reader is the proof-request and proof-verification application intended for entities or people who need to verify specific information about an individual.

Its workflow is:

1. The requesting party uses the ZKP Reader to configure the exact attributes or claims it needs to verify.
2. The request is presented to the individual's WICI Personal Identity Client.
3. The individual reviews and authorizes the requested disclosure or proof operation, subject to the client's consent and policy controls.
4. The Personal Identity Client communicates with WICI Network to request the generation or delivery of the corresponding scannable proof code.
5. WICI Network coordinates the applicable proof-generation and delivery process using the authorized information and cryptographic protocols.
6. The resulting scannable code is presented to the ZKP Reader.
7. The reader scans the code and verifies the proof, its integrity, its scope, and any applicable validity or revocation information.
8. The reader returns only the verification result and the claims that the proof was designed to establish.

The reader must not receive unrestricted access to the individual's personal node or original identification documents merely because it requests a proof. The proof must disclose only what is necessary to satisfy the authorized request. A successful cryptographic proof establishes only the claims and conditions encoded in that proof; it does not automatically confer legal recognition or establish facts beyond its defined scope.

#### 1.2 Application Boundaries and Access Rules

The three applications have separate responsibilities:

| Application | Primary responsibility | Access condition |
|---|---|---|
| WICI Personal Identity Client | Personal identity, evidence, verification, and node recognition | Individual installation; verification status remains explicit |
| WICI Network | Planetary node network and infrastructure | Requires the applicable successful verification and recognition procedures from Application 1 |
| WICI ZKP Reader | Requesting and verifying selective cryptographic proofs | Used by authorized proof requesters; proof access is limited by the holder's authorization and protocol rules |

The principal interaction is:

**Personal Identity Client → WICI Network → Scannable ZKP → ZKP Reader.**

The proof request travels from the requesting party through the reader's configured requirements to the holder's client. The holder's client mediates authorization and requests the necessary proof operation from WICI Network. The resulting code is then scanned and verified by the reader.

This interaction must preserve three independent controls:

- **Identity and admission control:** Application 1 establishes the applicable recognition and eligibility status for participation in Application 2.
- **Network and infrastructure control:** Application 2 coordinates network services and proof delivery under its protocols.
- **Disclosure and verification control:** Application 3 specifies the requested claims and verifies the resulting proof, while the holder's client controls authorization.

The applications may exchange authenticated requests, responses, proof objects, status references, and protocol messages. Their separation must remain visible in the architecture, implementation, permissions, testing, and documentation.

## 2. Fundamental Identity Model

WICI distinguishes between six concepts that must not be treated as interchangeable.

### 2.1 Human Person

The actual individual whose existence and continuity are the subject of the identity system.

### 2.2 Personal Cryptographic Identity

The cryptographic continuity associated with an individual, including keys, signatures, authorization records, and verifiable historical references.

### 2.3 Personal Node

The independently operated logical node through which an individual manages and maintains their personal cryptographic identity, credentials, authorized devices, evidence, and interactions with WICI.

Each individual personal node has its own identity, authorization, and operational continuity.

### 2.4 Verified Personal Identification

The identification credentials and supporting evidence associated with an individual and verified through the applicable WICI procedures.

An identification document is evidence issued by an external authority. It is not the individual, does not own the individual's cryptographic identity, and is not itself a personal node.

A personal node can maintain references to multiple credentials and verification records without becoming dependent on a single document.

### 2.5 Collective Node

A higher-level logical node formed by a group of independently operated personal nodes whose associated personal identification credentials have been verified and certified.

The collective node coordinates the participation of its member personal nodes and operates through their defined administration and consensus procedures.

It is not a government, an institution, or an individual personal node.

It is a collective infrastructure component whose administration involves multiple individual personal nodes.

### 2.6 Legal and Institutional Recognition

The acceptance of an identity claim, credential, or proof by a particular institution or jurisdiction under its applicable rules.

Cryptographic verification does not automatically establish legal recognition.

These distinctions allow WICI to preserve personal identity continuity while separately recording the recognition status of credentials, collective participation, and external institutions.

### Fundamental identity and node relationship

**One person → One personal identity → One logical personal node → Multiple authorized devices.**

At the collective level:

**Multiple verified personal nodes → One collective node → Participation in the planetary infrastructure.**

The proposed model requires mechanisms for duplicate detection, conflicting claims, identity recovery, continuity, collective administration, and independent corroboration.

Cryptography alone cannot establish that one key belongs to exactly one human being.

---

## 3. Personal Identity Architecture

The personal node is the individual's independent operational representation within WICI.

It is responsible for managing:

- Personal cryptographic keys and signatures.
- Identity continuity and authorization.
- External credentials and identification references.
- Authorized devices and delegated administration.
- Human evidence and verification history.
- Secure communication with other nodes.
- Privacy-preserving proof generation.
- Recovery, backup, export, and migration.
- Records of interactions with external entities.
- Participation in collective nodes, when authorized.

The personal node must remain independently manageable by its holder.

An individual may use several authorized devices to access the same logical personal node. Losing or replacing a device must not automatically invalidate the person's identity.

The architecture must distinguish between:

- Identity holder.
- Personal node.
- Authorized device.
- Delegated administrator.
- Assisted operator.
- External attestor.
- Collective node participant.

An individual may receive assistance operating a node without transferring ownership of the personal identity.

The personal node must preserve evidence and historical verification records even when an external credential changes state, expires, or is revoked, subject to applicable privacy and data-retention requirements.

A personal node may participate in a collective node without surrendering its independent identity, keys, or operational continuity.

---

## 4. Core Design Principles

WICI is based on the following principles:

1. **Personal identity continuity:** an individual's cryptographic identity should not disappear because an external institution changes its recognition status.
2. **Individual independence:** personal nodes must not automatically belong to governments, companies, or other institutions.
3. **Collective participation:** independently operated and verified personal nodes can coordinate through collective nodes.
4. **Distributed administration:** collective nodes must be administered through multiple individual personal nodes under defined participation and decision rules.
5. **Functional interoperability:** independent nodes must communicate through defined protocols.
6. **Evidence-based verification:** identity claims must be supported by traceable evidence.
7. **Progressive human evidence:** verification must accumulate and adapt evidence over time.
8. **Privacy by design:** disclose only the information required for a particular verification.
9. **Cryptographic verifiability:** signatures, proofs, commitments, and records must be independently verifiable.
10. **Jurisdictional interoperability:** the infrastructure must support consultation of applicable jurisdictional rules without confusing those rules with personal identity.
11. **Recoverability:** identity continuity must survive device loss, key rotation, and migration through defined recovery procedures.
12. **Protocol transparency:** rules, versions, and verification outcomes must be traceable.
13. **Separation of responsibilities:** infrastructure components, participating nodes, AI agents, and external institutions must have clearly defined roles.

---

## 5. Planetary Architecture: 199 Collective Nodes

The WICI Planetary Infrastructure, which is the second application, adopts the existing planetary jurisdictional composition as the structural reference for organizing its collective nodes.

The current international system is organized through 199 country-level jurisdictions and corresponding identification contexts. These jurisdictions have their own legal frameworks and authorities responsible for issuing or recognizing personal identification credentials.

WICI uses this same planetary composition as the reference for its 199 collective nodes.

However, WICI does not reproduce the institutional ownership structure of the existing identification systems.

**The 199 WICI nodes are collective nodes formed by groups of independently operated personal nodes with verified and certified personal identification credentials.**

Each of the 199 collective nodes operates at a higher functional level than an individual personal node.

Multiple individual personal nodes participate in the formation, administration, and operation of their corresponding collective node.

### 5.1 The Three-Level Node Architecture

The proposed structure has three principal levels:

1. **Level 1 — Individual personal nodes:** independently operated identities, individual keys, authorized devices, evidence, and credentials.
2. **Level 2 — 199 collective nodes:** each collective node coordinates a group of verified and certified personal nodes.
3. **Level 3 — Planetary coordination:** World Consensus, Continental Consensus, and Intercontinental-section Consensus.

The levels represent functional coordination and participation relationships. They do not mean that upper levels own the personal identities or private keys of lower levels.

### 5.2 Individual Personal Nodes

Individual personal nodes are the foundation of the WICI identity architecture.

To participate in a collective node, an individual personal node must satisfy the applicable identity verification, credential verification, and participation requirements.

The node maintains its own:

- Cryptographic identity.
- Identity continuity.
- Verified identification references.
- Evidence history.
- Authorization records.
- Device management.
- Communication capabilities.

An individual personal node does not cease to be independent when it joins a collective node.

### 5.3 The 199 Collective Nodes

Each of the 199 collective nodes is formed by multiple verified and certified individual personal nodes.

The collective node provides a common operational structure through which its participating personal nodes can:

- Coordinate their participation.
- Maintain collective communication.
- Perform defined verification and corroboration functions.
- Participate in collective administration.
- Interact with the corresponding jurisdictional infrastructure.
- Communicate with other collective nodes.
- Participate in continental, intercontinental, and world-level coordination.

Each collective node has a higher functional responsibility than an individual personal node because it coordinates multiple individual participants.

Its operation must be based on explicitly defined rules for membership, administration, authorization, decision-making, and continuity.

### 5.4 Collective Administration

Each collective node is administered by several individual personal nodes participating in that collective structure.

This means that no single individual personal node should automatically become the exclusive administrator or owner of the collective node.

The administration model must define:

- How individual personal nodes become administrators.
- How collective administration roles are assigned.
- How decisions are proposed and approved.
- How quorum and participation thresholds work.
- How administrators are replaced or removed.
- How conflicts between administrators are handled.
- How collective continuity is preserved.
- How administration is audited.
- How a collective node recovers from compromised or unavailable administrators.

The precise consensus mechanism and administration thresholds remain subjects for technical specification.

### 5.5 Relationship with the 199 Jurisdictional Contexts

The 199 collective nodes follow the planetary reference composition of existing country-level identification and jurisdictional contexts.

This creates a functional relationship between each collective node and its corresponding jurisdictional environment.

However, the collective node is not the jurisdiction itself.

It is not owned by the government, identification authority, or institution operating within that jurisdiction.

Its participating personal nodes are independently operated and administer the collective node through WICI protocols.

The jurisdiction provides the external legal and institutional context with which the collective node interacts.

### 5.6 Verified Identification Credentials

The personal identification documents and credentials associated with participating individuals are used as external evidence during the verification and certification process.

The architecture must preserve the following distinctions:

- An identification document is not a personal node.
- A verified identification credential is not itself a collective node.
- An issuing institution is not automatically a WICI node.
- A jurisdiction is not automatically a WICI node.
- A personal node with verified identification credentials remains independently operated.
- A collective node is formed by multiple participating personal nodes, not by combining institutions.

The collective node represents the coordinated participation of verified individuals, not the institutional authorities that issued their credentials.

### 5.7 Participation and Assignment

The 199 collective nodes are intended to provide the jurisdictional organization of WICI's planetary infrastructure.

Individual personal nodes that satisfy the required verification and certification conditions may choose to participate.

The protocol must define how they are assigned to a collective node, how membership is recorded, and how participation is changed or terminated.

The architecture must also define how it handles:

- Individuals with multiple identification credentials.
- Individuals whose credentials are issued by different jurisdictions.
- Individuals without recognized nationality.
- Conflicting identification records.
- Changes in jurisdictional recognition.
- Individuals who do not wish to participate in a collective node.

The existence of 199 collective nodes does not mean that each node already has a completed membership group. Membership and operational readiness depend on the actual verified participating nodes.

---

## 6. Interaction with Jurisdictional Infrastructure

The collective nodes interact with the jurisdictional infrastructure corresponding to their respective planetary contexts.

Their function is to provide an independent point of communication and interoperability between verified participating individuals and external entities.

Through defined protocols, collective nodes may:

- Present verifiable identity evidence.
- Communicate with external institutions.
- Request credential verification.
- Consult applicable jurisdictional requirements.
- Receive institutional responses.
- Preserve records of interactions.
- Coordinate requests from their participating personal nodes.
- Communicate relevant verification results to other WICI components.

The participating nodes can therefore function as independent interlocutors for their holders when interacting with external entities and institutions.

They do not become government representatives, institutional agents, or owners of jurisdictional authority merely by participating in WICI.

External institutions retain responsibility for their own decisions and legal obligations.

The collective node facilitates the interaction. It does not automatically determine the legal outcome.

---

## 7. Continental and Intercontinental Structure

The 199 collective nodes participate in a broader planetary coordination structure.

The proposed functional levels include:

### 7.1 Collective Node Level

The 199 collective nodes coordinate their participating personal nodes and their interactions with the corresponding jurisdictional environments.

### 7.2 Continental Consensus

Continental consensus coordinates communication, corroboration, and defined infrastructure responsibilities between collective nodes within continental contexts.

### 7.3 Intercontinental-section Consensus

Intercontinental-section consensus coordinates interactions between defined intercontinental sections.

### 7.4 World Consensus

World Consensus coordinates the global infrastructure and its defined verification, corroboration, communication, and operational processes.

These levels establish a hierarchy of functional coordination.

They do not transfer ownership of personal identities or private keys to higher-level components.

The exact grouping, allocation, membership, quorum, and decision procedures must be formally specified.

---

## 8. The Mother Node and Program Integrity

The Mother Node is a program-code integrity and version-management component within the proposed planetary infrastructure.

Its responsibilities include:

- Receiving proposed program-code versions from authorized infrastructure participants.
- Verifying integrity, provenance, and compliance with defined technical requirements.
- Maintaining traceable records of proposals and validation.
- Certifying eligible versions for submission to the World Consensus process.
- Distributing approved versions through the defined infrastructure.
- Preserving version history and integrity references.

The Mother Node does not independently create planetary consensus or possess unrestricted authority over personal nodes or collective nodes.

It is not the owner of the WICI network, nor should it be interpreted as the exclusive origin of every proposal.

When an infrastructure participant proposes a new version, the proposal can be submitted for verification, certification, and the applicable consensus process.

The official version must follow the defined approval procedure.

The Mother Node's integrity role and the World Consensus decision process are separate responsibilities.

---

## 9. World Consensus and World Persons

World Consensus coordinates the planetary infrastructure's verification, corroboration, communication, and operational status processes.

Its general responsibilities include:

- Coordinating planetary verification protocols.
- Maintaining communication between functional layers.
- Corroborating relevant infrastructure states.
- Coordinating protocol version approval processes.
- Supporting interoperability between collective and personal nodes.
- Recording consensus outcomes and their provenance.
- Facilitating defined conflict-resolution procedures.

World Consensus does not automatically own personal identities, control personal keys, or govern the internal operation of independently managed personal nodes.

Its authority must be limited to explicitly defined protocol responsibilities.

### 9.1 World Persons

WICI also proposes a special framework called **World Persons**.

This framework addresses people who do not have recognized nationality or whose circumstances cannot be adequately represented by conventional national identification systems.

It also contemplates a proposed temporary-node framework for exceptional cases involving extraterrestrial persons, subject to applicable jurisdictional and protocol definitions.

For these cases, World Consensus may have specific responsibilities established by the relevant protocols.

The distinction between personhood, nationality, jurisdiction, and institutional recognition must remain explicit.

A lack of recognized nationality must not automatically be treated as a lack of human identity.

The World Persons framework must also define how individuals can establish personal identity continuity and participate in WICI when they cannot be assigned through conventional identification credentials.

---

## 10. WICI Applications

WICI is organized into three principal applications.

### 10.1 Application One — WICI Identity Client

The WICI Identity Client is the individual's first application and personal access point.

Its purpose is to create, import, access, and manage the individual's personal node.

Principal capabilities:

- Create or import a personal cryptographic identity.
- Initialize and manage the personal node.
- Manage cryptographic keys and signatures.
- Associate external credentials and identification references.
- Authorize and revoke devices.
- Manage backup and recovery.
- Preserve evidence and verification history.
- Generate cryptographic proofs.
- Communicate with other nodes.
- Export and migrate the personal node.
- Manage delegated administration and assisted operation.
- Request or manage participation in a collective node when eligible.

The proposed desktop client should support ordinary Linux user-level installation without requiring root or sudo privileges for normal use.

It should provide a graphical interface and a terminal-accessible execution method.

A mobile phone can operate as an authorized device or interface. It should not automatically become the sole operator or permanent location of the personal identity.

### 10.2 Application Two — WICI Planetary Infrastructure

The WICI Planetary Infrastructure is the second application.

It implements the 199 collective nodes and their relationship with the broader planetary functional structure.

Its purpose is to coordinate:

- Verified and certified personal nodes.
- Collective node membership and administration.
- Jurisdictional consultation.
- Communication between collective nodes.
- Continental and intercontinental coordination.
- World Consensus.
- Decentralized storage.
- Program integrity and version management.
- Interoperability with external institutions and entities.

This application is where individual personal nodes participate in the higher-level collective structure.

The 199 collective nodes are formed and administered by multiple individual personal nodes rather than by governments or identification institutions.

The infrastructure must preserve the distinction between:

- Individual personal nodes.
- Collective nodes.
- Verified identification credentials.
- Jurisdictions.
- External institutions.
- Planetary coordination components.

Access to particular operations may require accumulated evidence from the Identity Client and additional participation, consensus, or jurisdictional criteria.

Such access requirements must not be confused with universal legal recognition.

### 10.3 Application Three — WICI ZKP Reader

The WICI ZKP Reader is an independent proof-reading and verification application.

Its purpose is to evaluate zero-knowledge proofs and return a clear verification result.

Proposed outcomes:

- **VALID:** the proof satisfies the defined mathematical verification conditions.
- **INVALID:** the proof fails those conditions.
- **UNVERIFIABLE:** the proof cannot be evaluated with the available information, context, or verification parameters.

The reader must distinguish mathematical proof validity from the trustworthiness of the original evidence, issuer recognition, and legal acceptance.

A mathematically valid proof does not automatically establish that an underlying human claim is true.

---

## 11. WICI Human Evidence Protocol (WICI-HEP)

WICI-HEP is the proposed protocol for accumulating, evaluating, and corroborating evidence associated with human existence and personal continuity.

Its central principle is:

**Progressive, Adaptive and Cumulative Human Evidence.**

The protocol should begin with simple evidence challenges and gradually increase their difficulty, complexity, or personal uniqueness requirements as necessary.

It must not assume that a person can be reliably verified through a single test.

Evidence accumulates through different challenges, sessions, interactions, and corroboration mechanisms.

### 11.1 Progressive Evidence Levels

**Level 1 — Basic Tests**

Simple, short, and unpredictable interactions.

Examples include:

- Responding to a simple instruction.
- Completing a short sequence.
- Performing a basic operation through the personal node.
- Responding to a fresh challenge.

**Level 2 — Continuity Tests**

Different challenges across separate sessions.

Examples include:

- Responding to unique nonces.
- Completing challenges over multiple sessions.
- Demonstrating continuity of authorized node operation.
- Maintaining verifiable records across interactions.

**Level 3 — Combined Evidence Tests**

Combining different evidence categories.

Examples include:

- A challenge combined with a signed node operation.
- Independent device attestations.
- Cross-node corroboration.
- Verification of evidence provenance.

**Level 4 — Proof-of-Work and Capability Tests**

Defined tasks that require completing a protocol-specific activity.

These are not necessarily blockchain mining or computational proof-of-work. They are evidence challenges based on the ability to complete a defined operation.

**Level 5 — Personal Uniqueness Evidence**

A combination of accumulated history, continuity, node administration, independent attestations, cross-node interactions, and new contextual challenges.

This level must not rely on one biometric, device identifier, behavior pattern, or isolated test as definitive proof of uniqueness.

### 11.2 Adaptive Challenge Difficulty

The protocol should adapt its challenges according to the evidence already accumulated and the evidence still missing.

The system must identify:

- Which evidence categories have been completed.
- Which evidence remains insufficient.
- Which evidence requires independent corroboration.
- Whether new challenges are necessary.
- Whether a simpler or alternative challenge is appropriate.
- Whether the current evidence is sufficient for the requested operation.

The protocol should not request unnecessary challenges merely because time has passed.

Challenge difficulty and variety should be adapted to the context, risk, and evidence requirements.

### 11.3 AI Agent Responsibilities

The AI agent is a specialized assistance role within the verification system.

It may:

- Select the next permitted challenge category.
- Recommend variations within protocol-defined limits.
- Identify missing evidence.
- Review evidence categories and their recorded outcomes.
- Recommend additional tests.
- Adapt challenge difficulty and variety.
- Identify conflicting or inconclusive evidence for further review.

The AI agent must not be the source of cryptographic randomness or the sole authority declaring a person real or unique.

### 11.4 Protocol Code Responsibilities

The protocol code defines and enforces the deterministic rules.

It must:

- Define permitted challenge categories.
- Generate or securely obtain unpredictable challenges.
- Use unique nonces.
- Prevent replay of previously consumed challenges.
- Validate signatures and integrity.
- Check expiration and authorization.
- Apply deterministic evaluation rules.
- Record evidence states and provenance.
- Enforce the permitted challenge progression.

### 11.5 Evidence Verification Engine

The evidence verification engine evaluates the structure and provenance of submitted evidence.

It must:

- Validate evidence bundles.
- Verify signatures and references.
- Identify missing evidence.
- Detect conflicting or duplicated evidence.
- Distinguish independent corroboration from repeated copies of the same source.
- Return traceable, contextual results.

### 11.6 Evidence Categories

The proposed evidence categories include:

**A. Human Existence Evidence:** evidence obtained through permitted challenges and interactions.

**B. Personal Node Administration Evidence:** evidence that an individual can operate or authorize operations through their personal node. This is not equivalent to proof of human existence.

**C. Physical Capability and Accessibility Evidence:** evidence from permitted tasks that may involve physical interaction. The protocol must provide alternative challenges for individuals with disabilities or physical limitations.

**D. External and Third-Party Attestations:** signed statements from independent witnesses or entities. The record must specify what the witness actually observed. A signature proves that a signing key signed a statement; it does not independently prove the statement is true.

**E. Cross-Node Human Continuity:** evidence from interactions between independent nodes. The system must record what was actually observed and avoid claims that exceed the evidence.

### 11.7 Human Evidence Bundle

A proposed Human Evidence Bundle (HEB) contains:

- Challenge ID.
- Unique nonce.
- Evidence category.
- Challenge and protocol version.
- Evidence commitment or reference.
- Device or node signature.
- Witness signature, when applicable.
- Timestamp.
- Verification result.
- Evidence provenance.

The bundle must support independent verification and traceability without unnecessarily exposing sensitive personal information.

### 11.8 Contextual Evidence Outcomes

Evidence evaluation should produce contextual results such as:

- SUFFICIENT.
- INSUFFICIENT.
- INCONCLUSIVE.
- REQUIRES_ADDITIONAL_EVIDENCE.

A result of SUFFICIENT means that the evidence meets the requirements of a particular protocol context. It must not be presented as universal proof of identity, legal status, or uniqueness.

Mental health assessments or psychiatric judgments must not be used as a test of whether an individual is human.

An individual may be a real person and maintain a valid personal identity while requiring assistance operating their node.

---

## 12. External Devices and Third-Party Attestations

WICI may use external devices and independent attestations as additional sources of evidence.

Examples include:

- Authorized computers and mobile devices.
- Independent verification devices.
- External witnesses.
- Recognized attestation services.
- Other participating personal nodes.
- Collective nodes acting within their defined verification responsibilities.

The protocol must record the origin, scope, and limitations of every attestation.

Device ownership does not establish human uniqueness.

A device signature establishes control of a cryptographic key under the relevant conditions, not necessarily the physical identity of the person operating it.

Third-party attestations must remain independently traceable and must not be treated as unquestionable facts.

Collective nodes must not transform an attestation into an unquestionable truth merely because several members participate in its administration.

---

## 13. Evidence Continuity and Historical Records

WICI must preserve the history of evidence and verification events without confusing historical records with current recognition states.

For example, when an institution revokes an external credential:

- The credential's current state changes.
- The original issuance record remains historically traceable.
- Earlier verification events remain distinguishable from current verification.
- The personal node retains its cryptographic continuity.
- The individual can preserve the relevant evidence and records.
- The system records the revocation and its source.
- Relevant collective nodes can receive the updated status according to their authorization and privacy rules.

Historical preservation must comply with applicable privacy, data protection, and retention requirements.

The purpose is not to make every external credential permanently valid. It is to prevent a change in institutional recognition from silently erasing the history of what happened.

---

## 14. Anti-Bot and Sybil Resistance

WICI must distinguish between cryptographic identity creation and proof of a unique human individual.

Creating a key does not prove that a human exists behind it.

Establishing a P2P connection does not prove that a unique person operates the node.

The proposed anti-bot and Sybil-resistance approach combines:

- Progressive human evidence.
- Accumulated challenge history.
- Unique nonces and replay prevention.
- Independent attestations.
- Cross-node corroboration.
- Evidence provenance.
- Contextual verification requirements.
- Detection of duplicated or conflicting evidence.
- Collective administration and participation controls.

No single CAPTCHA, biometric, device identifier, behavior pattern, or cryptographic key should be treated as definitive proof of human uniqueness.

The system must account for synthetic media, replay attacks, stolen keys, colluding attestators, fabricated nodes, compromised infrastructure, and coordinated manipulation of collective participation.

Repeated copies of the same evidence source must not be counted as independent corroboration.

The collective node structure must also define how to detect and manage coordinated control by a small number of actors.

---

## 15. Privacy and Zero-Knowledge Proofs

WICI should support zero-knowledge proofs (ZKPs) to allow individuals to demonstrate specific claims without disclosing all underlying personal information.

Examples include proving that:

- A credential satisfies a defined condition.
- A required attribute is present.
- A specific authorization is valid.
- A proof meets a defined protocol requirement.
- A personal node satisfies a defined participation condition.

Proofs should be generated locally by the personal node whenever possible.

The system should disclose only what is necessary for the requested verification.

Privacy requirements include:

- Local protection of raw recordings and biometric information where possible.
- Minimal disclosure.
- Protected evidence references and commitments.
- Context-specific identifiers.
- Controlled access to sensitive records.
- Avoiding unnecessary publication of biometric hashes.
- Clear separation between proof validity and the truth of underlying claims.

A ZKP can prove a defined mathematical statement based on its inputs and assumptions. It does not independently establish trust in the original human evidence or the legal authority of an issuer.

---

## 16. Peer-to-Peer Communication

WICI should support decentralized communication between independent personal nodes and collective nodes.

P2P communication is intended to reduce unnecessary dependence on centralized intermediaries.

The communication infrastructure must support:

- Secure node discovery.
- Authenticated communication.
- Message integrity.
- Evidence exchange.
- Verification requests and responses.
- Cross-node corroboration.
- Collective node coordination.
- Resilience to temporary network interruptions.

Continental and intercontinental coordination must not require all personal communication to pass through a single centralized point.

The protocol must define routing, authentication, availability, synchronization, and failure-handling mechanisms.

---

## 17. Decentralized Storage

WICI proposes decentralized storage for evidence references, protocol records, integrity information, and other permitted data.

The storage architecture should support:

- Local storage.
- Distributed storage.
- Integrity verification.
- Content-addressed references where appropriate.
- Replication and recovery.
- Local fallback when external storage is unavailable.
- Evidence provenance and historical traceability.

Sensitive personal information should not be published merely because the infrastructure supports decentralized storage.

Storage design must distinguish between public integrity references, private evidence, encrypted records, and data that must remain under the individual's control.

Collective nodes may maintain authorized infrastructure records without acquiring unrestricted access to the personal data of their members.

---

## 18. UTXO Research and Evidence Lifecycle

UTXO-like mechanisms may be explored as a research direction for certain evidence lifecycle operations.

Potential applications include:

- One-time challenge consumption.
- Authorization references.
- State transitions.
- Replay prevention.
- Evidence lifecycle tracking.

This is an exploratory technical direction, not a requirement that all WICI identity operations must use a UTXO model.

The protocol must define the exact conditions under which an evidence reference is created, consumed, superseded, or invalidated.

A UTXO mechanism does not prove human existence or uniqueness by itself.

---

## 19. Security, Recovery and Migration

Personal identity continuity must survive ordinary operational failures.

WICI must define procedures for:

- Key rotation.
- Device loss.
- Device replacement.
- Backup and recovery.
- Authorized device revocation.
- Personal node migration.
- Delegated administration.
- Compromised credentials.
- Conflicting recovery claims.

Collective node continuity must also survive the loss, replacement, or compromise of individual administrators.

The architecture must define how collective administration is transferred or restored without automatically transferring ownership of the participating personal identities.

Recovery must not automatically transfer identity ownership to an external institution or service.

The individual must retain the ability to verify the continuity and integrity of their personal node after migration.

The system must also consider compromised infrastructure components, malicious software, stolen keys, manipulated timestamps, unauthorized evidence disclosure, and coordinated compromise of collective administrators.

---

## 20. Identity, Node, Credential, Device and Evidence States

WICI must maintain separate state models for different architectural elements.

### 20.1 Evidence States

- RECEIVED.
- PENDING.
- VERIFIED.
- UNVERIFIED.
- INCONCLUSIVE.
- REJECTED.
- SUPERSEDED.

### 20.2 Credential States

- ISSUED.
- ACTIVE.
- SUSPENDED.
- REVOKED.
- EXPIRED.
- SUPERSEDED.

### 20.3 Personal Node States

- INITIALIZED.
- ACTIVE.
- RECOVERY.
- MIGRATING.
- SUSPENDED.
- RETIRED.

### 20.4 Collective Node States

- FORMING.
- PENDING_VERIFICATION.
- ACTIVE.
- ADMINISTRATION_REVIEW.
- RECOVERY.
- SUSPENDED.
- RETIRED.

### 20.5 Device States

- AUTHORIZED.
- ACTIVE.
- SUSPENDED.
- REVOKED.
- REPLACED.

### 20.6 Identity Evaluation States

- UNVERIFIED.
- EVIDENCE_PENDING.
- EVIDENCE_INSUFFICIENT.
- EVIDENCE_INCONCLUSIVE.
- EVIDENCE_SUFFICIENT_FOR_CONTEXT.

These state models must not be conflated.

For example, revoking a credential must not automatically retire a personal node. Replacing a device must not automatically invalidate a personal identity. Removing an administrator must not automatically dissolve the collective node.

---

## 21. Governance, Consensus and Protocol Integrity

WICI requires explicit technical specifications for its collective administration and consensus responsibilities.

The following elements must be formally defined:

### Personal Node Participation

- Identity verification.
- Credential verification.
- Participation requirements.
- Authorization and membership.
- Voluntary entry and exit.
- Conflicting identification claims.

### Collective Node Administration

- Administrator eligibility.
- Number and distribution of administrators.
- Collective decision procedures.
- Quorum and approval thresholds.
- Administrator replacement.
- Conflict resolution.
- Recovery and continuity.
- Auditability.

### Planetary Coordination

- Allocation of the 199 collective nodes.
- Continental and intercontinental groupings.
- World Consensus membership and eligibility.
- Proposal and version-validation procedures.
- Quorum and approval thresholds.
- Conflict resolution.
- Failure and recovery conditions.
- Jurisdictional consultation procedures.
- Limits of authority for each functional component.

The Mother Node's code-integrity responsibilities must remain distinct from World Consensus.

World Consensus must not acquire unrestricted control over independently operated personal nodes or collective nodes.

The planetary hierarchy coordinates the infrastructure; it does not establish institutional ownership of personal identities.

External institutions retain their own legal responsibilities and decision-making processes. WICI provides interoperability and verifiable communication, not automatic institutional authority.

---

## 22. Verification and Validation Requirements

The architecture must be tested through reproducible scenarios.

Proposed validation scenarios include:

1. Create a personal node without claiming that key creation alone proves a human identity.
2. Complete progressive human evidence challenges.
3. Demonstrate evidence accumulation across multiple sessions.
4. Verify independent attestations and their provenance.
5. Detect repeated or conflicting evidence.
6. Demonstrate that a person can use multiple authorized devices.
7. Revoke a device without invalidating the personal identity.
8. Simulate external credential revocation while preserving historical records.
9. Generate and independently verify a zero-knowledge proof.
10. Demonstrate communication between independent personal nodes.
11. Demonstrate the formation of a collective node from multiple verified personal nodes.
12. Demonstrate that multiple individual personal nodes can administer a collective node.
13. Demonstrate that no single administrator automatically owns or controls the collective node.
14. Demonstrate interaction between a collective node and its corresponding jurisdictional infrastructure.
15. Demonstrate that the collective node is not owned by the jurisdiction or its institutions.
16. Demonstrate communication between different collective nodes.
17. Demonstrate continental, intercontinental, and world-level coordination.
18. Test collective node recovery after administrator loss or compromise.
19. Test code proposal, integrity verification, consensus approval, and version distribution.
20. Test exceptional World Persons scenarios.

A successful test must demonstrate the defined behavior, preserve the distinction between evidence and recognition, and produce verifiable records.

---

## 23. Development Roadmap

The proposed development sequence is:

### Phase 1 — Personal Identity Foundation

- Define the personal identity data model.
- Implement cryptographic identity creation and management.
- Define personal node lifecycle.
- Implement device authorization.
- Implement backup and recovery foundations.

### Phase 2 — Human Evidence Protocol

- Define challenge categories.
- Implement progressive evidence accumulation.
- Implement unique nonces and replay prevention.
- Define Human Evidence Bundles.
- Implement evidence verification and contextual outcomes.

### Phase 3 — Independent Node Communication

- Implement node-to-node communication.
- Define authentication and message integrity.
- Implement evidence exchange.
- Establish initial corroboration procedures.

### Phase 4 — Collective Node Architecture

- Define the 199 collective node structure.
- Formalize the relationship between individual personal nodes and collective nodes.
- Define identity verification and certification requirements.
- Define collective node formation and membership.
- Establish multi-node administration.
- Define quorum, authorization, and continuity procedures.
- Implement communication between collective nodes.

### Phase 5 — Planetary Functional Infrastructure

- Formalize jurisdictional reference contexts.
- Define continental and intercontinental groupings.
- Implement jurisdictional consultation.
- Develop World Consensus mechanisms.
- Specify Mother Node responsibilities and program integrity.
- Establish interaction procedures with external institutions.

### Phase 6 — Independent Proof Verification

- Develop the WICI ZKP Reader.
- Define proof formats and verification parameters.
- Test proof generation and independent verification.
- Separate mathematical validity from external recognition.

### Phase 7 — Interoperability and Validation

- Integrate the three applications.
- Test interactions with external entities.
- Validate recovery, migration, and credential lifecycle.
- Conduct security and privacy testing.
- Publish reproducible validation scenarios.

---

## 24. Technical Status and Scope

WICI is an architectural proposal under development.

The existence of this specification does not mean that every component has already been implemented, tested, or formally validated.

The following areas require further technical specification:

- The exact topology and allocation of the 199 collective nodes.
- The individual personal node verification and certification process.
- The relationship between identification credentials and personal nodes.
- The admission and assignment of personal nodes to collective nodes.
- The collective administration and decision-making mechanism.
- The number and eligibility of administrators for each collective node.
- The relationship between collective nodes and their corresponding jurisdictional contexts.
- The exact responsibilities and limits of the Mother Node.
- World, continental, and intercontinental consensus mechanisms.
- Quorum, eligibility, and conflict-resolution rules.
- Human uniqueness evaluation and its limitations.
- Recovery and continuity procedures.
- Cryptographic proof formats and interoperability standards.
- Storage, communication, and security protocols.

The proposal distinguishes between architectural principles, intended behavior, research directions, and implementation requirements.

These distinctions must remain visible throughout development.

---

## 25. Long-Term Direction

WICI proposes a planetary infrastructure in which individuals maintain their own personal identity continuity and can participate in a larger decentralized structure through verified collective nodes.

Its architecture connects three operational levels:

**Individual level:** personal nodes maintain the cryptographic identity, evidence, credentials, and independent operation of each individual.

**Collective level:** the 199 collective nodes coordinate groups of verified and certified personal nodes. Each collective node is administered by several individual personal nodes and interacts with its corresponding jurisdictional environment.

**Planetary level:** continental, intercontinental, and world-level coordination enables communication, consensus, interoperability, program integrity, and verification across the collective network.

The jurisdictional structure provides the external framework for interaction. The collective nodes provide organized participation. Individual personal nodes preserve the individual's identity and independence.

External institutions continue to make their own recognition decisions under their applicable rules.

The central objective is to establish a planetary infrastructure in which verified individuals can coordinate and interact with the world through independent personal nodes, without making their identity ownership dependent on institutional control.

**The individual maintains the personal identity. The personal node operates its continuity. Multiple verified personal nodes administer their collective node. The 199 collective nodes form the jurisdictional reference layer of the planetary network. The planetary infrastructure coordinates their interoperability. External institutions make their own recognition decisions under their applicable rules.**

---

## 26. Authorship and Design Attribution

**WICI — World Identity Consensus Infrastructure**  
**Designed and proposed by LAEV.**

This document describes the architectural proposal, design principles, individual and collective node structures, planetary functional organization, and intended direction of WICI.

The proposal is subject to technical specification, implementation, independent verification, and future versioning.

**Architecture Proposal — Version 1.3**


---

## 27. Traceability, Travel History, and the Planetary Identification Context

WICI recognizes that planetary travel already produces traceability outside WICI. Passports, visas, border procedures, transportation records, and the actions of external institutions can create records of a person's movement or eligibility to enter a jurisdiction.

WICI must understand this existing reality without reproducing it in a more invasive form.

**WICI's traceability must not exceed the traceability already produced by the existing planetary travel and identification infrastructure. Its design should seek to be less invasive wherever technically and legally possible.**

The existence of a personal node or participation in one of the 199 collective nodes must not automatically create a public travel log or a network-wide location history.

WICI distinguishes between:

- People who remain within their current jurisdiction and do not regularly travel internationally.
- People who can and do travel between jurisdictions using passports, visas, permits, or other recognized credentials.
- People who voluntarily publish travel evidence, such as travel creators and YouTubers.
- People who choose not to disclose their collective-node membership or the jurisdictions they have visited.

### 27.1 Selective Disclosure of Collective-Node Membership

A personal node may be able to prove, when required, that its holder participates in the WICI planetary structure or satisfies a defined condition related to one of the 199 collective nodes.

The holder should be able to choose among disclosures permitted by the relevant protocol, for example:

- Prove participation in the 199-node structure without naming the specific collective node.
- Prove a specific collective-node relationship when it is required and the holder authorizes disclosure.
- Decline to publish or voluntarily disclose the node to which the personal node belongs.
- Avoid revealing the list of collective nodes visited or contacted unless the holder chooses to share that evidence or an applicable external procedure requires a defined disclosure.

A proof of participation must not automatically reveal a complete travel history.

### 27.2 Private, Verifiable, and Public History

WICI must separate different history layers:

1. **Private personal history:** records retained under the holder's control.
2. **Verifiable history:** selected records or proofs that can be validated by an authorized recipient.
3. **Shared history:** records intentionally disclosed to selected people, nodes, or entities.
4. **Public history:** records deliberately published by the holder.

A travel event must not become public merely because it was verified, used in a procedure, or communicated between nodes.

The personal node should support selective sharing, audience selection, revocation of future access where technically possible, and clear indications of what cannot be recalled after public publication.

### 27.3 Travel Creator and Personal Web Pages

A person who voluntarily wants to publish a travel history—for example, a YouTuber traveling between jurisdictions—may use a personal webpage associated with their personal node.

A proposed internal namespace could include examples such as:

- `youtuber.wici`
- `personal-node.wici`
- A page associated with a specific personal node or collective-node context.

These are architectural examples, not a claim that the `.wici` domain or public WICI web hosting is currently operational.

The holder may publish selected travel evidence, videos, dates, proof references, or descriptions. The page must be controlled by the holder's personal node and must not automatically publish all node-to-node communications, passport data, visa details, or location history.

A webpage associated with a jurisdictional or collective-node context does not mean that the jurisdiction owns the personal node or the person's published content.

### 27.4 External Recognition and Travel

WICI does not replace passports, visas, immigration permits, or the legal decisions of external institutions.

A person traveling with a passport remains subject to the applicable external jurisdictions and institutions. WICI may support verification, continuity, document preparation, and communication where the relevant institution accepts or integrates those functions.

The 199 collective nodes must not be presented as granting border entry, immigration status, or legal permission by themselves.

---

## 28. Credential Loss, Theft, and Continuity of Personal Identity

WICI must support the holder when official identification documents are lost, stolen, damaged, or temporarily unavailable.

Examples include the loss or theft of:

- Passport.
- National identity card.
- Visa or residence document.
- Driver's license.
- Bank cards or other associated documents.

The personal node should preserve the holder's cryptographic continuity and the verifiable references to previously issued credentials, even when the physical documents are unavailable.

The personal node may record:

- The holder's signed preliminary declaration.
- The approximate time and location of the incident.
- The list of affected documents and items.
- References to credentials previously verified by their issuing institutions.
- Relevant evidence supplied by the holder.
- The external authorities and institutions contacted.
- The current state of each credential, when an issuer or authorized source confirms it.
- The procedure followed to report the incident and replace the documents.

A WICI declaration is a preliminary record made through WICI. It is **not automatically a police report, a formal complaint, an official passport cancellation, or an institutional determination**.

WICI must clearly show the difference between:

- DECLARED_BY_HOLDER.
- RECEIVED_BY_WICI.
- PREPARED_FOR_EXTERNAL_FILING.
- SUBMITTED_TO_EXTERNAL_AUTHORITY.
- OFFICIALLY_RECEIVED, only after evidence of receipt is obtained.
- UNDER_EXTERNAL_REVIEW.
- RESOLVED, only when the relevant external process provides a supported outcome.

WICI must not change an event to OFFICIALLY_RECEIVED merely because a PDF was generated or a message was sent.

---

## 29. WICI Jurisdictional Procedure Report

WICI proposes a personal-node tool:

**Generate Jurisdictional Procedure Report**

The tool allows a holder to request a report for a particular procedure in a specific jurisdiction, based on the event or request recorded through their personal node.

Examples include:

- Reporting theft, robbery, loss, or damage.
- Requesting replacement of an identification credential.
- Preparing an immigration or administrative application.
- Requesting a permit or authorization.
- Preparing a complaint or petition.
- Booking an appointment with an institution, where a supported booking channel exists.
- Preparing for a procedure within the holder's jurisdiction of birth, residence, or current presence.

The report should reduce the need for the holder to begin researching unfamiliar procedures from zero, especially when the holder is under stress, is unfamiliar with the local language, or has lost the documents normally used to identify themselves.

### 29.1 Report Inputs

The report-generation protocol should identify, as applicable:

- The personal node that initiated the request.
- The event or application recorded by the holder.
- The jurisdiction where the procedure must take place.
- The relevant institution or authority.
- The holder's preferred language.
- The type of procedure requested.
- The credential references available to the personal node.
- Whether the report is for preparation, appointment scheduling, or an already initiated external process.

Only information necessary for the requested report should be sent to the procedure agent or other nodes. Sensitive source documents should remain under the holder's control unless disclosure is required and authorized.

### 29.2 Required Report Contents

A WICI Procedure Report should contain:

1. Report identifier and generation date/time.
2. Jurisdiction and institution involved.
3. Description of the procedure and its purpose.
4. A preliminary event or application statement based on the holder's declaration.
5. A checklist of information and documents to prepare.
6. The recommended steps, in order.
7. Official contacts, addresses, telephone numbers, opening hours, and appointment channels when verified.
8. Direct links to official forms, instructions, and institutional sources.
9. Language support or a translated draft, clearly identified as a translation.
10. The expected public-facing procedure, based on current official instructions.
11. Points the holder should confirm with the institution.
12. A source register, last-verification time, and information-confidence status.
13. A clear distinction between WICI-generated material and documents officially received or issued by an external authority.

The report may be exported as a PDF for printing or presenting to an institution. The PDF must state that it was generated by WICI and must not imitate an official government form, receipt, or certification unless the relevant authority has formally authorized that use.

### 29.3 Procedure Agent and Node Responsibilities

A specialized WICI procedure agent may:

- Retrieve applicable procedure information from authorized sources.
- Identify the jurisdiction and institution relevant to the request.
- Prepare a draft statement or application using the holder's supplied facts.
- Organize supporting evidence and credential references.
- Produce a step-by-step checklist.
- Identify contacts and supported appointment channels.
- Explain what the holder should expect during the official process.
- Flag missing information and uncertainties.
- Generate a report in the holder's preferred language.

The agent prepares and explains the procedure. It does not become the institution, file an official complaint without a supported and authorized integration, or decide the legal merits of the case.

The corresponding collective node may assist with jurisdictional information and communication within its defined role. The personal node remains the holder's point of control.

### 29.4 Source Quality and Updates

Procedure information must be prioritized in this order:

1. Current official laws, regulations, institutional instructions, and official service pages.
2. Official contact directories and official forms.
3. Other reliable sources, clearly labeled as supplementary.

Each important procedural claim should be linked to its source and, where possible, its publication or verification date.

If sources conflict, the report must show the conflict rather than silently selecting an answer. If a contact, form, or requirement cannot be verified, it must be labeled **UNVERIFIED — CONFIRM WITH THE INSTITUTION**.

The report should not guarantee that a public office will act in a particular way. It should explain the published procedure and the expected steps while preserving the institution's actual legal authority.

---

## 30. Expected Official Procedure and Procedural Deviation Record

A WICI Procedure Report should explain what the holder can reasonably expect from the public-facing procedure in the relevant jurisdiction.

This section should be based on official, current sources and distinguish:

- Published institutional procedure.
- Applicable legal requirements, when verified.
- Recommended preparation by WICI.
- Expected service steps.
- Matters that remain subject to the official's or institution's assessment.

The purpose is to help the holder recognize when the process appears inconsistent with the published procedure—for example, when an office states that a document is mandatory even though the official source says it is not required for that specific filing.

WICI must not automatically declare that an official acted unlawfully or unconstitutionally based only on the holder's account or an AI-generated comparison.

When a possible deviation is reported, WICI may create a **Procedural Deviation Record** containing:

- The relevant report and procedure version.
- The official source describing the expected process.
- The holder's account of what occurred.
- The date, time, office, and available reference number.
- The exact statement or action reported, where the holder can provide it.
- Supporting documents or witness evidence, if voluntarily supplied.
- The difference between the published procedure and the reported event.
- Suggested clarification, escalation, or service-complaint channels.

The record must label the holder's account as a report, not an independently established fact. It should allow corrections, additional evidence, and the institution's response to be attached.

WICI's role is to preserve evidence, explain the published procedure, and help the holder identify appropriate next steps—not to replace judicial review or automatically adjudicate public servants.

---

## 31. Example WICI Procedure Report: Korean Traveler Robbed in Costa Rica

This example demonstrates the intended workflow under the hypothetical assumption that the 199 collective nodes, personal nodes, procedure agents, and communication protocols are fully operational.

**This is a design scenario, not a claim that the WICI planetary network or the example node identifiers are currently deployed.** The institutional information below is based on official public sources referenced at the end of this section and must be rechecked by a live implementation before each report is issued.

### 31.1 Scenario

A Korean national is traveling in Costa Rica and is robbed in San Ramón, Alajuela. The wallet and travel pouch contain the person's Korean passport, national identification document, bank cards, and other personal documents.

The person still has access to their personal WICI node through an authorized device or recovery method.

The person opens their personal node and selects:

**Generate Jurisdictional Procedure Report → Theft of identification documents → Costa Rica → San Ramón.**

The holder submits a preliminary declaration describing the incident. WICI records the declaration as holder-supplied information and does not mark it as an official police complaint.

### 31.2 Simulated Node Coordination

For this example only, the following functional labels are used:

- Personal node: `WICI-PN-CASE-001`.
- Costa Rica collective node: `WICI-CR-COLLECTIVE-EXAMPLE`.
- Korea collective node: `WICI-KR-COLLECTIVE-EXAMPLE`.
- Jurisdictional procedure agent: `WICI-JURISDICTIONAL-PROCEDURE-AGENT`.

These are illustrative identifiers, not real WICI node addresses, public keys, phone numbers, or currently available services.

The personal node sends the minimum necessary request to the procedure agent. The Costa Rica collective node supplies or verifies jurisdiction-specific procedural references. The Korea collective node may assist with Korean-language support and consular references. The personal node receives the generated report and controls what is shared with the authorities.

### 31.3 Immediate Safety and Preparation

The report begins with the following guidance:

1. If the person is in immediate danger or requires emergency assistance, contact Costa Rica's emergency service at **9-1-1**. Do not wait for WICI.
2. Contact the bank or card issuer to block stolen bank cards.
3. Record the approximate time, location, sequence of events, and description of the stolen items while the memory is fresh.
4. Preserve any available evidence, such as transaction alerts, photographs, messages, or witness contact details.
5. Use the WICI report as a preparation document and proceed to the relevant official authority.

### 31.4 Costa Rica — Official Police Reporting

The report explains that the OIJ's published FAQ states that a foreign person may report a crime regardless of immigration status, that an identification document or lawyer is not required to file, and that the procedure is free.

The OIJ states that formal complaints are received in person at its offices. Its published information describes service at the San José complaint office and regional delegations 24 hours a day, every day of the year. The person may report at an OIJ office and the institution can route the case internally.

For a robbery, the report directs the person to report the criminal incident, rather than treating it only as a simple lost-passport event.

The report may include the following verified contact reference for the OIJ San Ramón office, subject to live confirmation before use:

- Telephone: **+506 2456-9055 / +506 2456-9056**.
- Location reference: San Ramón Judicial Courts building, San Ramón center, Alajuela.

If the contact details cannot be confirmed by the live directory, the report must instead provide the official OIJ central telephone or official office directory and label the local contact as requiring confirmation.

The report should explain that the holder can present the WICI-generated statement as an aid to remembering and organizing the facts. The public authority determines how the statement is received and formalized.

The report must also warn that the OIJ online pre-report system described in its official instructions requires Costa Rican digital signature for the listed online categories. WICI must not assume that a foreign traveler can use that system without meeting its requirements.

### 31.5 Korean Consular Support

The report provides the official Korean Embassy in Costa Rica contact reference:

- Embassy telephone: **+506 2588-0852** (the official directory also lists additional main-line extensions).
- Korean Consular Safety Call Center, 24 hours: **+82-2-3210-0404**.
- Embassy address: 400 meters north and 200 meters west of Restaurante Rostipollos, Urbanización Trejos Montealegre, San Rafael de Escazú, San José, Costa Rica.
- Official website: https://www.mofa.go.kr/cr-es/index.do

The report advises the traveler to contact the Embassy or consular safety center for current instructions regarding the stolen Korean passport, identity verification, replacement or emergency travel documentation, and any required appointment.

WICI must not invent a replacement passport checklist, fee, processing time, or guarantee that a particular temporary document will be issued. The Embassy confirms the current requirements and decides the applicable consular procedure.

### 31.6 Expected Public-Facing Procedure

Based on the OIJ's published guidance, the report tells the traveler to expect the following general process:

1. The traveler explains the incident and provides the information they remember.
2. The receiving office records or formalizes the report under its procedure.
3. The absence of the stolen passport or national ID should not, according to the OIJ's published FAQ, by itself prevent the person from filing a complaint.
4. The traveler asks for any receipt, case number, or reference that the authority issues.
5. The OIJ assigns the report for the relevant follow-up and provides information about the process under its procedures.
6. The traveler may later provide additional information or evidence through the appropriate office.

This is a guide to the published procedure, not a guarantee of every operational detail or a substitute for the authority's current instructions.

### 31.7 WICI Report Output

The generated PDF may contain:

- WICI report identifier and status.
- Holder's preliminary declaration.
- List of stolen credentials and property.
- Credential references previously verified by issuing institutions.
- Incident timeline and evidence checklist.
- OIJ reporting steps and official contacts.
- Korean Embassy and consular safety contacts.
- A Korean-language summary and Spanish presentation draft.
- The expected official process.
- A checklist for recording the official receipt or reference.
- A source register and verification timestamp.
- A clear notice: **WICI-prepared document — not an official police complaint or government-issued document.**

After the traveler visits the OIJ, the personal node may attach the official receipt or case reference, if provided. WICI then updates the event from PREPARED_FOR_EXTERNAL_FILING to the appropriate state supported by that evidence.

### 31.8 If the Reported Procedure Deviates

If the traveler reports that an office refused to receive the complaint solely because the passport was stolen, the WICI report should:

1. Display the OIJ official FAQ stating that an identification document is not required to file.
2. Ask the holder to record the office, date, time, and the reason given, without prompting them to make unsupported accusations.
3. Prepare a clarification request or a procedural deviation record.
4. Provide official service-complaint or escalation channels if the holder wishes to use them.
5. Preserve the authority's response if one is received.

WICI should identify a discrepancy between the reported interaction and the published procedure. It must not automatically label the official's conduct unconstitutional or unlawful without competent review.

### 31.9 Official Source References for This Example

- OIJ FAQ, including who may report, identification requirements, and formal complaint process: https://sitiooij.poder-judicial.go.cr/index.php/menu-ayuda/faq
- OIJ complaint procedure: https://sitiooij.poder-judicial.go.cr/index.php/menu-apertura/participacion/alfabetizacion-ciudadana/proceso-denuncia
- OIJ online pre-report instructions: https://sitiooij.poder-judicial.go.cr/index.php/menu-apertura/participacion/alfabetizacion-ciudadana/como-realizar-un-pre-reporte-en-linea
- OIJ passport loss or disappearance service (for loss without a crime; not a substitute for reporting a robbery): https://sitiooij.poder-judicial.go.cr/index.php/component/phocadownload/category/385-servicios-a-personas?download=7755%3Areporte-de-perdida-o-extravio-pasaporte
- Korean Embassy in Costa Rica: https://www.mofa.go.kr/cr-es/index.do
- Korean Embassy contact and 24-hour consular safety center: https://www.mofa.go.kr/cr-ko/brd/m_6614/index.do?textMode=N

The report-generation system must verify contact information, source availability, and jurisdictional requirements at the time of each actual request. The example does not establish that any WICI node or external institution has already integrated with WICI.

---

## 32. Appointment Scheduling, Applications, and Requests Through WICI

Where an institution provides a supported digital channel or authorized integration, WICI may help the holder:

- Identify the correct application or permit.
- Prepare forms and supporting documentation.
- Translate or organize required information.
- Request an appointment.
- Submit an application when the institution's system and the holder's authorization permit it.
- Preserve the confirmation, appointment date, reference number, and subsequent response.

WICI must distinguish between:

- A prepared application.
- An appointment request drafted by WICI.
- An appointment request actually submitted.
- An appointment confirmed by the institution.
- An application officially received.
- A permit or credential officially issued.

The system must not claim that an appointment or application has been completed unless it receives a verifiable confirmation from the institution or its authorized channel.

---

## 33. Privacy and Traceability Validation Requirements

The following scenarios should be added to WICI's validation roadmap:

1. Prove participation in the 199-node structure without disclosing the specific collective node, where the protocol supports such a proof.
2. Demonstrate that a holder can choose not to publish their collective-node membership.
3. Demonstrate that verified travel events remain private by default.
4. Publish selected travel records through a holder-controlled personal webpage.
5. Demonstrate that publication of one travel event does not reveal all other travel or node communications.
6. Demonstrate that a personal node can record a stolen passport while preserving its own cryptographic continuity.
7. Generate a jurisdictional procedure report from a holder-supplied preliminary declaration.
8. Include official sources, contact verification, requirements, and a timestamp in the report.
9. Generate a printable PDF that clearly distinguishes WICI material from official documents.
10. Demonstrate language support without altering the holder's declared facts.
11. Compare the published official procedure with a holder-reported interaction.
12. Create a procedural deviation record without automatically adjudicating misconduct.
13. Attach evidence of an official filing and update the event state only when the evidence supports it.
14. Demonstrate appointment preparation and distinguish a request from a confirmed appointment.
15. Verify that procedure reports and travel records do not create a more invasive traceability system than the existing planetary passport and visa infrastructure.

---

## 34. Updated Long-Term Direction

WICI's long-term direction includes not only identity continuity and planetary interoperability, but also practical assistance during ordinary and exceptional interactions with jurisdictions.

The personal node should enable an individual to maintain evidence, credentials, and identity continuity while choosing what to disclose. The 199 collective nodes should provide jurisdictional coordination and procedural knowledge without automatically exposing a person's membership or travel history.

When a holder voluntarily travels and publishes their experience, WICI may support a personal webpage and verifiable evidence. When the holder experiences theft, loss, or an administrative problem, WICI may prepare a jurisdiction-specific procedure report, organize the facts, provide verified contacts, explain the published process, and help the person approach the relevant institution with less uncertainty.

The holder remains in control of the personal node and the information shared. External institutions retain their legal responsibilities and decisions. WICI provides continuity, preparation, interoperability, and evidence-based procedural guidance.

**WICI must recognize that planetary traceability already exists outside its infrastructure. Its purpose is not to increase that traceability, but to provide a more privacy-preserving, holder-controlled, and practical way to maintain continuity and interact with the world.**

---

## 35. Version 1.3 Change Summary

Version 1.3 extends the Architecture Proposal with:

- A privacy-limited traceability and travel-history model.
- Selective disclosure of collective-node membership.
- Separation of private, verifiable, shared, and public history.
- Holder-controlled personal webpages, including proposed `.wici` examples.
- Credential loss and theft continuity.
- A WICI Jurisdictional Procedure Report tool.
- Source quality, freshness, and report-state requirements.
- Expected official procedure and procedural deviation records.
- A Korean traveler robbed in Costa Rica example.
- Procedure preparation, appointment, and application support.
- New validation scenarios for privacy, traceability, and jurisdictional reports.

**Architecture Proposal — Version 1.3**
