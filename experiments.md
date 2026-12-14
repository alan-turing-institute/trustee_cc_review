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
---

## System Overview

We use a system "Airy" hosted in UCL ARC's "Contender" testbed [@arc-contender].
The system has a Intel Xeon 6517P Grantie Rapids CPU with full support for both Intel SGX and TDX security extensions.
It has four Nvidia RTX PRO 6000 Blackwell Server Edition GPUs, connected via a PCIe bridge.

## Hardware Setup

## Confidential and Non-Confidential Guests

Configuration for a confidential VM, using Intel TDX, and a non-confidential VM were defined.
Both VMs were run with [QEMU](https://www.qemu.org/) and the [KVM](https://linux-kvm.org/page/Main_Page) virtualiser.
Each VM had 4 vCPUs, 64GB RAM and had one of the Nvidia GPUs passed through from the host using [VFIO](https://docs.kernel.org/driver-api/vfio.html) from isolated IOMMU groups.
This ensures that device drivers on the guest bypass the host kernel and provides direct memory access to an exclusive GPU for each VM.

:::{note}
The guest VMs were meant to be connected to two RTX Pro 6000 GPUs.
Due to a hardware fault in one of the GPUs, this had to be reduced to one GPU per VM.
:::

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
:liink: https://github.com/imatge-upc/BCN20000/tree/main
The BCN20000 benchmark trains deep learning models (ResNet, EfficientNet) for dermoscopic skin lesion classification on a medical imaging dataset.
This represents medical image analysis workloads with standard supervised learning training loops, measuring GPU throughput in iterations per second.
:::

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

## CPU Attestation

The Intel Trustauthority client is an open-source project for attesting TEEs with Intel Trust Authority. It provides an API and a CLI for generating and verifying attestation claims from TDX hardware evidence [@intel-trustauthority-client]. Users must register with the trustauthority service to be able to create API keys.

The CLI client runs on the guest VM, and it needs to communicate with the quote generation service running on the host. This is/was discussed in Hardware Setup and CVM setup. The client is configured by writing a JSON file

```json
{
  "trustauthority_url": "https://portal.eu.trustauthority.intel.com",
  "trustauthority_api_url": "https://api.eu.trustauthority.intel.com",
  "trustauthority_api_key": "<api key hash>"
}
```

Once the API keys are generated and the client is configured, it can be used to generate an attestation token
```bash
trustauthority-cli token -c ~/trustauthority_config.json
```
The token is a JWT token. It is base64 encoded and it contains three fields separated by `.`, header, payload and signature. It's written to stdout by default. The `trustauthority-cli` also provides functionality to verify the token with the trustauthority portal
```bash
trustauthority-cli verify -c ~/trustauthority_config.json -t $TOKEN
```
with the attestation token stored in `$TOKEN`.

Alternatively, the token can be decoded and verified with the [FRIDGE verification app](https://github.com/alan-turing-institute/FRIDGE-attestation/tree/main/verification_app). The URL of the issuing certificate authority is written into the signature field of the token. The FRIDGE app reads it and verifies the token signature and validity window with the certifier. It then compares the verified claims in the token against a user provided rego policy.

The JWT format is widely used and a variety of tools for decoding the token are available, such as https://jwt.io and https://pypi.org/project/jwt/.

## GPU Attestation

The [Nvidia Attestation SDK](https://github.com/NVIDIA/attestation-sdk) is an open source project for implementing and validating TEEs on Nvidia hardware. It provides C and Rust APIs and a CLI (`nvattest`) for generating and verifying attestation claims from a Nvidia GPU.

```bash
root@td-guest:~# nvattest attest --device gpu --verifier remote --relying-party-policy ./nvidia_policy.rego
2026-11-02 17:27:03.553 [attestation.cpp:278 attest_device] [info] Attesting GPUs
2026-11-02 17:27:04.627 [attestation.cpp:306 attest_device] [info] Relying party policy ACCEPTED attestation results
Devices:
- Device 0:
    Device Type: gpu
    Hardware Model: GB20X
    UEID: 675791391367096802304105717460824276061827055597
    VBIOS Version: 98.02.8D.00.01
    Driver Version: 615.71.09
    Measurement Result: success
    Attestation Report Cert Chain:
        Status: valid, OCSP: good
        Expires: 9999-12-31T23:59:59Z
    Driver RIM Cert Chain:
        Status: valid, OCSP: good
        Expires: 2028-09-03T21:06:57Z
    VBIOS RIM Cert Chain:
        Status: valid, OCSP: good
        Expires: 2027-08-26T10:19:38Z
- Device 1:
    Device Type: gpu
    Hardware Model: GB20X
    UEID: 365541325008625676674505745672393424310564038744
    VBIOS Version: 98.02.8D.00.01
    Driver Version: 615.71.09
    Measurement Result: success
    Attestation Report Cert Chain:
        Status: valid, OCSP: good
        Expires: 9999-12-31T23:59:59Z
    Driver RIM Cert Chain:
        Status: valid, OCSP: good
        Expires: 2028-09-03T21:06:57Z
    VBIOS RIM Cert Chain:
        Status: valid, OCSP: good
        Expires: 2027-08-26T10:19:38Z
```

Once the GPU has passed attestation, it must be set to ready state before running workloads
```bash
nvidia-smi conf-compute srs 1 # Set GPU in ready state
```
