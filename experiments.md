---
title: Confidential Computing Experiments
abstract: |
  A report on deploying a confidential computing system on local CPU/GPU hardware hosted by UCL ARC.
authors:
  - name: Tuomas Koskela
    orcid: 0000-0002-5813-6539
  - name: James Legg
license: CC-BY-4.0
keywords:
  - confidential computing
  - trusted execution environments
  - high performance computing
  - cloud computing
  - trusted research
abbreviations:
  CE: Compute Engines
  SM: Synchronous Memory
  H→D: Host-to-Device
  D→H: Device-to-Host
  NRAS: Nvidia Remote Attestation Service
---

## System Overview

We use a system "Airy" hosted in UCL ARC's "Contender" testbed [@arc-contender].
The system has a Intel Xeon 6517P Grantie Rapids CPU with full support for both Intel SGX and TDX security extensions.
It has four Nvidia RTX PRO 6000 Blackwell Server Edition GPUs, connected via a PCIe bridge.

## Hardware Setup

(sec-exp-guests)=
## Confidential and Non-Confidential Guests

Configuration for a confidential VM, using Intel TDX, and a non-confidential VM were defined.
Both VMs were run with [QEMU](https://www.qemu.org/) and the [KVM](https://linux-kvm.org/page/Main_Page) virtualiser.
Each VM had 4 vCPUs, 64GB RAM and had one of the Nvidia GPUs passed through from the host using [VFIO](https://docs.kernel.org/driver-api/vfio.html) from isolated IOMMU groups.
This ensures that device drivers on the guest bypass the host kernel and provides direct memory access to an exclusive GPU for each VM.

:::{note}
The guest VMs were meant to be connected to two RTX Pro 6000 GPUs.
Due to a hardware fault in one of the GPUs, this had to be reduced to one GPU per VM.
:::

(sec-exp-guests-comparison)=
### VM Comparison

| feature                 | confidential                                                                                               | non-confidential             |
| ---                     | ---                                                                                                        | ---                          |
| firmware                | Intel TDX OVMF                                                                                             | OVMF firmware with variables |
| virtual chipset         | [Q35](https://wiki.qemu.org/Features/Q35) with `confidential-guest-support=tdx` and `kernel_irqchip=split` | Q35                          |
| quote generation socket | Intel TDX Quote Generation Service socket                                                                  | None                         |

The differences in QEMU commands are,

::::{tab-set}
:::{tab-item} Confidential
```console
$ qemu-system-x86-64
…
  -object '{"qom-type":"tdx-guest","id":"tdx","quote-generation-socket":{"type": "unix", "path":"/var/run/tdx-qgs/qgs.socket"}}'
  -machine q35,kernel_irqchip=split,confidential-guest-support=tdx
  -bios /usr/share/edk2/ovmf/OVMF.inteltdx.fd
…
```
:::
:::{tab-item} Non-Confidential
```console
$ qemu-system-x86-64
…
  -machine q35
  -drive if=pflash,format=raw,file= /usr/share/edk2/ovmf/OVMF_CODE.fd
  -drive if=pflash,format=raw,file=/usr/share/edk2/ovmf/OVMF_VARS.fd
…
```
:::
::::

:::{seealso}
Example instructions for enabling TDX in QEMU/KVM,

- [from Intel](https://cc-enabling.trustedservices.intel.com/intel-tdx-enabling-guide/06/guest_os_setup/#launch-a-trust-domain)
- [from QEMU](https://www.qemu.org/docs/master/system/i386/tdx.html#launching-a-td-tdx-vm)
:::

## Experiments

### Guest Memory Access from Host

The memory of a non-confidential virtual machine is by default accessible by the host operating system. We have shown that a confidential virtual machine blocks the access by encrypting the guest's memory from the host.

This can be demonstrated by injecting a marker string into the VMs memory by e.g. declaring a variable in the python interpreter **on the VM**
```python
a = 'SECRET_MARKER_STRING'
```
**On the host**, we then connect to the unix monitor socket by
```console
$ socat - UNIX_CONNECT:/path/to/monitor.sock
```
and dump the memory of the VM into a file
```console
$ dump-guest-memory <dump_filename>
```
This results in a binary file we can search through for the marker string e.g.
```console
$ grep -ao SECRET_MARKER_STRING <dump_filename>
```

#### Results

We attempted to read the memory of our confidential and non-confidential guest virtual machines on the Airy system. Each guest has a monitoring socket that is assigned in the `qemu` launch command by a flag
```console
-monitor unix:/tmp/gpuA-monitor.sock,server,nowait
```
We injected a unique marker string into each VMs memory through the `python` interpreter
```python
>>> import time;str = 'MARKER_STRING_14DEC';time.sleep(3600)
```
and used the monitor socket to dump each VM's memory to file, as described above.
```console
echo "dump-guest-memory /path/to/guest_memory.elf" | socat - UNIX-CONNECT:/tmp/gpuA-monitor.sock
```
##### Non-Confidential VM

```console
$ grep -aoc MARKER_STRING_14DEC notdx_guest_memory.elf
$ 27
```

##### Confidential VM

```console
$ grep -aoc MARKER_STRING_14DEC tdx_guest_memory.elf
$ 0
```

The `-c` option to `grep` counts the occurrences of the marker string in the memory dump.

It should be noted that only the VM's RAM is protected by TDX. Anything that leaves the VM's private memory unencrypted is visible to the host. That includes data cached into the filesystem by e.g. the `python` interpreter writing into `.python_history`.

### Performance Benchmarking

(sec-exp-exp-bench-workloads)=
#### Workload Descriptions

:::{card} STREAM (Nvidia)
:link: https://docs.nvidia.com/nvidia-hpc-benchmarks/index.html
The Nvidia STREAM benchmark measures peak memory bandwidth by performing vector operations (copy, scale, add, and triad) on large arrays in GPU memory.
This benchmark is compute-light and primarily stresses the GPU's internal memory subsystem, making it useful for evaluating on-device memory performance independent of host-device communication overhead.
:::

:::{card} nvbandwidth
:link: https://github.com/NVIDIA/nvbandwidth
Nvidia's nvbandwidth tool comprehensively measures GPU memory bandwidth and latency across multiple transfer paths: H→D, D→H, and device-local transfers.
It supports different access patterns through CE and SM transfers, providing detailed profiling of PCIe and internal GPU bandwidth characteristics.
:::

:::{card} sciml-bench dms_structure
:link: https://github.com/stfc-sciml/sciml-bench/blob/master/sciml_bench/docs/markdown/benchmarks/dms_structure.md
The dms_structure benchmark automates analysis of X-ray diffuse multiple scattering patterns to classify material phases in condensed matter physics.
It performs binary and multi-phase image classification using PyTorch with batch size 32 and 30 epochs, stressing the GPU with frequent data movement (8093 copies of 7.8 GB total).
:::

:::{card} sciml-bench em_denoise
:link: https://github.com/stfc-sciml/sciml-bench/blob/master/sciml_bench/docs/markdown/benchmarks/em_denoise.md
The em_denoise benchmark improves signal-to-noise ratios in electron microscopy images using seven baseline denoising neural network models (U-Net, FFD-Net, _etc._).
Designed to enable low-dose experiments and improved time resolution in materials science, it uses PyTorch with batch size 128 and 2 epochs, with less frequent data movement (226 copies) despite larger total volume (8.4 GB).
:::

:::{card} BCN2000 training
:link: https://github.com/imatge-upc/BCN20000/tree/main
The BCN20000 benchmark trains deep learning models (ResNet, EfficientNet) for dermoscopic skin lesion classification on a medical imaging dataset.
This represents medical image analysis workloads with standard supervised learning training loops, measuring GPU throughput in iterations per second.
:::

(sec-exp-exp-bench-results)=
### Benchmark Results

Benchmark | Metric | Host (bare metal) | Non-CC VM | TDX guest (CC on) | Non-CC VM / host | CC / non-CC VM
-- | -- | -- | -- | -- | -- | --
[STREAM (Nvidia)](https://docs.nvidia.com/nvidia-hpc-benchmarks/index.html) | Copy (GB/s) | 1,477.1 | 1,469.2 | 1,468.6 | 0.99 | 1.00
[STREAM (Nvidia)](https://docs.nvidia.com/nvidia-hpc-benchmarks/index.html) | Scale (GB/s) | 1,477.3 | 1,468.7 | 1,469.8 | 0.99 | 1.00
[STREAM (Nvidia)](https://docs.nvidia.com/nvidia-hpc-benchmarks/index.html) | Add (GB/s) | 1,500.6 | 1,490.4 | 1,489.8 | 0.99 | 1.00
[STREAM (Nvidia)](https://docs.nvidia.com/nvidia-hpc-benchmarks/index.html) | Triad (GB/s) | 1,501.3 | 1,482.6 | 1,489.3 | 0.99 | 1.00
[nvbandwidth](https://github.com/NVIDIA/nvbandwidth) | H→D memcpy, CE (GB/s) | 54.7 | 54.7 | 6.61 | 1.00 | 0.121
[nvbandwidth](https://github.com/NVIDIA/nvbandwidth) | D→H memcpy, CE (GB/s) | 56.5 | 56.5 | 7.28 | 1.00 | 0.129
[nvbandwidth](https://github.com/NVIDIA/nvbandwidth) | Device-local copy, CE (GB/s) | 730.0 | 730.3 | 728.9 | 1.00 | 1.00
[nvbandwidth](https://github.com/NVIDIA/nvbandwidth) | Device-local copy, SM (GB/s) | 720.9 | 719.7 | 718.0 | 1.00 | 1.00
[nvbandwidth](https://github.com/NVIDIA/nvbandwidth) | Device-local copy, TMA (GB/s) | 731.9 | 732.7 | 731.6 | 1.00 | 1.00
[nvbandwidth](https://github.com/NVIDIA/nvbandwidth) | Device-local read-only, SM (GB/s) | 1,539.8 | 1,539.8 | 1,540.9 | 1.00 | 1.00
[nvbandwidth](https://github.com/NVIDIA/nvbandwidth) | Device-local write-only, SM (GB/s) | 1,477.7 | 1,484.4 | 1,435.0 | 1.00 | 0.97
[sciml-bench dms_structure](https://github.com/stfc-sciml/sciml-bench/blob/master/sciml_bench/docs/markdown/benchmarks/dms_structure.md) | Time (s), mean ± sd, n=3 | 21.84 ± 0.19 | 22.85 ± 0.39 | 32.61 ± 0.92 | 1.05 | 1.43
[sciml-bench dms_structure](https://github.com/stfc-sciml/sciml-bench/blob/master/sciml_bench/docs/markdown/benchmarks/dms_structure.md) | Accuracy (%), mean ± sd, n=3 | 79.6 ± 0.6 | 79.9 ± 1.0 | 79.3 ± 1.3 | ~1 | ~1
[sciml-bench em_denoise](https://github.com/stfc-sciml/sciml-bench/blob/master/sciml_bench/docs/markdown/benchmarks/em_denoise.md) | Time (s), mean ± sd, n=3 | 21.80 ± 0.03 | 23.80 ± 3.79 (median 21.70) | 26.21 ± 0.51 | 1.00 | 1.21
[sciml-bench em_denoise](https://github.com/stfc-sciml/sciml-bench/blob/master/sciml_bench/docs/markdown/benchmarks/em_denoise.md) | MSE, mean ± sd, n=3 | 0.017 ± 0.00008 | 0.017 ± 0.00027 | 0.017 ± 0.00025 | 1.00 | 1.00
[BCN20000 training](https://github.com/imatge-upc/BCN20000/tree/main) | Step time (ms), n=5 | | 166.72 ± 13.86 | 104.55 ± 5.98 | | 1.59 |
[BCN20000 training](https://github.com/imatge-upc/BCN20000/tree/main) | Gpu compute (ms), n=5 | | 80.46 ± 6.15 | 55.30 ± 2.02 | | 1.45  |
[BCN20000 training](https://github.com/imatge-upc/BCN20000/tree/main) | Data data loading(ms), n=5 | | 85.78 ± 7.71 | 48.71 ± 3.89 | | 1.76 |
[BCN20000 training](https://github.com/imatge-upc/BCN20000/tree/main) | Samples per sec, n=5 | | 386.13 ± 34.06| 613.79 ± 35.57 | | 0.63 |

### Conclusions

- The CC VM doesn’t slow down work on the GPU itself. `STREAM` and the `nvbandwidth` device-local tests are within ~1% across all three systems.
- Passing the GPU through to a VM costs almost nothing. The non-CC VM matches bare metal on copy-engine transfers and comes within ~1% on `STREAM`. `sciml-bench` benchmarks are ≤5% slower. This isolates the CC overhead: anything the CC VM loses beyond the non-CC VM comes from CC.
- The CC cost is in host to/from device data transfers. Bandwidth drops from ~55 GB/s to ~7 GB/s, about 8× slower.
- How much CC costs an application depends on how often it talks to the host. Compared with the non-CC VM, the `dms_structure` benchmark is 43% slower and the `em_denoise` benchmark is 21% slower. Profiles measured with `nsys` show both move ~8 GB to the GPU, but `dms_structure` makes 36× more small synchronous D→H copies (8,093 vs 226). The number of host synchronisations seems to matter more than the volume of data.
- Model quality is unaffected. Accuracy and MSE are within run-to-run variation in every configuration, as expected, since CC doesn’t change any arithmetic.

## TEE as a TRE Satellite

To test the viability of an external CVM as a adjunct to a TRE,
an example data science task, representative of sensitive data work was performed.

The experiment was intended to test,

- Connecting to the TEE from an external governance domain
- Conducting remote attestation
- Using the TEE representative sensitive data workload
- Ensuring exclusive access

In this experiment the Turing is the {term}`Relying Party` and the CVM, hosted at UCL, is the {term}`Attester`.

### Access

The CVM, deployed in the UCL governance domain, was accessed from a managed device within the Turing's goverenance domain.
The connection was made via SSH through a bastion using `ProxyJump`.
The communication is therefore encrypted between the Turing device and the TEE.

The authentication method was public key, using public keys provisioned to the CVM at creation time using [cloud-init](https://cloud-init.io/).

### Establishing Trust

[Intel Trust Authority](https://www.intel.com/content/www/us/en/security/trust-authority.html) was used as the {term}`Verifier`.
The [Trust Authority CLI](https://github.com/intel/trustauthority-client-for-go/tree/main/tdx-cli) was used to interact with the Intel Trust Authority service and gather evidence from the host through the [quote generation socket](#sec-exp-guests-comparison).

:::{dropdown} Trust Authority CLI Configuration
```json
{
  "trustauthority_url": "https://portal.eu.trustauthority.intel.com",
  "trustauthority_api_url": "https://api.eu.trustauthority.intel.com",
  "trustauthority_api_key": "…"
}
```
:::

#### CPU Attestation

An attestation report (with a fresh collection of attention evidence) was requested with the command,

```console
# trustauthority-cli token -c ./trustauthority_config.json > token.jwt
```

The report provided as a [JWT](https://www.jwt.io/introduction#what-is-json-web-token).
The JWT includes a payload, containing the attestation report claims as JSON, and a signature which can be used to verify the report.

::::{dropdown} Token Payload
(code-tdx-attestation-report)=
:::{code}json
{
  "appraisal": {
    "method": "default",
    "ver": 2
  },
  "eat_profile": "https://portal.eu.trustauthority.intel.com/eat_profile.html",
  "intuse": "generic",
  "tdx": {
    "attester_tcb_date": "2026-08-12T00:00:00Z",
    "attester_tcb_status": "UpToDate",
    "attester_type": "TDX",
    "cvm_compliance_status": "not_provided",
    "dbgstat": "disabled",
    "pce_svn": 13,
    "platform_instance_id": "6e80a4c3ae37e4d03025eaafcc836b44",
    "sgx_tcb_comp_svn": "08080202070100020000000000000000",
    "tdx_collateral": {
      "fmspc": "10A06D000000",
      "qeidcerthash": "c550544e4442d9be583a5eddd48df8ba0149ddeef40efd3737ebe0f885dc3711",
      "qeidcrlhash": "a275a88576a9d9d8a514f03e4d588cedf4f1453176ab00e1ba60509ab9d49133",
      "qeidhash": "a2a73a4ad82e20dace706fef11b58352daa7e2511173b5a5804105f03a7b69c7",
      "quotehash": "75274638b7e3ced5f6b6981a966c2290fb0cdf5fc9ca79b46cac23b17705c5c8",
      "tcbevaluationdatanumber": 22,
      "tcbinfocerthash": "c550544e4442d9be583a5eddd48df8ba0149ddeef40efd3737ebe0f885dc3711",
      "tcbinfocrlhash": "a275a88576a9d9d8a514f03e4d588cedf4f1453176ab00e1ba60509ab9d49133",
      "tcbinfohash": "ffb86b24d862198f618ede4bc4a792b4bc5a9e6830656c6be564d7820fefc6f5"
    },
    "tdx_is_debuggable": false,
    "tdx_is_migratable": false,
    "tdx_mrconfigid": "000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
    "tdx_mrowner": "000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
    "tdx_mrownerconfig": "000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
    "tdx_mrseam": "eddfa0c1750b39ba6c9b039c579a5039baea307f8290fc5e3636d70e6001749dc95a368b9d8a9c50c84d1c22b5642d3c",
    "tdx_mrsignerseam": "000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
    "tdx_mrtd": "4f7892c975e29e8df91d869bc3f0f9f9f8fd59e5b6b9d2e5d99b8a0fc8755af3496f8fcc2074e9f4f6119c1b04bf737b",
    "tdx_report_data": "044a0e6370ca5970abf93fb1b9af138cb4ade0359b535377b4f8220a48e3809707d97eef920196862c1ca01fd6e1ccdb63a7f8dd04dc17c46fe4174c81dc4402",
    "tdx_rtmr0": "f8afefbf148d2415edef77a8ec803985835094e1b462eca38a955aaccb59f98360f68c02ae33601f7dac3418c6059a09",
    "tdx_rtmr1": "9724bbc5e50b40b4c8870d27211d7214baf61b3f1ecc85130e41b7e45b896dea26adf32c57b26acc561d6867a6acfb0c",
    "tdx_rtmr2": "caddf090df297b645811c881124dad3d6403a07574cb5dfb0974f383d5c1232293d59be533414eb6ca592c5b6f8d61ea",
    "tdx_rtmr3": "000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
    "tdx_seam_attributes": "0000000000000000",
    "tdx_seamsvn": 777,
    "tdx_td_attributes": "0000001000000000",
    "tdx_td_attributes_debug": false,
    "tdx_td_attributes_key_locker": false,
    "tdx_td_attributes_migratable": false,
    "tdx_td_attributes_perfmon": false,
    "tdx_td_attributes_protection_keys": false,
    "tdx_td_attributes_septve_disable": true,
    "tdx_tee_tcb_svn": "09030800000000000000000000000000",
    "tdx_xfam": "e702060000000000",
    "verifier_nonce": {
      "iat": "MjAyNi0xMi0xNCAxMToyMzowMSArMDAwMCBVVEM=",
      "signature": "XrgHc/guagHJgJzem87ReEt1A35E2OI92C4gi2GvIlxpoCUGL2jYa6kWmFP5wriV+UXdfy2Xb58mMUv1AEQH7z5irw0xTGmfg3/6g5eQENx0UGBfMWDb80j0r1Xu/btUDlexEaHCaLq2TovAdaVjfcRyFkUI44QtEg62LFNYg4EVWv45wPagMl2uxzs3HBObgu+KXzclETAnsKdZfh6ljqPXKmiFwBW8/kFfkmFRRQdbpJ7+7YVHhfYY2blRCSkWNmGsSz6FUhomqhj0fGg1wN4gSSRabJVgMDMmJmia2eo6dJOAsSTwG5xi/hshEIJ4ixHdJonAwKPhSBskz1qpILWseZ64p52OkzXru7oGNIeNXfs8cnQz/EOfbJt3PN/iD7rK1Tl8LEXh0O3dYXHxn+llkG3sY5wXIGHUOyQiV3NbvvEoijQWmUeJ86xhmUxRZyU9VLo0gJdTAklG4WIzH7Yz666JsA0st56Xpaluq+r0w+vPL5TUVNAM2KNs1T8j",
      "val": "cWE0c3hQNnJHRGR4czVTYVZDNWJETEZjYW5UTHJSanF1QTJSS2Q4RmsydHptdUFLY1pjT2NkUjNPcGMwN2VzTjZkSjZpN1lmM2doL0w4RzBQemltV1E9PQ=="
    }
  },
  "ver": "2.0.0",
  "verifier_instance_ids": [
    "3bc4ee70-1539-4ec4-96be-b536311256f5",
    "f4fff80e-c49c-4e6e-83fd-2f2511f620d1",
    "7ed413bb-3edd-4142-90da-5fdce8db5996",
    "ece96ff9-9ca7-42f3-8df4-3c04a8352c9c",
    "ec9a8b13-f9b5-404d-90b3-5371042da4c1"
  ],
  "exp": 1797247681,
  "jti": "033773f4-be00-4c7e-9d66-6e1280ea8fe9",
  "iat": 1797247381,
  "iss": "https://portal.eu.trustauthority.intel.com",
  "nbf": 1797247381
}
:::
::::

The report can be verified, to ensure it was produced by Intel Trust Authority, and has not been altered,

```console
$ trustauthority-cli verify --config ./trustauthority_config.json --token $(cat token.jwt)
Token is valid and issued by Intel Trust Authority hosted at  https://portal.eu.trustauthority.intel.com
```

An explanation of the claim terms is given in [the Intel Trust Authority documenation](https://docs.trustauthority.intel.com/main/articles/articles/ita/concept-attestation-tokens.html).
In particular, the TDX claims are given in [this table](https://docs.trustauthority.intel.com/main/articles/articles/ita/concept-attestation-tokens.html?tabs=tdx%2Ccomposite-attestation#tee-specific-claims).
For example, we can confirm in [the example report](#code-tdx-attestation-report) that `tdx_is_debuggable` is `false`, proving that the CVM is not in debug mode, where the host could access private memory.

The report claims can be taken and appraised against a {term}`relying party's <relying party>` attestation policy.
For the purpose of this experiment we will say the appraisal was successful, and the CVM is now trusted.

#### GPU Attestation and Integration

With the CPU trusted, it is now possible to check whether the GPU is ready for confidential computing.
Initially, the GPU is not able to accept work from the guest and only an administrator on the guest can enable it.

The [Nvidia SMI tool](https://developer.nvidia.com/system-management-interface) can be used to check and configure the GPUs CC capabilities,

```console
$ nvidia-smi conf-compute --get-cpu-caps
CPU CC capabilities: INTEL TDX
$ nvidia-smi conf-compute --get-gpu-caps
GPU CC capabilities: CC Capable
```

After confirming that the hardware is CC capable, we check that CC is enabled on the GPU and the debug environment is not being used,

```console
$ nvidia-smi conf-compute --get-cc-feature
CC status: ON
$ nvidia-smi conf-compute --get-environment
CC Environment: PRODUCTION
```

The memory reserved for confidential and non-confidential tasks can also be checked,

```console
$ nvidia-smi conf-compute --get-mem-size-info
GPU 0: NVIDIA RTX PRO 6000 Blackwell Server Edition (UUID: GPU-fffa5243-9ddf-db6b-e360-f9021bfbade8)
Protected memory size:   99556800 KiB
Unprotected memory size: 0 KiB
```

The Trust Authority CLI can also be used to request an attestation report for the Nvidia GPU, using the `--nvgpu` flag,

```console
# trustauthority-cli token -c ./trustauthority_config.json  --nvgpu > token_nvgpu.jwt
```

::::{dropdown} Token Payload
(code-nvgpu-attestation-report)=
:::{code} json
{
  "appraisal": {
    "method": "default",
    "ver": 2
  },
  "eat_profile": "https://portal.eu.trustauthority.intel.com/eat_profile.html",
  "intuse": "generic",
  "nvgpu": {
    "attester_type": "NVGPU",
    "claim_details": {
      "GPU-0": {
        "dbgstat": "disabled",
        "eat_nonce": "848895d41b575fba32b4bad18a7373d8c6a9917b9434eb6b1987db62d9254fcc",
        "hwmodel": "GB20X",
        "iss": "LOCAL_GPU_VERIFIER",
        "l4_serial_number": "41CB51EE2FBF62ABAE",
        "measres": "success",
        "oemid": "5703",
        "secboot": true,
        "ueid": "365541325008625676674505745672393424310564038744",
        "x-nvidia-attestation-warning": null,
        "x-nvidia-gpu-arch-check": true,
        "x-nvidia-gpu-attestation-report-cert-chain": {
          "x-nvidia-cert-expiration-date": "9999-12-31T23:59:59Z",
          "x-nvidia-cert-ocsp-nonce-matches": true,
          "x-nvidia-cert-ocsp-response-valid": true,
          "x-nvidia-cert-ocsp-status": "good",
          "x-nvidia-cert-revocation-reason": null,
          "x-nvidia-cert-status": "valid"
        },
        "x-nvidia-gpu-attestation-report-cert-chain-fwid-match": true,
        "x-nvidia-gpu-attestation-report-nonce-match": true,
        "x-nvidia-gpu-attestation-report-parsed": true,
        "x-nvidia-gpu-attestation-report-signature-verified": true,
        "x-nvidia-gpu-driver-rim-cert-chain": {
          "x-nvidia-cert-expiration-date": "2028-09-03T21:06:57Z",
          "x-nvidia-cert-ocsp-nonce-matches": true,
          "x-nvidia-cert-ocsp-response-valid": true,
          "x-nvidia-cert-ocsp-status": "good",
          "x-nvidia-cert-revocation-reason": null,
          "x-nvidia-cert-status": "valid"
        },
        "x-nvidia-gpu-driver-rim-fetched": true,
        "x-nvidia-gpu-driver-rim-measurements-available": true,
        "x-nvidia-gpu-driver-rim-schema-validated": true,
        "x-nvidia-gpu-driver-rim-signature-verified": true,
        "x-nvidia-gpu-driver-rim-version-match": true,
        "x-nvidia-gpu-driver-version": "615.71.09",
        "x-nvidia-gpu-vbios-index-no-conflict": true,
        "x-nvidia-gpu-vbios-rim-cert-chain": {
          "x-nvidia-cert-expiration-date": "2027-08-26T10:19:38Z",
          "x-nvidia-cert-ocsp-nonce-matches": true,
          "x-nvidia-cert-ocsp-response-valid": true,
          "x-nvidia-cert-ocsp-status": "good",
          "x-nvidia-cert-revocation-reason": null,
          "x-nvidia-cert-status": "valid"
        },
        "x-nvidia-gpu-vbios-rim-fetched": true,
        "x-nvidia-gpu-vbios-rim-measurements-available": true,
        "x-nvidia-gpu-vbios-rim-schema-validated": true,
        "x-nvidia-gpu-vbios-rim-signature-verified": true,
        "x-nvidia-gpu-vbios-rim-version-match": true,
        "x-nvidia-gpu-vbios-version": "98.02.8D.00.01"
      }
    },
    "eat_nonce": "848895d41b575fba32b4bad18a7373d8c6a9917b9434eb6b1987db62d9254fcc",
    "iss": "LOCAL_GPU_VERIFIER",
    "sub": "NVIDIA-PLATFORM-ATTESTATION",
    "verifier_nonce": {
      "iat": "MjAyNi0xMi0xNCAxMToyMzowMSArMDAwMCBVVEM=",
      "signature": "dh+4Hxi+ZTn4o2yk4IMhG3XyLNOMv56spw74B9cyKN74etq05Hm4BYxIP874BUH56Zw0WkZXscHx4Em/Yd9GcwnyyH71icrcH1OR8uJXTlrLaiQsMY1yQ4XxAFlvE2CZ5KwonJxHzLM3zypFSYHMHvO73L99Ze+4XXqQRMHSXBYhaZZ1pA/tB90p80MchIurK9Jk5QRU9oix4bXOubACZ3kY6TrVmLo1ZgUGlrOCuftOAcLBcHLZzTLMjZIRLx0x17wLHru3Mr/xxP86a/3TCoq4KKP4vUBNzbm3P2TkG8j5GAsh+JvmZiFeUP3Dw/9O7XojIK/GaNTZ/ZRD9PcZ2v17bpezI5DqXkeMOPIlm6u/m0ny6dZvvEtllLaTQuzInYCl+5XjrA5tTURp9jiRP+TjAj2Bzmso7AKfF8eyAHvDgaRcYbLYzgoFpfehEb3KjHvnec+kcY1lepg+TNXBKU84eCM99N5bQ6AnCg2e4bUlUtUNfJTL4rDmTO68/siS",
      "val": "VzJqNU9pdC9JdXZ1ajBmcjlZTVQ4bi80WDlMSHFVZm5pSWF6TkZLY24yNDZmZ2tjTUl4QjM0YjN1VGxyM1BScE54S05qNzIvT1ZZeE92UFVYY3BpN2c9PQ=="
    },
    "x-nvidia-overall-att-result": true,
    "x-nvidia-ver": "3.0"
  },
  "ver": "2.0.0",
  "verifier_instance_ids": [
    "f9c3771b-02b1-43ce-a4ce-f836dc2ff388",
    "f45f21a5-b32c-40ad-ac99-18485b0327e2",
    "e5aa11ee-ade5-4da2-8f80-434d2407992e",
    "b4e01a8f-93f8-4b49-aadb-6109bb677c31"
  ],
  "exp": 1797247681,
  "jti": "34e4f0c3-256e-426b-800f-95c1f24f9e58",
  "iat": 1797247381,
  "iss": "https://portal.eu.trustauthority.intel.com",
  "nbf": 1797247381
}
:::

:::{note}
[Local verifier](https://docs.trustauthority.intel.com/main/articles/articles/ita/concept-gpu-attestation.html#local-nvidia-gpu-verifier)
Replaces a realtime call to the [NRAS](https://docs.nvidia.com/attestation/cloud-services/latest/nras/nras_introduction.html) with a verifier deployed locally at Intel Trust Authority.
This verifier still relies on NRAS as an {term}`Endorser`.
NRAS can be used directly to verify evidence by supplying an NRAS API key in the Trust Authority CLI configuration.
:::
::::

This report can be verified,

```console
turmadge@td-guest:~$ trustauthority-cli verify --config ./trustauthority_config.json --token $(cat token_nvgpu.jwt)
Token is valid and issued by Intel Trust Authority hosted at  https://portal.eu.trustauthority.intel.com
```

Again, we take that this attestation report passes appraisal against the {term}`relying party's <relying party>` attestation policy.

After successful attestation, the GPU can be set to ready, so it can accept work from the guest,

```console
# nvidia-smi conf-compute --set-gpus-ready-state 1
$ nvidia-smi conf-compute --get-gpus-ready-state
Confidential Compute GPUs Ready state: ready
```

:::{tip}
A summary of the GPU confidential computing state can be shown with

```console
$ nvidia-smi conf-compute --query-conf-compute

==============NVSMI CONF-COMPUTE LOG==============

    CC State                   : ON
    Multi-GPU Mode             : None
    CPU CC Capabilities        : INTEL TDX
    GPU CC Capabilities        : CC Capable
    CC GPUs Ready State        : Ready
```
:::
### Conclusions

The trial of using a remote TEE as part of a TRE was mostly successful.
In particular, we found that with modern hardware provisioning CVMs is viable for a typical research organisation of HPC provider.
Furthermore, with compatible hardware, we are able to use GPUs within CVMs enabling modern data science and AI workloads.
There is a measurable [loss of performance](sec-exp-exp-bench-results), strongly dependent on the workload but typically less than 2x in our tests.
This is likely an acceptable compromise for TREs considering TEEs enable strong guarantees of confidentiality from the host and efficient sharing of high performance compute resources between organisations.

However, there were some shortcomings in our approach.
The attestation process we performed was manual and relied on a person, with a administrator account, performing tasks on the guest, then reviewing the report.
A clear improvement would be to automate the requesting and handling of attestation reports, including admitting or removing CVMs from the TRE based on their report's appraisal.
We implemented such a system in our proof of concept.

The TEE was not configured as a TRE.
This was convenient for the purposes of the experiment, as we could install packages and fetch foundation models for fine training from the internet.
The security controls and monitoring expected of a TRE were also not implemented.
The TEE we used therefore represents a significant security risk for a TRE, as it would provide a trivial route for the unauthorised release of sensitive data.

Another source of risk is the complexity of the virtual machine image.
All components [inside a TEE are part of the TCB and need to be trusted](#tip-tcb) as any vulnerability could compromise the integrity of the TEE.
This may be less of a concern in a TRE environment, where network isolation would limit or mitigate these risks.
However, in cases where the TEE is used to isolate a TRE component from an untrusted host, minimising the TCB size is important.
Rather than treating the TEE as a VM for interactive use, deploying TEEs on-demand to run small, specific, attested workloads would keep the TCB as small as possible.
This approach is implemented in a Kubernetes cluster by [Confidential Containers](https://confidentialcontainers.org/).

Finally, there were two, addressable, configuration decisions which prevented the TEE from being confidential from the host, despite the TEE working as intended.
First, the virtual disk was not encrypted.
Encrypting virtual disks using secrets from an external vault, and so not available to the host, is a standard feature of modern hypervisors.
Second, an institutional policy insisted that host administrators have login accounts on the CVM, with root privileges.
In a real use case, this would make the TEE redundant, as the host administrators can trivially get privileged access to the TEE.
This perhaps indicates a culture change needed to support the wider adoption of TEEs alongside [other challenges we have higlighted](#sec-av-challenges).
