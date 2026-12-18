---
title: Proof of Concept
abstract: |
  Demonstration of a system for integrating CVMs and remote attestation into a Kubernetes-based TRE
authors:
  - name: Jim Madge
    orcid: 0000-0001-6044-164X
license: CC-BY-4.0
keywords:
    - confidential computing
    - trusted execution environments
abbreviations:
  IAC: Infrastructure as Code
---

(sec-poc-introduction)=
## Kubernetes-based TREs

[Kubernetes](https://kubernetes.io/) is an open source system for managing container-based applications.
It sets out a specification for declaring groups of containers, their network connections, data mounts, host access permissions and so on.
Particularly well suited to cloud applications, Kubernetes scaling of applications and controlled rollout (and rollback) of updates.

Many TRE builders are using Kubernetes as a platform to develop individual TRE components or large parts of their TRE infrastructure.
In particular the projects funded through [DARE's TREvolution programme](https://dareuk.org.uk/trevolution/) have mostly aligned on Kubernetes as a target platform.

Building on Kubernetes has a number of advantages to building on bare metal or for a particular cloud target (for example with native APIs or IAC).
There are many Kubernetes implementations, meaning it can be run on a large number of platforms.
Kubernetes can be installed on bare-metal and virtual machines, or a more managed kubernetes instance may be offered by a cloud provider, often featuring integrations with other cloud components such as firewalls and secrets.

Kubernetes components are very portable and will generally run on any Kubernetes implementation.
An application developed for Kubernetes is therefore easier to share than an application built on bare metal or for a particular cloud.
Resolving incompatibilities, for example because of implementations having different storage classes, is usually straight forward as all specification is plain text.

Building on Kubernetes therefore supports making open, modular and cross-platform TRE components.
We also decided to use Kubernetes as the target for our TEEs for TREs demonstration.

(sec-poc-approach)=
## Approach

- Nodes RATS
- Periodic inspection
- Rejection/integration based on appraisal

- Note on CoCo
- Long term, perhaps the best approach
- However,
  - Workload-focused approach may not be best fit for current TRE designs with "heavy" and long-lived pods

(sec-poc-implementation)=
## Implementation

- https://github.com/alan-turing-institute/FRIDGE-attestation

- Azure K8s
- Guest Attest container
  - Installs Azure Guest Attest, Rust package
  - https://github.com/Azure/azure-guest-attestation-sdk
  - Requires
    - TPM access `/dev/tpm0` device mount
    - Kernel security parameters, exposed on the filesystem `/sys/kernel/security` directory
  - Entrypoint
    - every 12h
    - run guest-attest program using MAA as verifier (https://learn.microsoft.com/en-us/azure/attestation/)
    - Writes
    - Shell script to extract the attestation report, as a JWT token `result.jwt`
    - https://github.com/alan-turing-institute/FRIDGE-attestation/blob/main/guest_configuration/container/write-feature.sh
- Daemonset
  - Provisions a guest-attest pod on _every_ CVM node
  - From label `kubernetes.azure.com/security-type: ConfidentialVM`
  - Specifies mounts required for attestation
  - Requires privileged access to the host
    - When implementing in a TRE, most pods will likely be denied this kind of privilege. Namespaces could be used to allow this.
- client app
  - To be run in trusted area of TRE
    - Trusted as this part of the TRE must be able to decide whether nodes are used or not.
    - Bootstrapping problem here, you need a trusted area before accepting nodes into TRE
  - Using Kubernetes API
    - Identifies CVM nodes
    - Fetches attestation reports (JWT) from each guest-attest pod
    - For each report
      - Verifies signature
      - Appraises report against policy, written as a Rego policy
      - Rego policy must return
        - `allow` appraisal result
        - `violation_count` number of policy violations
        - `violations` list of violation messages
    - If a report fails signature verification, or appraisal, the node is given a taint `FailedAttestation` with effect `NoSchedule`
    - This ensures that pods will not be scheduled to these nodes, unless they explicitly tolerate that taint
    - The guest-attest pod tolerates this taint, so it will continue to run
    - Additionally, if a CVM node exists that does not have a guest-attest pod, it will be tainted

(sec-poc-demonstration)=
## Demonstration

(sec-poc-demonstration-eviction)=
### Eviction and restoration

State, vm 0 has taint "my-taint"
       vm 4 has taint "FailedAttestion"
       vm 0 has inavlid report (signature expired)
       vm 4 has valid report

Result, vm 0 has "FailedAttestation" taint added, but my-taint left unchanged
        vm 4 has "FailedAttestation" taint removed

:::{literalinclude} poc_eviction.txt
:filename: false
:label: code-demonstration-eviction
:linenos:
:emphasize-lines: 11-28, 30-33, 36-44
:::

New report, on vm 0, signature is not expired
tain is removed

:::{literalinclude} ./poc_restoration.txt
:filename: false
:label: code-demonstration-restoration
:linenos:
:emphasize-lines: 7-26
:::

(sec-poc-demonstration-policy)=
### Policy

Added additional requirement to policy,
chipid must match particular values (for example a known compromised piece of hardware)

One node does not comply and the taint is added, the other is left alone.
Shows appraisal failing (in addition to signature failing)

:::{literalinclude} ./poc_policy.txt
:filename: false
:label: code-demonstration-policy
:linenos:
:emphasize-lines: 22-29
:::

(sec-poc-discussion)=
## Future Work / Discussion

- Generalisation
  - Azure attestation client may not support all verifiers
  - Hardcoded, azure-specific labels need to be parameterised
- Async
- Policy verification
  - Correct functioning relies on the Rego policy outputing certain features
  - Policies should be validated in some way, to help prevent false-positives/negatives
- Use with TREs
  - Simple approach, tainting nodes which fail appraisal could be adapted to many scenarios
  - Would automatically prevent pods being scheduled to nodes failing attestation appraisal
  - CCC levels, represents level 2, CC is enabled and devices are appraised before integration
  - Reaching level 3 would require workload attestation
  - CoCo implements this
  - Not trivial to adopt when pods are long-lived, heavy for example remote desktops or services
  - Would add value to job-dispatch sections of TRE, such as FRIDGE or HPC-like
