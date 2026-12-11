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
---

(sec-poc-introduction)=
## Kubernetes-based TREs

- DARE work
- advantages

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

:::{code} console
:label: code-demonstration-1
:linenos:
:emphasize-lines: 11-28, 30-33, 36-44
$ hatch run verification -v -p demo_policy.rego k8s
INFO cluster.py fetch_reports "guest-attest pod aks-cvmpool-28926071-vmss000000 on node guest-attest-2bjtt found in namespace kube-system"
"
INFO cluster.py fetch_reports "guest-attest pod aks-cvmpool-28926071-vmss000005 on node guest-attest-bvxtm found in namespace kube-system"
"
INFO cluster.py fetch_reports "guest-attest pod aks-cvmpool-28926071-vmss000004 on node guest-attest-n2wcn found in namespace kube-system"
"
INFO main.py appraise_k8s "Appraising attestation reports"
INFO main.py appraise_k8s "Considering report from node: aks-cvmpool-28926071-vmss000000"
WARNING verification.py verify_signature "Warning, the token could not be verified for the following reason: Signature has expired"
WARNING main.py appraise_k8s "Token failed to verify"
INFO cluster.py taint "adding taint 'FailedAttestation' to node aks-cvmpool-28926071-vmss000000"
DEBUG cluster.py taint "current taints: [{
   'effect': 'PreferNoSchedule',
   'key': 'my-taint',
   'time_added': None,
   'value': None
  }]"
DEBUG cluster.py taint "new taints: [{
   'effect': 'PreferNoSchedule',
   'key': 'my-taint',
   'time_added': None,
   'value': None
  },
  {
   'key': 'FailedAttestation',
   'effect': 'NoSchedule'
  }]"
INFO main.py appraise_k8s "Considering report from node: aks-cvmpool-28926071-vmss000005"
INFO main.py appraise_k8s "Token passes policy"
INFO cluster.py remove_taint "removing taint 'FailedAttestation' from node aks-cvmpool-28926071-vmss000005"
DEBUG cluster.py remove_taint "current taints: None"
DEBUG cluster.py remove_taint "new taints: None"
INFO main.py appraise_k8s "Considering report from node: aks-cvmpool-28926071-vmss000004"
INFO main.py appraise_k8s "Token passes policy"
INFO cluster.py remove_taint "removing taint 'FailedAttestation' from node aks-cvmpool-28926071-vmss000004"
DEBUG cluster.py remove_taint "current taints: [{
   'effect': 'NoSchedule',
   'key': 'FailedAttestation',
   'time_added': None,
   'value': None
  }]"
DEBUG cluster.py remove_taint "new taints: []"
INFO main.py appraise_k8s "Checking for CVM nodes with no attestation client"
:::

New report, on vm 0, signature is not expired
tain is removed

:::{code} console
:label: code-demonstration-2
:linenos:
:emphasize-lines: 7-26
$ hatch run verification -v -p demo_policy.rego k8s
INFO cluster.py fetch_reports "guest-attest pod aks-cvmpool-28926071-vmss000000 on node guest-attest-2bjtt found in namespace kube-system"
INFO cluster.py fetch_reports "guest-attest pod aks-cvmpool-28926071-vmss000005 on node guest-attest-bvxtm found in namespace kube-system"
INFO cluster.py fetch_reports "guest-attest pod aks-cvmpool-28926071-vmss000004 on node guest-attest-n2wcn found in namespace kube-system"
INFO main.py appraise_k8s "Appraising attestation reports"
INFO main.py appraise_k8s "Considering report from node: aks-cvmpool-28926071-vmss000000"
INFO main.py appraise_k8s "Token passes policy"
INFO cluster.py remove_taint "removing taint 'FailedAttestation' from node aks-cvmpool-28926071-vmss000000"
DEBUG cluster.py remove_taint "current taints: [{
   'effect': 'PreferNoSchedule',
   'key': 'my-taint',
   'time_added': None,
   'value': None
  },
  {
   'effect': 'NoSchedule',
   'key': 'FailedAttestation',
   'time_added': None,
   'value': None
  }]"
DEBUG cluster.py remove_taint "new taints: [{
   'effect': 'PreferNoSchedule',
   'key': 'my-taint',
   'time_added': None,
   'value': None
  }]"
…
:::

(sec-poc-demonstration-policy)=
### Policy

Added additional requirement to policy,
chipid must match particular values (for example a known compromised piece of hardware)

One node does not comply and the taint is added, the other is left alone.
Shows appraisal failing (in addition to signature failing)

:::{code} console
:label: code-demonstration-3
:linenos:
:emphasize-lines: 22-29
$ hatch run verification -v -p demo_policy.rego k8s
INFO cluster.py fetch_reports "guest-attest pod aks-cvmpool-28926071-vmss000000 on node guest-attest-2bjtt found in namespace kube-system"
INFO cluster.py fetch_reports "guest-attest pod aks-cvmpool-28926071-vmss00004 on node guest-attest-qdgj6 found in namespace kube-system"
INFO main.py appraise_k8s "Appraising attestation reports"
INFO main.py appraise_k8s "Considering report from node: aks-cvmpool-28926071-vmss000000"
INFO main.py appraise_k8s "Token passes policy"
INFO cluster.py remove_taint "removing taint 'FailedAttestation' from node aks-cvmpool-28926071-vmss000000"
DEBUG connectionpool.py _make_request "https://cvmdemo-cvmk8s-36cfe1-zufrinvi.hcp.westeurope.azmk8s.io:443 "GET /api/v1/nodes?fieldSelector=metadata.name%3Daks-cvmpool-28926071-vmss000000 HTTP/1.1" 200 None"
DEBUG cluster.py remove_taint "current taints: [{
   'effect': 'PreferNoSchedule',
   'key': 'my-taint',
   'time_added': None,
   'value': None
  }]"
DEBUG cluster.py remove_taint "new taints: [{
   'effect': 'PreferNoSchedule',
   'key': 'my-taint',
   'time_added': None,
   'value': None
  }]"
INFO main.py appraise_k8s "Considering report from node: aks-cvmpool-28926071-vmss00004"
INFO main.py appraise_k8s "Token fails policies with the following violations"
INFO main.py appraise_k8s "Invalid chipid"
INFO cluster.py taint "adding taint 'FailedAttestation' to node aks-cvmpool-28926071-vmss00004"
DEBUG cluster.py taint "current taints: None"
DEBUG cluster.py taint "new taints: [{
    'key': 'FailedAttestation',
    'effect': 'NoSchedule'
  }]"
INFO main.py appraise_k8s "Checking for CVM nodes with no attestation client"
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
