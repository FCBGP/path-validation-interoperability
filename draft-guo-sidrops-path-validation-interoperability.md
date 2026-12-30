---
title: "Path Validation Interoperability in BGP"
category: info

docname: draft-guo-sidrops-path-validation-interoperability-latest
submissiontype: IETF # also: "independent", "editorial", "IAB", or "IRTF"

number:
date:
consensus: true
v: 3

workgroup: "SIDR Operations"


venue:
  # group: "SIDR Operations"
  # type: "Working Group"
  # mail: "sidrops@ietf.org"
  # arch: "https://mailarchive.ietf.org/arch/browse/sidrops/"
  github: "FCBGP/path-validation-interoperability"
  latest: "https://FCBGP.github.io/path-validation-interoperability/draft-guo-sidrops-path-validation-interoperability.html"

author:
  -
      fullname: Ke Xu
      org: Tsinghua University
      city: Beijing
      country: China
      email: xuke@tsinghua.edu.cn
  -
      fullname: Xiaoliang Wang
      org: Tsinghua University
      city: Beijing
      country: China
      email: wangxiaoliang0623@foxmail.com
  -
      name: Yangfei Guo
      org: Zhongguancun Laboratory
      city: Beijing
      country: China
      email: guoyangfei@zgclab.edu.cn

normative:

informative:
  RFC4271: # A Border Gateway Protocol 4 (BGP-4)
  RFC6793: # Vohra, Q. and E. Chen, "BGP Support for Four-Octet Autonomous System (AS) Number Space
  RFC6811: # Mohapatra, P., Scudder, J., Ward, D., Bush, R., and R. Austein, "BGP Prefix Origin Validation
  RFC7606: # Revised Error Handling for BGP UPDATE Messages
  RFC7947: # Internet Exchange BGP Route Server
  RFC8205: # BGPsec Protocol Specification
  RFC8481: # Clarifications to BGP Origin Validation Based on Resource Public Key Infrastructure (RPKI)
  RFC8893: # Resource Public Key Infrastructure (RPKI) Origin Validation for BGP Export
  RFC9234: # Route Leak Prevention and Detection Using Roles in UPDATE and OPEN Messages
  RFC9774: # Deprecation of AS_SET and AS_CONFED_SET in BGP
  RFC10102: # Guidance to Avoid Carrying Resource Public Key Infrastructure (RPKI) Validation States in BGP Path Attributes
  I-D.ietf-sidrops-8210bis: # The Resource Public Key Infrastructure (RPKI) to Router Protocol, Version 2
  I-D.ietf-sidrops-aspa-verification: # BGP AS_PATH Validation Based on Autonomous System Provider Authorization (ASPA) Objects
  I-D.sriram-sidrops-asra-verification: # Autonomous System Relationship Authorization (ASRA) as an Extension to ASPA for Enhanced AS Path Verification
  I-D.flechier-sidrops-pava: # PAVA: BGP AS_PATH Validation by Querying ASes about Their Relationships
  I-D.fu-sidrops-rpki-common-diagnostic-interface: # A Common Diagnostic Interface for RPKI Object Validation


--- abstract

Multiple Border Gateway Protocol (BGP) path security mechanisms have
been specified or proposed, including Resource Public Key
Infrastructure (RPKI) Route Origin Validation (ROV), Autonomous System
Provider Authorization (ASPA), Only to Customer (OTC) using BGP
Roles, BGPsec, Autonomous System Relationship Authorization (ASRA),
and Path Validation by querying ASes (PAVA). While each mechanism
defines its own verification logic and intended security properties,
implementations must often operate on shared BGP UPDATE inputs,
session contexts, and RPKI-to-Router (RTR) data feeds, and may
evaluate several mechanisms concurrently.

This document analyzes interoperability issues in BGP path validation
from the perspective of the BGP speaker. It introduces a three-layer
interoperability model covering input and context normalization,
validation semantics and execution ordering, and result semantics and
local handling. It classifies concrete conditions under which
different implementations can produce inconsistent validation
outcomes or divergent route-handling behavior for the same routing
information, distinguishes intentional design differences from
specification or implementation ambiguities, and outlines
conformance-testing considerations. This document does not modify
existing validation algorithms, define new BGP path attributes, or
prescribe operator routing policies.



--- middle

# Introduction {#intro}


Securing the Border Gateway Protocol (BGP) {{RFC4271}} against origin
hijacks, route leaks, and AS_PATH manipulation has led to a suite of
complementary validation mechanisms. In operational deployments, a
single BGP speaker may simultaneously perform RPKI-based Route Origin
Validation (ROV), BGP Role and Only to Customer (OTC) route leak
checks, and Autonomous System Provider Authorization (ASPA) AS_PATH
validation, while also anticipating deployment or evaluation of
BGPsec, Autonomous System Relationship Authorization (ASRA), or
alternative path-validation proposals.

Individual compliance with each specification does not automatically
guarantee interoperable behavior across implementations or consistent
security outcomes when mechanisms coexist. Three concrete realities
motivate a cross-mechanism interoperability framework:

1.  Cross-specification interface friction: New validation procedures
    interact with existing BGP rules that evolved independently. For
    example, {{RFC9774}} formally deprecated AS_SET and AS_CONFED_SET
    and requires treating affected UPDATE messages as withdrawn,
    creating potential tension with ASPA procedures that classify
    AS_PATHs containing such segments as Invalid and discuss
    retention in Adj-RIB-In. Similarly, {{RFC8481}} had to clarify
    {{RFC6811}} because early ROV implementations diverged over which
    routes receive a validation state and how missing validation data
    is distinguished from Not Found.

2.  Shared inputs with non-uniform execution semantics: BGP speakers
    consume shared inputs -- reconstructed AS_PATH attributes,
    peering relationship metadata, and RPKI-to-Router (RTR) cache
    feeds -- before invoking distinct verification procedures.
    Differences in input normalization, session-context derivation,
    or RTR transaction atomicity can cause two compliant-looking
    implementations to reach different outcomes for identical BGP
    messages and RPKI datasets.

3.  Absence of a router-side interoperability taxonomy: Recent work
    such as {{I-D.fu-sidrops-rpki-common-diagnostic-interface}}
    addresses common diagnostics and interoperability at the Relying
    Party (RP) layer for RPKI object validation. However, an
    equivalent analytical framework for BGP-speaker-side path
    validation semantics and cross-mechanism state interpretation
    remains lacking.

This document addresses the following central question:

      Under what conditions can different BGP path validation
      implementations produce inconsistent security validation outcomes
      for the same routing information?

To answer this question systematically, this document defines a
three-layer interoperability model, catalogs root causes of
divergent behavior, presents reproducible interoperability scenarios,
and outlines a structure for conformance and cross-implementation
testing. It is intended as an Informational framework to support
clarifications to individual specifications, future diagnostic and
monitoring work, and operator testing efforts.


# Conventions and Definitions

{::boilerplate bcp14-tagged}

## Terms

The following terms are used in this document:

{: vspace="0"}

Input Normalization:
: The set of preprocessing operations applied to
a received BGP UPDATE message, local session metadata, and
validated RPKI data prior to executing a path validation
algorithm.

Peering Relationship Context:
: The locally determined inter-AS
relationship (for example, Customer, Provider, Peer, Route Server
(RS), RS-Client, Complex, or Mutual Transit) associated with an
eBGP session or route, used to select applicable validation rules
and procedures.

Validation Outcome:
: The result state produced by executing a
specific path validation mechanism on a route (for example, Valid,
Invalid, or Unknown in ASPA; Valid, Invalid, or Not Found in
ROV).

Execution Status:
: An operational indicator describing whether a
validation mechanism ran on a route, as distinct from a Validation
Outcome produced by the algorithm (for example, Not Evaluated,
Not Applicable, or Validation Data Unavailable).

Interoperability Divergence:
:An observable difference between two
implementations in Validation Outcome, Execution Status, or
protocol-mandated route error handling when given identical BGP
messages, peering relationships, and synchronized RPKI inputs.

Policy Divergence:
: An intentional difference in route preference,
filtering, or acceptance resulting from local operator policy
configuration rather than specification ambiguity or
implementation error.

The abbreviations ROV, ASPA, ASRA, OTC, RTR, RP, and RS retain
their meanings in the referenced documents.




#  Background and Scope

Because the maturity and deployment status of BGP path validation
mechanisms vary considerably, this document partitions its scope into
two tiers so that empirical interoperability testing is not conflated
with forward-looking semantic analysis.

## Primary Scope: Standardized and Near-Final Mechanisms

The primary scope encompasses mechanisms that are published RFCs or
nearing publication with active BGP speaker implementations:

- RPKI Route Origin Validation (ROV), as specified in {{RFC6811}},
  clarified by {{RFC8481}}, and extended to BGP export by {{RFC8893}}.

- ASPA-based AS_PATH validation, as specified in
  {{I-D.ietf-sidrops-aspa-verification}}, together with RPKI-to-Router
  Protocol Version 2 (RTRv2) transport in
  {{I-D.ietf-sidrops-8210bis}}.

- BGP Roles and the Only to Customer (OTC) attribute, as specified
  in {{RFC9234}}.

- BGPsec cryptographic path validation, as specified in {{RFC8205}}.

## Extended Scope: Emerging Proposals

The extended scope examines how newer proposals interact semantically
with the primary-scope mechanisms, even where widespread production
implementations do not yet exist:

- Autonomous System Relationship Authorization (ASRA), as proposed
  in {{I-D.sriram-sidrops-asra-verification}}.

- Path Validation by querying ASes (PAVA), as proposed in
  {{I-D.flechier-sidrops-pava}}.

Observations regarding extended-scope proposals focus on interface
assumptions, state semantics, and fallback behavior rather than
implementation compliance.

## Non-Goals and Relationship to Other Work

This document explicitly does not:

- Define a new BGP path validation algorithm or modify existing
  validation algorithms.

- Propose carrying RPKI or path validation states across eBGP
  sessions in BGP path attributes, consistent with the guidance in
  {{RFC10102}} (BCP 250).

- Prescribe global routing policies (for example, mandating whether
  operators drop or deprioritize Invalid or Unknown routes).

- Specify Relying Party object validation or diagnostic interfaces
  for RPKI repositories, which are addressed separately (for
  example, in {{I-D.fu-sidrops-rpki-common-diagnostic-interface}}).

# BGP Path Validation Interoperability Model

To compare implementations and mechanisms without conflating distinct
stages of BGP route processing, path validation behavior is decomposed
into three sequential layers:

~~~~
      +-------------------------------------------------------------+
      | Layer 3: Result Semantics and Local Handling                |
      |   - Outcome vs. Execution Status                            |
      |   - Error handling vs. local policy                         |
      |   - Adj-RIB-In retention, re-evaluation, telemetry exposure |
      +-------------------------------------------------------------+
                                     ^
                                     |
      +-------------------------------------------------------------+
      | Layer 2: Validation Semantics and Execution Ordering        |
      |   - Pre-validation checks (e.g., RFC 9774, loop detection)  |
      |   - Mechanism-specific algorithms (ROV, ASPA, OTC, ...)     |
      |   - Concurrent execution and precedence boundaries          |
      +-------------------------------------------------------------+
                                     ^
                                     |
      +-------------------------------------------------------------+
      | Layer 1: Input and Context Normalization                    |
      |   - AS_PATH / AS4_PATH reconstruction & path compression    |
      |   - Peering Relationship Context & AFI/SAFI applicability   |
      |   - RTR cache snapshot, transaction atomicity, AS 0 merging |
      +-------------------------------------------------------------+
~~~~
{: #fig-model title="BGP path validation interoperability model"}

## Layer 1: Input and Context Normalization

Before any validation logic executes, a BGP speaker constructs the
effective inputs:

- Path inputs: Reconstruction of the effective AS_PATH from two- and
  four-octet encodings per {{RFC6793}}, inspection of path segment
  types, detection of empty or malformed paths, handling of
  consecutive duplicate ASNs (AS prepending), and first-hop neighbor
  AS verification (including exemptions for transparent IXP Route
  Servers {{RFC7947}}).

- Context inputs: Determination of the applicable Address Family
  Identifier / Subsequent Address Family Identifier (AFI/SAFI),
  session-level or prefix-level Peering Relationship Context, and
  whether BGP Roles {{RFC9234}} are configured locally, negotiated via
  OPEN capabilities, or omitted.

- Authorization data inputs: Ingestion of validated payloads from
  one or more RTR caches {{I-D.ietf-sidrops-8210bis}}, including the
  handling of multiple overlapping ASPA records, AS 0 semantics, and
  transaction boundaries across cache updates.

Any divergence at Layer 1 propagates directly into Layer 2, even when
two implementations execute identical validation algorithms.

## Layer 2: Validation Semantics and Execution Ordering

Layer 2 defines which checks execute, in what order, and under what
trust assumptions:

- Ordering between BGP syntax/error handling (for example,
  treat-as-withdraw per {{RFC7606}} and {{RFC9774}}) and path validation
  procedures.

- Mechanism-specific evaluation rules (for example, ROV
  longest-match/covering semantics, ASPA upstream vs. downstream
  selection, ASRA Algorithm A vs. Algorithm B, OTC ingress/egress
  checks, or BGPsec signature verification).

- Interaction boundaries when multiple mechanisms run on the same
  route -- for instance, whether an OTC route-leak drop terminates
  processing before ASPA evaluation is recorded, or whether ASPA
  evaluates a route whose ROV state is Invalid or Not Found.

## Layer 3: Result Semantics and Local Handling

Layer 3 governs how outputs are represented, retained, exposed, and
handed to BGP policy and decision processes:

- Separation of algorithmic Validation Outcomes from Execution
  Statuses (such as missing context or unavailable cache data).

- Retention of evaluated and non-evaluated routes in Adj-RIB-In to
  permit re-evaluation upon RTR updates or peering-context changes,
  consistent with the lessons reflected in {{RFC8481}} and
  {{I-D.ietf-sidrops-aspa-verification}}.

- Interface boundaries with local import/export policy, BGP
  best-path selection, and local operational telemetry (for example,
  CLI, YANG models, or BMP monitoring), noting that validation
  states are not propagated across eBGP in path attributes
  {{RFC10102}}.

#  Sources of Interoperability Issues

Across the three layers above, interoperability divergences generally
originate from five distinct root causes.

## Input Normalization and Pre-Validation Divergences

Implementations can disagree on whether malformed, deprecated, or
unusual AS_PATH structures are rejected during BGP UPDATE parsing
(Layer 1 / pre-validation) or passed into validation algorithms to
produce an Invalid outcome. They can also differ in whether
AS_PATH / AS4_PATH reconstruction occurs before validation and
whether prepended ASNs are compressed prior to applying length-based
or adjacency-based checks.

## Peering Context and Protocol Applicability Gaps

Several mechanisms depend on inter-AS relationship metadata that is
not uniformly expressible in BGP signaling. {{RFC9234}} prohibits
configuring BGP Roles on Complex sessions, and AFI/SAFI-specific
relationships can differ over a single eBGP session. Moreover,
implementations vary in how they distinguish a locally configured
Role from an OPEN-negotiated Role (for example, in non-strict mode
during incremental deployment), how they resolve conflicts between a
negotiated Role and local policy overrides, and how they handle
sessions lacking explicit relationship configuration.

## Data Synchronization and Transaction Boundaries

Even when connected to identical RPKI caches, BGP speakers can
observe transient or persistent inconsistencies depending on how they
process RTRv2 Serial Query and Reset Query updates, apply PDU deltas
relative to End of Data boundaries {{I-D.ietf-sidrops-8210bis}},
handle multiple caches with diverging views, or merge multiple ASPA
records (including AS 0) for the same Customer AS.

## Algorithmic Variants and Partial-Deployment Semantics

Where a specification permits optional algorithmic variants or
fallback behaviors, two compliant implementations can legitimately
yield different results. Examples include selecting ASRA Algorithm A
versus Algorithm B {{I-D.sriram-sidrops-asra-verification}}, applying
Downstream fallback on uncategorized Complex sessions in ASPA
{{I-D.ietf-sidrops-aspa-verification}}, or handling incomplete
deployment where unattested ASes produce Unknown outcomes rather
than Invalid outcomes.

## Cross-Mechanism Ordering and State Conflation

Different mechanisms define superficially similar labels with
fundamentally different meanings. Conflating those labels -- or
collapsing multiple mechanism outputs into a single undifferentiated
"RPKI valid/invalid" indicator -- obscures whether a route passed
origin validation, failed route-leak detection, or was never
evaluated at all. Similarly, terminating processing early on one
check (such as OTC) without recording whether other checks ran can
cause monitoring and conformance tools to report inconsistent states.

#  Path Validation Interoperability Scenarios

This section presents six concrete, reproducible scenarios (S1-S6)
mapping directly to the taxonomy in Section 5. Each scenario notes
the layer involved, the mechanism interaction, and the observable
divergence to test.

## S1: Deprecated AS_SET and AS_CONFED_SET Handling

- Layer / Root Cause: Layer 1-2 / Input normalization vs. algorithm
  ordering (Section 5.1).

- Condition: An eBGP UPDATE carries an AS_PATH containing an AS_SET
  or AS_CONFED_SET segment.

- Interoperability Question: {{RFC9774}} requires receivers to apply
  treat-as-withdraw per {{RFC7606}}, removing the route before path
  selection and typically leaving no retained route state for
  ASPA evaluation. By contrast,
  {{I-D.ietf-sidrops-aspa-verification}} specifies ASPA Invalid
  outcomes for paths containing AS_SET or AS_CONFED_SET and
  discusses retaining Invalid routes in Adj-RIB-In. Implementations
  may diverge in whether the route is withdrawn silently, logged as
  an RFC 9774 error, or retained and exposed as ASPA Invalid.

## S2: AS_PATH Reconstruction, Prepending, and Transparent RS

- Layer / Root Cause: Layer 1 / Input normalization (Section 5.1).

- Condition: Sub-cases include (a) mixed 2-octet/4-octet speakers
  requiring AS_PATH/AS4_PATH reconciliation {{RFC6793}}; (b) repeated
  consecutive ASNs (AS prepending); and (c) routes received from a
  transparent IXP Route Server {{RFC7947}} where the leftmost ASN does
  not equal the eBGP neighbor ASN.

- Interoperability Question: Both ASPA and ASRA operate on
  compressed AS_PATHs without duplicate consecutive ASNs, whereas
  BGPsec {{RFC8205}} encodes repetition counts in pCount under
  cryptographic signature. Implementations must not treat BGPsec
  pCount handling as interchangeable with ASPA/ASRA compression.
  Likewise, if a transparent RS session is misclassified as an
  ordinary Peer or Provider rather than an RS-Client exemption,
  first-hop ASN checks yield Invalid instead of proceeding with
  validation.

## S3: Session Context, Complex Relationships, and OTC

- Layer / Root Cause: Layer 1-2 / Context and applicability gaps
  (Section 5.2).

- Condition: An eBGP session carries (a) a Complex peering
  relationship where prefixes have mixed Customer/Peer/Provider
  semantics; (b) a Mutual Transit relationship; (c) divergent
  relationships across IPv4 Unicast and IPv6 Unicast; or (d) a
  locally configured BGP Role where the peer does not send a
  matching RFC 9234 OPEN capability (non-strict mode).

- Interoperability Question: On Complex sessions, {{RFC9234}} forbids
  BGP Role configuration (disabling OTC), and
  {{I-D.sriram-sidrops-asra-verification}} forbids publishing the
  provider relationship in ASRA customer/peer sets. Different
  implementations can disagree on whether to apply per-prefix
  classification, silently fall back to Downstream validation,
  treat non-strict locally configured Role as valid context for
  ASPA, or skip validation entirely. In contrast, prefix-aware
  schemes such as {{I-D.flechier-sidrops-pava}} aim to disambiguate
  per-prefix relationships dynamically.

## S4: Non-Transactional RTR Updates and AS 0 Merging

- Layer / Root Cause: Layer 1 / Data synchronization (Section 5.3).

- Condition: An RTRv2 server delivers updates replacing one provider
  set with another for a Customer AS, or delivers multiple ASPA
  records for the same Customer AS where one record includes AS 0.

- Interoperability Question: As noted in Section 12 of
  {{I-D.ietf-sidrops-8210bis}}, implementations that apply incremental
  PDUs before End of Data processing completes can transiently
  produce Invalid or Unknown outcomes for valid paths. Similarly,
  implementations that overwrite rather than take the union of
  multiple provider lists (or misinterpret AS 0 precedence) will
  persistently disagree with compliant implementations.

## S5: Divergent Algorithmic Options and Partial Deployment

- Layer / Root Cause: Layer 2 / Algorithmic variants and partial
  deployment (Section 5.4).

- Condition: A route traverses one or more unattested ASes, or an
  AS publishes conflicting ASPA/ASRA assertions during relationship
  updates or malicious manipulation.

- Interoperability Question: Under
  {{I-D.sriram-sidrops-asra-verification}}, Algorithm A and Algorithm
  B can yield opposite outcomes (Valid/Unknown vs. Invalid) on
  identical inputs when a downstream AS advertises an ASPA listing
  the upstream AS as its provider. Separately, in partial ASPA
  deployment, shorter Unknown paths can defeat longer Valid paths
  under standard {{RFC4271}} best-path selection unless local policy
  expressly distinguishes them. Testing must separate expected
  algorithmic-option differences from unintended defects.

## S6: Conflating Validation States with Route Eligibility

- Layer / Root Cause: Layer 3 / State conflation and execution
  ordering (Section 5.5).

- Condition: A route is simultaneously ROV Valid, OTC compliant,
  and ASPA Invalid -- or alternatively, ASPA could not execute due
  to missing peering context or unavailable RTR data.

- Interoperability Question: Implementations differ if they collapse
  distinct mechanism outputs into one field, map missing RTR data or
  missing peering context to ASPA Unknown or ROV Not Found (contrary
  to the principle clarified in {{RFC8481}}), or apply policy checks
  such as "not equal to Invalid" in ways that silently treat
  Not Evaluated routes identically to Valid routes. In addition,
  if OTC drops a leaked route before ASPA runs, monitoring exports
  must not misreport the route as ASPA Valid.

#  Validation Result Semantics

Cross-mechanism interoperability requires preserving each mechanism's
distinct semantic meaning rather than forcing incompatible states
into a single enum. Table 1 summarizes how common Validation
Outcomes and Execution Statuses relate across the mechanisms in
scope.

~~~~
+-------------+-----------+--------------+-----------+--------------+
| Mechanism   | Positive  | Negative     | Inconcl.  | Not Run /    |
|             | Outcome   | Outcome      | Outcome   | Unavailable  |
+-------------+-----------+--------------+-----------+--------------+
| ROV         | Valid     | Invalid      | Not Found | Data Unavail |
| (RFC 6811/  | (covered, | (covered,    | (no       | / Not Eval   |
| 8481/8893)  | matching) | mismatching) | covering) | (no cache /  |
|             |           |              |           | unapplied)   |
+-------------+-----------+--------------+-----------+--------------+
| ASPA        | Valid     | Invalid      | Unknown   | Data Unavail |
| (-34)       |           |              | (missing  | / Not Eval / |
|             |           |              | ASPA)     | Not Appl.\*  |
+-------------+-----------+--------------+-----------+--------------+
| OTC         | Compliant | Leak         | N/A       | Not Appl.    |
| (RFC 9234)  | (no leak) | (discard)    |           | (no Role /   |
|             |           |              |           | Complex)     |
+-------------+-----------+--------------+-----------+--------------+
| BGPsec      | Valid     | Invalid      | N/A\*\*   | Not Appl.    |
| (RFC 8205)  | (sig OK)  | (sig fail)   |           | (unsigned    |
|             |           |              |           | BGP-4 route) |
+-------------+-----------+--------------+-----------+--------------+
| ASRA (-05)  | Valid     | Invalid      | Unknown   | Data Unavail |
| (Extended)  | (Alg A/B) | (fake link   | (inherits | / Not Eval   |
|             |           | / ASPA fail) | ASPA)     |              |
+-------------+-----------+--------------+-----------+--------------+
| PAVA (-02)  | Valid     | Invalid      | Unknown / | Query Fail / |
| (Extended)  |           |              | Unverif.  | Timeout      |
+-------------+-----------+--------------+-----------+--------------+
~~~~
{: #fig-validation-result-semantic title="BGP path validation result semantics"}

- ASPA applies specifically to IPv4/IPv6 Unicast eBGP routes.
  \*\* BGPsec defines cryptographic validation on BGPsec_PATH; fallback
  to unsigned BGP-4 updates is handled outside BGPsec validation
  itself.

Three semantic invariants follow from {{fig-validation-result-semantic}}:

1.  ROV Not Found is not equivalent to ASPA Unknown. The former
    states that no covering ROA exists for the prefix; the latter
    states that insufficient ASPA attestations exist to prove the
    AS_PATH free of leaks or invalid transitions.

2.  Unknown and Not Found are algorithmic outcomes, whereas
    Data Unavailable, Not Applicable, and Not Evaluated are Execution
    Statuses. Conflating them breaks operational diagnosis and
    obscures misconfiguration or cache outages.

3.  In multi-mechanism deployments, a positive outcome from one
    mechanism (for example, ROV Valid) never overrides or erases a
    negative outcome from another (for example, ASPA Invalid or OTC
    leak detection).

4.  Conformance and Testing Considerations

Because this document is Informational, it does not mandate a
normative test suite. However, cross-implementation testing is the
most reliable way to detect the divergences cataloged in Section 6
and feed precise clarifications back into individual specifications.

## Minimal Reproducible Test Case Structure

Each interoperability test vector should specify five immutable input
elements and the expected Layer 1-3 outputs per mechanism:

- test_id: Stable identifier referencing the scenario class (for
  example, S1-as-set-01 or S4-as0-union-02).

- bgp_update: Prefix, AFI/SAFI, wire-encoded AS_PATH (and AS4_PATH
  when applicable), optional OTC attribute, and optional BGPsec_PATH
  or peer capabilities.

- session_context: Local AS, neighbor AS, local Role / negotiated
  RFC 9234 Role (including strict vs. non-strict flag), transparent
  RS indicator, and Complex or per-prefix classification if any.

- auth_data_snapshot: Complete RPKI cache state (ROA VRPs, ASPA
  VAPs including AS 0 entries, router keys, or ASRA test records),
  plus ordered RTRv2 PDU sequences for S4 transactional tests.

- expected_results: Per-mechanism tuple of (pre_validation_action,
  validation_outcome, execution_status, adj_rib_in_retained), noting
  where specifications intentionally permit more than one outcome.

## Recommended Interoperability Matrix Dimensions

Test campaigns evaluating two or more BGP implementations should
explicitly record:

- Implementation name, version, and supported specification revision
  (for example, ASPA draft revision and RTR protocol version).

- Selected algorithmic options (for example, ASRA Algorithm A vs. B;
  ASPA Complex fallback mode).

- Whether test divergences arise from Layer 1 normalization, Layer 2
  algorithm selection/ordering, Layer 3 state reporting, or
  intentional Policy Divergence.

## Distinguishing Conformance Defects from Policy Choices

Before classifying an observed difference as an interoperability
defect, evaluators should confirm that (a) identical Layer 1 inputs
and synchronized Layer 1 cache snapshots were presented; (b) the
comparison evaluates the same mechanism rather than mixing distinct
columns or rows of Table 1; and (c) the difference is not solely
caused by operator-configurable policy (such as local-preference
tuning or route dropping) executed after Validation Outcomes are
assigned.

#  Security Considerations

Interoperability divergences in BGP path validation directly affect
routing security posture. If an implementation silently maps missing
peering context or an incomplete RTR dataset to a permissive state,
route leaks or forged-path hijacks may bypass configured defenses.
Conversely, inconsistent handling of deprecated segments, AS 0
merging, or non-transactional cache updates can cause false-positive
Invalid outcomes and unnecessary loss of reachability.

Conflating distinct mechanism states (such as treating ROV Valid as
superseding ASPA Invalid, or exposing an unevaluated route as Valid)
creates blind spots in both automated policy and operational
monitoring. At the same time, attempting to harmonize states by
carrying validation outcomes in inter-domain BGP path attributes
introduces spoofing and propagation risks, which {{RFC10102}} advises
against.

This document introduces no new protocol mechanisms, cryptographic
primitives, or attack surfaces. Its security value lies in helping
implementers, testers, and operators identify where divergent
interpretations across existing specifications can weaken intended
guarantees.

# IANA Considerations

This document has no IANA actions.


--- back

# Acknowledgments

{:numbered="false"}

TODO acknowledge.
