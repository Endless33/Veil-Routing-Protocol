# Veil Routing Protocol (VRP)

## Security and Integrity Validation Report

| Classification | Value |
|---|---|
| Document ID | VRP-ENG-2026-12-04 |
| Reporting period | December 2026 |
| Disclosure level | Public |
| Project | Veil Routing Protocol |
| Author | Vitalijus Riabovas |
| Status | Active security qualification |

---

## 1. Executive Summary

Veil Routing Protocol (VRP) continues to undergo security-oriented implementation development and controlled qualification.

The engineering programme evaluates protocol behaviour under invalid operations, lifecycle transitions, concurrent execution, transport changes, and selected recovery conditions.

Security qualification is treated as an integral part of protocol development rather than an independent post-development activity.

The fundamental architectural principle remains:

**SESSION ≠ TRANSPORT**

Restored connectivity must not be interpreted as restored trust, preserved authority, or verified logical session continuity.

Each property requires evidence within its own qualification scope.

---

## 2. Security Engineering Objectives

The VRP security qualification programme addresses the following architectural objectives:

- Logical session integrity.
- Authority integrity.
- Replay containment.
- Stale-state rejection.
- Invalid operation rejection.
- Lifecycle consistency.
- Canonical state preservation.
- Recovery consistency.
- Concurrency correctness.
- Fail-closed behaviour.
- Evidence integrity.

These objectives define the intended security qualification boundary.

Their inclusion in this report does not imply unrestricted verification under every possible operational or adversarial condition.

---

## 3. Recorded Security-Relevant Results

Selected internal qualification activities have produced the following results.

| Qualification category | Recorded outcome |
|---|---|
| Selected replay rejection | PASS within tested scope |
| Selected stale operation rejection | PASS within tested scope |
| Selected invalid operation rejection | PASS within tested scope |
| Selected authority acceptance and rejection | PASS within tested scope |
| Selected session lifecycle validation | PASS within tested scope |
| Controlled recovery consistency | PASS within tested scope |
| Selected core race detection | PASS |
| Selected runtime race detection | PASS |
| Selected evidence integrity verification | PASS within tested scope |

These results originate from internal engineering qualification.

They apply exclusively to their corresponding implementation revisions, test conditions, and verification boundaries.

No independent security certification is asserted.

---

## 4. Replay Containment

Replay containment remains a dedicated security qualification objective.

Selected internal experiments have demonstrated rejection of previously exercised replay conditions.

The recorded outcomes provide evidence of replay rejection within the corresponding experimental scopes.

Replay qualification remains distinct from:

- General authentication correctness.
- Complete authority integrity.
- Transport recovery.
- Logical session continuity.
- Unrestricted adversarial resilience.

Successful replay rejection in a controlled experiment does not establish universal replay resistance across all deployment configurations.

Additional integrated qualification remains necessary.

---

## 5. Authority Integrity

VRP treats authority integrity as a security property that must remain distinct from transport availability.

Selected internal qualification activities have demonstrated expected acceptance and rejection behaviour under exercised authority-related conditions.

The engineering programme evaluates whether invalid or outdated operations are prevented from producing unintended accepted outcomes.

Positive results support the tested behavioural properties.

They do not establish complete authority integrity under every possible concurrent, distributed, or recovery condition.

Confidential authority mechanisms are outside the public disclosure boundary.

---

## 6. State and Lifecycle Integrity

Selected implementation qualification activities have exercised lifecycle consistency and rejection of invalid state-related operations.

Recorded observations include:

- Expected acceptance of selected valid operations.
- Rejection of selected stale operations.
- Rejection of selected invalid operations.
- Consistency within exercised lifecycle transitions.
- Successful completion of selected recovery sequences.

These observations support the corresponding tested integrity properties.

They must not be interpreted as proof of unrestricted state consistency across arbitrary infrastructure failures or distributed execution conditions.

---

## 7. Security During Recovery

Recovery is evaluated as both a functional and a security-relevant property.

Successful runtime recovery must not automatically be interpreted as successful security recovery.

Selected controlled persistence and recovery experiments have demonstrated:

| Observed property | Recorded result |
|---|---|
| Recovery execution | PASS |
| Expected valid operation acceptance | PASS |
| Selected stale operation rejection | PASS |
| Tested recovery sequence completion | PASS |

These results support the exercised recovery conditions.

Complete security preservation across arbitrary transport interruption, abrupt process termination, infrastructure failure, and distributed recovery remains subject to further qualification.

---

## 8. Fail-Closed Engineering

Fail-closed behaviour remains a fundamental security engineering objective.

The intended qualification position is that invalid, ambiguous, or insufficiently verified conditions must not be treated as successful security outcomes.

Selected internal experiments have demonstrated expected rejection behaviour within their respective scopes.

Qualification also distinguishes between:

- Explicit rejection.
- Successful operation acceptance.
- Incomplete verification.
- Unavailable evidence.
- Unverified operational conditions.

An incomplete qualification result is not classified as a successful security result.

The absence of an observed failure does not independently establish security correctness.

---

## 9. Concurrency and Security Integrity

Concurrent execution introduces additional security qualification requirements.

Selected core and runtime implementation candidates have successfully completed race detection activities.

A dedicated internal runtime qualification suite recorded:

| Metric | Recorded value |
|---|---:|
| Passed tests | 22 |
| Failed tests | 0 |
| Skipped tests | 0 |

These counts describe the referenced runtime qualification suite.

They are not a count of independently verified security properties or adversarial scenarios.

Successful race detection and runtime testing provide supporting implementation evidence.

They do not establish universal concurrency safety, distributed consistency, or complete resistance to adversarial execution conditions.

---

## 10. Transport and Security Separation

Transport behaviour and security integrity are evaluated independently.

The following observations are insufficient by themselves to establish preserved security integrity:

- Restored network connectivity.
- Successful transport replacement.
- Continued process execution.
- Repeated session labels.
- Successful packet delivery.
- Successful application delivery.

Security-related claims require evidence appropriate to the specific property being evaluated.

Logical session preservation and authority integrity remain distinct from transport recovery.

---

## 11. Threat-Oriented Qualification Scope

The ongoing security qualification programme includes objectives associated with:

- Replay conditions.
- Invalid operation submission.
- Stale-state conditions.
- Concurrent execution.
- Transport instability.
- Recovery-related integrity.
- Malformed input handling.
- Resource pressure.
- Combined fault conditions.

These categories describe the intended breadth of qualification.

They do not constitute a claim that every corresponding threat scenario has been fully exercised or independently verified.

Detailed internal threat experiments, confidential test inputs, implementation-specific diagnostics, and proprietary defensive mechanisms are excluded from this public report.

---

## 12. Evidence Integrity

Internal qualification activities maintain engineering evidence associated with the corresponding verification scope.

Selected evidence packages have successfully completed cryptographic integrity verification.

Evidence integrity verification establishes consistency between the recorded artifacts and their corresponding integrity manifests.

It does not independently establish:

- Authenticity of every underlying observation.
- Completeness of the experimental scope.
- Correctness of every security assertion.
- Independence of the evidence producer.
- Production deployment readiness.

Evidence integrity, experimental validity, and independent verification remain separate qualification properties.

---

## 13. Security Qualification Boundaries

| Qualification property | Current evidence position |
|---|---|
| Selected replay rejection | Demonstrated within tested scope |
| Selected stale operation rejection | Demonstrated within tested scope |
| Selected invalid operation rejection | Demonstrated within tested scope |
| Selected authority-related behaviour | Demonstrated within tested scope |
| Selected recovery integrity | Demonstrated within tested scope |
| Selected concurrency verification | Demonstrated within tested scope |
| Complete native end-to-end security integrity | Qualification ongoing |
| Independent adversarial verification | Not established |
| Universal adversarial resilience | NOT PROVEN |
| Production security readiness | Not established |
| Independent security certification | Not claimed |

Qualification results remain associated with their respective tested implementation revisions.

Results are not automatically transferable to unqualified revisions, deployment environments, or experimental conditions.

---

## 14. Independent Security Evaluation

Independent black-box evaluation remains an active engineering objective.

The intended evaluation boundary enables assessment of declared security properties through observable behaviour without requiring disclosure of proprietary implementation mechanisms.

Independent evaluation readiness requires additional integrated qualification.

The existence of evaluation contracts, verification utilities, or evidence specifications does not independently establish a qualified live evaluation environment.

External evaluation readiness must be supported by its own evidence.

---

## 15. Protected Core Disclosure Policy

The following information remains outside the public disclosure boundary:

- Protected Core implementation.
- Proprietary security algorithms.
- Internal authority mechanisms.
- Confidential state-management logic.
- Internal replay protection mechanisms.
- Cryptographic implementation details.
- Confidential implementation interfaces.
- Private adversarial test inputs.
- Internal diagnostic traces.
- Credentials and infrastructure configurations.
- Information enabling reconstruction of proprietary mechanisms.

Public security reporting is restricted to approved architectural objectives, observable outcomes, aggregate qualification results, and documented limitations.

The objective is independently assessable behaviour without disclosure of confidential implementation knowledge.

---

## 16. Security Engineering Position

VRP security development continues through controlled implementation qualification and evidence-oriented verification.

Positive internal results demonstrate progress across selected security-relevant properties.

They do not replace complete integrated qualification, independent adversarial evaluation, or production security assessment.

Security claims remain bounded by the evidence supporting them.

No universal security, reliability, availability, or attack-resistance guarantee is asserted.

---

## 17. Conclusion

Recent engineering activities have produced positive results across selected replay, lifecycle, authority, recovery, concurrency, and evidence integrity qualification scopes.

The ongoing development programme aims to extend these results toward integrated and independently verifiable protocol behaviour.

VRP maintains a clear distinction between architectural objectives, experimentally demonstrated properties, and properties requiring further qualification.

**Security is established through evidence, not assumed from connectivity.**

---

**Veil Routing Protocol**

**SESSION ≠ TRANSPORT**

**Security. Integrity. Verifiable behaviour.**

Copyright © 2026 Vitalijus Riabovas.