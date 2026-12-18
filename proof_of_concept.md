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
  AKS: Azure Kubernetes Service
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

A [Kuberenetes cluster](https://kubernetes.io/docs/concepts/architecture/) is formed of nodes (physical or virtual machines), which have a container runtime, able to launching containers for the cluster.
The smallest unit of compute scheduled by Kubernetes is a pod, which consists of one or more containers.
One or more nodes in the cluster form the clusters [control plane](https://kubernetes.io/docs/concepts/architecture/#control-plane-components).
The control plane runs services for the entire cluster including an API server, database and the pod scheduler.
Every node also runs [kubelet](https://kubernetes.io/docs/reference/command-line-tools-reference/kubelet/); the agent which coordinates with the cluster's control plane to ensure pods are running.

Our approach was to enroll TEEs as nodes in a Kubernetes cluster that are not part of the control plane.
Each TEE is therefore has a container runtime and an instance of kublet, and is able to run pods when instructed by the Kubernetes control plane.
A [remote attestation](#sec-cc-tees-rats) process can be run on each confidential node.
The attestation reports can be compared to the {term}`relying party's <relying party>` attestation policy and nodes that fail appraisal can be prevented from running pods.

Our approach could be called "node-centric", where we use a TEE for each node in the cluster.
This is a simple and efficient approach.
Each TEE only needs to be deployed once and enrolled in the cluster, and each TEE can run multiple pods.
However, there are security downsides.
The [size of the TCB is larger than it needs to be](#tip-tcb) including kubelet and the container runtime.
Vulnerabilities in the Kubernetes implementation could therefore compromise the security of the TEE.

:::{seealso}
Another approach is the ["pod-centric" approach implemented in the Confidenitial Containers project](https://confidentialcontainers.org/docs/architecture/design-overview/)
Here, the container runtime runs each pod in its own, on-demand, TEE (_i.e._ not on the same node as the container runtime).
The TCB is significantly smaller container just a minimal operating system cable of running a pod, and not kublet.
Pods are also more strongly isolated from each other.

This approach is more complex to implement and less well suited to the large, long-running pods we expect to see in TREs.
We therefore chose to consider a node-centric design.
:::

(sec-poc-implementation)=
## Implementation

The proof of concept code was based around the [Azure Kubernetes Service](https://learn.microsoft.com/en-us/azure/aks/).
The code is hosted [on GitHub](https://github.com/alan-turing-institute/FRIDGE-attestation).

### Guest Attest Container

To generate an attestation report for each confidential node, a [container image](https://github.com/alan-turing-institute/FRIDGE-attestation/tree/main/guest_configuration/container) was built including the [Azure Guest Attest CLI](https://github.com/Azure/azure-guest-attestation-sdk). The CLI is able to gather evidence and interact with the [Azure attestation API](https://learn.microsoft.com/en-us/azure/attestation/) to request reports.

In order to gather evidence from the host, the following [mounts must be made](https://github.com/alan-turing-institute/FRIDGE-attestation/blob/8aae707d0fffed52ccb8a66d31c702ab4be1d412/guest_configuration/container/run.sh#L4-L5) with read permissions,

- The host's TPM _e.g._ `/dev/tpm0`
- The host's kernel security parameters `/sys/kernel/security`

The container must be run with privileged access to the host to access the TPM device.

The [entrypoint](https://github.com/alan-turing-institute/FRIDGE-attestation/blob/8aae707d0fffed52ccb8a66d31c702ab4be1d412/guest_configuration/container/entrypoint.sh) requests a new attestation report every twelve hours, using [Microsoft Azure Attestation](https://learn.microsoft.com/en-us/azure/attestation/) as the {term}`verifier`.
After the report is received a [shell script](https://github.com/alan-turing-institute/FRIDGE-attestation/blob/8aae707d0fffed52ccb8a66d31c702ab4be1d412/guest_configuration/container/write-feature.sh) is run which extracts the JWT from the CLI output and writes it to `result.jwt`.

### Daemonset

A Daemonset is a Kubernetes object which specifies a pod, or pods, to run on every node in a cluster.
[A Daemonset was used](https://github.com/alan-turing-institute/FRIDGE-attestation/blob/8aae707d0fffed52ccb8a66d31c702ab4be1d412/guest_configuration/attest-daemonset.yaml) to ensure the guest attest container was run on every confidential node.
If new confidential nodes are added to the cluster, an instance of the guest attest pod will automatically be created.

A selector ensures that the guest attest pods [only run on confidential nodes](https://github.com/alan-turing-institute/FRIDGE-attestation/blob/8aae707d0fffed52ccb8a66d31c702ab4be1d412/guest_configuration/attest-daemonset.yaml#L20-L21).
It restricts the daemonset to nodes with the label `kubernetes.azure.com/security-type: ConfidentialVM`, which is a label AKS applys to CVM nodes.
The mounts required to gather attestation evidence are [also defined](https://github.com/alan-turing-institute/FRIDGE-attestation/blob/8aae707d0fffed52ccb8a66d31c702ab4be1d412/guest_configuration/attest-daemonset.yaml#L35-L43).

The [elevated permissions](https://github.com/alan-turing-institute/FRIDGE-attestation/blob/8aae707d0fffed52ccb8a66d31c702ab4be1d412/guest_configuration/attest-daemonset.yaml#L33-L34) are also declared.
Most pods will not require, and should not be allowed, this kind of privilege.
Kubernetes [namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/) could be used to separate the guest attest pod from unprivileged pods.

With the Daemonset deployed, each confidential node requests an attestation report and writes the JWT to `result.jwt` periodically.

### Client Application

A [client application](https://github.com/alan-turing-institute/FRIDGE-attestation/tree/8aae707d0fffed52ccb8a66d31c702ab4be1d412/verification_app) was developed to appraise the attestation reports and enforce the {term}`relying party's <relying party>` policy.
As this code makes decisions about which nodes to trust, it must be run in an existing, trusted part of the TRE.

The application makes calls to the Kubernetes API and must run in an environment with a [kubeconfig](https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/) with sufficient permission.
The application runs as follows,

1. Identifies CVM nodes
1. Fetches attestation reports (JWT) from each guest attest pod
1. For each token,
    1. Verifies token signature
    1. Appraises report against policy, written as a [Rego](https://www.openpolicyagent.org/docs/policy-language) policy
1. Taint nodes which fail and remove taint from nodes which pass
1. Taint CVM nodes which _do not_ run guest attest

If a report fails signature verification, or appraisal, the node is given a [taint](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)  `FailedAttestation` with effect `NoSchedule`.
This ensures that pods will not be scheduled to these nodes, unless they explicitly tolerate that taint.
Hence, Kubernetes will node schedule pods on nodes fail which to be appraised.
The exception to this is pods which are marked as tolerating the taint.
The guest attest pod [tolerates `FailedAttestation`](https://github.com/alan-turing-institute/FRIDGE-attestation/blob/8aae707d0fffed52ccb8a66d31c702ab4be1d412/guest_configuration/attest-daemonset.yaml#L16-L19), so it will continue to run.
This ensures that nodes which fall short of compliance may be reintegrated if they pass appraisal at a later time.

The application accepts a policy written in the [Rego language](https://www.openpolicyagent.org/docs/policy-language).
This policy must return the following expressions,

- `allow`, the appraisal result
- `violation_count`, the number of policy violations
- `violations`, a list of violation messages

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
