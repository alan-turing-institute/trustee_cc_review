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
---

## System Overview

We use a system "Airy" hosted in UCL ARC's "Contender" testbed [@arc-contender]. The system has a Intel Xeon 6517P Grantie Rapids CPU with full support for both Intel SGX and TDX security extensions. It has four NVIDIA RTX PRO 6000 Blackwell Server Edition GPUs, connected via a PCIe bridge.

## Hardware Setup

## Confidential VM Setup

The lifecycle of a QEMU/KVM virtual machine configured with NVIDIA GPU passthrough was managed by scripts on the host. See `Usage` for details.

### VM Architecture

Both VMs are built on:
- **QEMU/KVM** hypervisor with KVM acceleration
- **q35** chipset (Intel platform)
- **4 vCPUs** and **64GB RAM**
- **OVMF/UEFI firmware** (Intel BIOS)
- **Virtio block storage** (ubuntu-gpuA.img image)
- **Cloud-init** seed image (td-guest-seed.img) for guest initialization
- **Virtio network** bridging to host (virbr0)

### Key Differences: TDX vs Non-TDX

#### TDX VM (`launch-gpuAB-vm.sh`)

| Feature | Configuration |
|---------|---|
| **Firmware** | Intel TDX BIOS (`OVMF.inteltdx.fd`) |
| **Memory Backend** | TDX-aware memory backend (`memory-backend-ram`) |
| **Machine Type** | `q35` with `confidential-guest-support=tdx` |
| **Encryption** | Full guest memory encryption via TDX |
| **Quote Generation** | Intel TDX Quote Generation Service socket support |
| **Status** | ✅ GPU detected and functional (verified with nvidia-smi) |

```bash
# TDX-specific options
-object '{"qom-type":"tdx-guest","id":"tdx",...}'
-machine q35,kernel_irqchip=split,confidential-guest-support=tdx,memory-backend=mem0
-bios /usr/share/edk2/ovmf/OVMF.inteltdx.fd
```

#### Non-TDX VM (`launch-notdx-gpuB-vm.sh`)

| Feature | Configuration |
|---------|---|
| **Firmware** | Standard OVMF firmware (CODE + VARS via pflash) |
| **Memory Backend** | Standard RAM backend (`memory-backend-ram`) |
| **Machine Type** | `q35` without confidential settings |
| **Encryption** | None (standard VM) |
| **Quote Generation** | Not supported |
| **Status** | ✅ GPU detected and functional (verified with nvidia-smi) |

```bash
# Standard VM configuration
-drive if=pflash,format=raw,readonly=on,file=/usr/share/edk2/ovmf/OVMF_CODE.fd
-drive if=pflash,format=raw,file=/usr/share/edk2/ovmf/OVMF_VARS.fd
```

### GPU Passthrough Configuration

Both VMs use identical GPU passthrough setup:

#### IOMMU & VFIO Configuration
```bash
-object iommufd,id=iommufd0                             # IOMMU Fd for device I/O management
-device pcie-root-port,id=proto_portB,...               # PCIe root port
-device vfio-pci,host=0001:b0:00.0,iommufd=iommufd0,... # Pass GPU at 0001:b0:00.0
```

#### GPU Details
- **Host PCI Address**: `0001:b0:00.0`
- **Device**: NVIDIA RTX PRO 6000 Blackwell Server Edition (GB202GL)
- **Driver**: vfio-pci (on host), NVIDIA proprietary driver (in guest)
- **Memory**: 97.8 GB VRAM (reported in guest)

A second GPU at `0001:ae:00.0` was not appearing to the host OS due to a hardware issue.

### Console & Monitoring

#### Monitor Socket
```bash
-monitor unix:/tmp/gpuA-monitor.sock,server,nowait
```
Allows interaction with QEMU monitor for VM control (power down, status checks, etc.).

**Note**: Guest VM name is `td-guest` internally and `gpuAM` in scripts.

#### Serial Console Log
```bash
-serial file:/var/log/gpuA-console.log
```
VM console output redirected to log file. Useful for debugging boot issues and driver initialization.

### Daemonization
```bash
-daemonize
```
VM runs in background after launch.

### Network Configuration

```bash
-netdev bridge,id=nic0_td,br=virbr0
-device virtio-net-pci,netdev=nic0_td,mac=52:54:00:12:34:56
```

- **Bridge**: libvirt default bridge (virbr0)
- **MAC Address**: 52:54:00:12:34:56
- **Driver**: Virtio network device (paravirtualized for performance)

### Storage Configuration

#### Root Filesystem
```bash
-drive file=/mnt/bigdisk/libvirt/images/ubuntu-gpuA.img,if=none,id=virtio-disk0
-device virtio-blk-pci,drive=virtio-disk0
```
- **Image**: Ubuntu guest filesystem
- **Location**: /mnt/bigdisk (high-capacity storage)
- **Driver**: Virtio block (paravirtualized)

#### Cloud-init Seed
```bash
-drive file=/mnt/bigdisk/libvirt/images/td-guest-seed.img,if=none,id=cloud-init,format=raw
-device virtio-blk-pci,drive=cloud-init
```
- **Image**: ISO 9660 cloud-init configuration
- **Purpose**: Guest initialization (hostname, networking, packages, kernel parameters)
- **Format**: Raw ISO image

### Usage

VMs are manipulated on the host by admin scripts listed above, run with sudo permission.

- **`launch-gpuAB-vm.sh`** — Launch a TDX (Trusted Domain Extension) protected VM with GPU passthrough
- **`launch-notdx-gpuB-vm.sh`** — Launch a standard (non-TDX) VM with GPU passthrough
- **`shutdown-gpuAB-vm.sh`** — Gracefully power down the running VM
- **`monitor-gpuAB-vm.sh`** — Enter qemu monitor shell
- **`dump-gpuAB-vm.sh`** — Dump VM memory to file
- **`status-gpuAB-vm.sh`** — Display VM status

#### Verify GPU in Guest
```bash
# Inside guest VM
nvidia-smi          # List GPU devices
nvidia-smi conf-compute -q # List confidential features
lspci | grep NVIDIA # Verify PCIe detection
dmesg | grep nvidia # Check driver initialization
```

### CPU Specification

```bash
-cpu host
```
Passthrough host CPU features directly to guest. Requires:
- Same CPU generation on host
- Nested virtualization support (for TDX)
- TDX CPU support (for TDX VMs)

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

## Guest Memory Access from Host

The memory of a non-confidential virtual machine is by default accessible by the host operating system. We have shown that a confidential virtual machine blocks the access by encrypting the guest's memory from the host.

This can be demonstrated by injecting a marker string into the VMs memory by e.g. declaring a variable in the python interpreter **on the VM**
```python
a = 'SECRET_MARKER_STRING'
```
**On the host**, we then connect to the unix monitor socket by
```bash
socat - UNIX_CONNECT:/path/to/monitor.sock
```
and dump the memory of the VM into a file
```bash
dump-guest-memory <dump_filename>
```
This results in a binary file we can search through for the marker string e.g.
```bash
grep -ao SECRET_MARKER_STRING <dump_filename>
```

## Example Workloads

### Notes

The guest VMs were meant to be connected to two RTX Pro 6000 GPUs. Due to a hardware fault in one of the GPUs, this had to be reduced to one GPU per VM.

### Workload Descriptions

[**STREAM (NVIDIA)**](https://docs.nvidia.com/nvidia-hpc-benchmarks/index.html) — The NVIDIA STREAM benchmark measures peak memory bandwidth by performing vector operations (copy, scale, add, and triad) on large arrays in GPU memory. This benchmark is compute-light and primarily stresses the GPU's internal memory subsystem, making it useful for evaluating on-device memory performance independent of host-device communication overhead.

[**nvbandwidth**](https://github.com/NVIDIA/nvbandwidth) — NVIDIA's nvbandwidth tool comprehensively measures GPU memory bandwidth and latency across multiple transfer paths: host-to-device (H→D), device-to-host (D→H), and device-local transfers. It supports different access patterns through compute engines (CE) and synchronous memory (SM) transfers, providing detailed profiling of PCIe and internal GPU bandwidth characteristics.

[**sciml-bench dms_structure**](https://github.com/stfc-sciml/sciml-bench/blob/master/sciml_bench/docs/markdown/benchmarks/dms_structure.md) — The dms_structure benchmark automates analysis of X-ray diffuse multiple scattering (DMS) patterns to classify material phases in condensed matter physics. It performs binary and multi-phase image classification using PyTorch with batch size 32 and 30 epochs, stressing the GPU with frequent data movement (8093 copies of 7.8 GB total).

[**sciml-bench em_denoise**](https://github.com/stfc-sciml/sciml-bench/blob/master/sciml_bench/docs/markdown/benchmarks/em_denoise.md) — The em_denoise benchmark improves signal-to-noise ratios in electron microscopy images using seven baseline denoising neural network models (U-Net, FFD-Net, etc.). Designed to enable low-dose experiments and improved time resolution in materials science, it uses PyTorch with batch size 128 and 2 epochs, with less frequent data movement (226 copies) despite larger total volume (8.4 GB).

[**BCN2000 training**](https://github.com/imatge-upc/BCN20000/tree/main) — The BCN20000 benchmark trains deep learning models (ResNet, EfficientNet) for dermoscopic skin lesion classification on a medical imaging dataset. This represents medical image analysis workloads with standard supervised learning training loops, measuring GPU throughput in iterations per second.

### Benchmark Results

Benchmark | Metric | Host (bare metal) | Non-CC VM | TDX guest (CC on) | Non-CC VM / host | CC / non-CC VM
-- | -- | -- | -- | -- | -- | --
[STREAM (NVIDIA)](https://docs.nvidia.com/nvidia-hpc-benchmarks/index.html) | Copy (GB/s) | 1,477.1 | 1,469.2 | 1,468.6 | 0.99 | 1.00
[STREAM (NVIDIA)](https://docs.nvidia.com/nvidia-hpc-benchmarks/index.html) | Scale (GB/s) | 1,477.3 | 1,468.7 | 1,469.8 | 0.99 | 1.00
[STREAM (NVIDIA)](https://docs.nvidia.com/nvidia-hpc-benchmarks/index.html) | Add (GB/s) | 1,500.6 | 1,490.4 | 1,489.8 | 0.99 | 1.00
[STREAM (NVIDIA)](https://docs.nvidia.com/nvidia-hpc-benchmarks/index.html) | Triad (GB/s) | 1,501.3 | 1,482.6 | 1,489.3 | 0.99 | 1.00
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