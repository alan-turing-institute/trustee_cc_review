---
title: "Case Study: FRIDGE"
abstract: |
  Considering the integration of TEEs to TREs in the context of the FRIDGE satellite TRE.
authors:
  - name: Jim Madge
    orcid: 0000-0001-6044-164X
  - name: Matt Craddock
    orcid:
license: CC-BY-4.0
keywords:
  - confidential computing
  - trusted execution environments
  - trusted research
  - trusted research environments
  - FRIDGE
---

## Introduction

[FRIDGE](xref:fridge) is a project enabling the integration of external HPC with a TRE in a secure manner.
It achieves this by deploying a minimal, [satellite TRE](xref:fridge/introduction#key-concepts), capable of orchestrating jobs sent from the "Home TRE".
The satellite is contained within a secure enclave, called the [TRE Tenancy](xref:fridge#arch-arch-tenancy).
The TRE Tenancy is deployed and managed by the host, while the satellite TRE (and everything else inside the tenancy) are controlled by the TRE operator.
This separation of responsibilities is called the [Shared Responsibility Model](xref:fridge#arch-shared-responsibility)
These two aspects underlie the core principles of FRIDGE,

- Establish a trusted environment on a third party system for trusted research
- Retain governance of the existing TRE
- Exclude the hosting organisation from TRE operations, such as user management, governance or disclosure control

Although the approach of FRIDGE was to minimise the responsibility and involvement of the hosting organisation, they still play a critical role in securing the satellite TRE.
A safe FRIDGE deployment requires the hosting organisation to create a secure TRE Tenancy.
Therefore, the hosting organisation must be trusted to uphold their part of the Shared Responsibility Model
Even when there is a high level of trust,
it is still technically feasible for the hosting organisation to make unauthorised access to the satellite TRE or sensitive data,
whether maliciously or accidentally.

The reliance on the hosting organisation, and potential for interference from the hosting organisation means FRIDGE stands to gain from the inclusion of TEEs
After establishing trust with a TEE, through attestation,
the confidentiality of FRIDGE jobs running on that TEE would be guaranteed without reliance on the hosting organisation, its staff or infrastructure.
Instead, as with all TEEs, the root of trust lies with the CPU (and other trusted hardware) vendor.

This article will consider ways in which the existing FRIDGE archetype could be adapted to incorporate some level of confidential computing.
The options will be assessed with assessment of,

- Security benefit
- Shortcomings (say, size of TCB)
- Complexity of migration
- Readiness

## FRIDGE Architecture

- K8s Clusters
- Connection to Home TRE
- Where is the data?
- Jobs and Argo Workflows

## CC levels and definitions

Setting out definitions.

For FRIDGE, we imagine the TEE is provisioned for use of TRE.

The {term}`Attester` will be a 

The {term}`Relying Party Owner` is the organisation running the TRE.

FRIDGE does not present a clear {term}`Relying Party`.
Where this role ultimately sits will depend on how TEEs are integrated.
For example, the {term}`Relying Party` could be an explicitly trusted part of the FRIDGE deployment or Home TRE which compares attestation reports to policy in an automated process, as part of job dispatch.
Another option may be for the {term}`Relying Party` to be a person in the {term}`Relying Party Owner` who assesses an attestation report before a CVM is incorporated into a FRIDGE deployment.

The {term}`Verifier` is expected to be an external, trusted organisation as described by RATS [@rfc9334].
However, a TRE operator may wish to conduct verification themselves, perhaps in their Home TRE network.

### CC levels

Level 3 is challenging for FRIDGE.
We do not know what workloads users will submit, building CVMs for each is not possible
CoCo presents a way to do with this a micro VM for running a measured container.

## Abstract Options



## Design Options

## CVMs as K8s Nodes

- CVMs for job running nodes (or whole of isolated cluster? all clusters?)
  - Example of level 1
  - Implementation
    - Choose appropriate sizes/hardware
    - BIOS configuration
    - Compatible OS
    - No changes to FRIDGE software
  - Pros
    - Extra protection from host/hypervisor
    - Simple change
  - Cons
    - Large TCB, entire K8s node, entire OS
    - No attestation
    - Does not distinguish valid or malicious workloads
- CVMs plus attestation
  - Example of level 2 (?)
  - Implementation
    - Attestation report for VM, before adding as node to K8s

## CVMs with attestation at dispatch time

- CVM plus repeated attestation (perhaps called on job submission)
  - Example of level 2++
  - Implementation
    - As above plus,
    - Trigger attestation report script on each node (DaemonSet)
    - Make report accessible (NodeDiscovery)
    - Daemon to inspect reports and react
      - For example, excluding nodes
      - Label nodes
  - Pros
    - Relatively simple change
    - Potentially modular additions, code to run remote attestation and make report available to K8s
    - Attestation policy applied before release of sensitive data to runners
  - Cons
    - Difficulty locating trusted system to apply policy
      Chicken and egg problem is this is also in FRIDGE
      Access cluster may have to be assumed to be trusted
    - Still very large TCB
    - Does not distinguish valid or malicious workloads

# Confidential Containers Adoption

- CoCo
  - Potentially level 3
  - Implementation
    - Install CoCo and Trustee
    - Use CoCo runtimeclass for jobs
  - Pros
    - Workload attestation, container images are verified, only valid workloads run
    - Small TCB, microVMs
    - One route to enabling confidential, multi-tenancy
      Each workload is on a different CVM. Multi-tenancy could be achieved (non-confidential) with just Kata however.
  - Cons
    - Container images can still be modified after launch
    - Complex

https://learn.microsoft.com/en-us/azure/aks/use-cvm
