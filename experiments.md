---
title: Confidential Computing Experiments
abstract: |
  A report on deploying a confidential computing system on local CPU/GPU hardware hosted by UCL ARC.
authors:
  - name: Tuomas Koskela
    orcid: 0000-0002-5813-6539
  - name: James Legg
  - name: Jim Madge
    orcid: 0000-0001-6044-164X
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

We use a system "Airy" hosted in UCL ARC's ["Contender" testbed](https://www.ucl.ac.uk/research-innovation/advanced-research-computing/platforms-and-services/here-now-new-platforms).
The system is a HPE ProLiant DL380a Gen12 server with two Intel Xeon 6517P Granite Rapids CPUs with 16 cores each and 256 GB total memory, and full support for both Intel SGX and TDX security extensions.
It has four Nvidia RTX PRO 6000 Blackwell Server Edition GPUs, connected by PCIe switches with two GPUs per CPU socket. Each GPU is in its own IOMMU group and can be passed through to a VM on its own.

## Hardware Setup

The Airy host was running AlmaLinux 10.2 with kernel version 6.12.0 EL10.2.
The virtualisation is done with libvirt 11.10.0 and QEMU/KVM 10.1.0.
The host NVIDIA driver was open driver 615.71.10 with CUDA 13.4. We found [not all NVIDIA driver versions have support for confidential computing](https://docs.nvidia.com/attestation/advanced-documentation/latest/attestation-troubleshooting-guide/attestation_troubleshooting_guide_common.html). The supporting drivers are listed at [rim.attestation.nvidia.com](https://rim.attestation.nvidia.com/v1/rim/ids) under the label `NV_GPU_CC_DRIVER`. Care must be taken in choosing which driver version to install.

### Attestation Services

The Confidential Guest uses attestation services running on the host to turn the TDX report into a signed quote for [CPU attestation](#sec-cpu-attestation). Two services were set up on the Airy host following [Intel's TDX Enabling Guide](https://cc-enabling.trustedservices.intel.com/intel-tdx-enabling-guide/02/infrastructure_setup/).

1. PCCS (Provisioning Certificate Caching Service) keeps a local cache of Intel's certificates and related data, which the quote service needs to build a CPU attestation quote.
    It is enabled at boot and listens on the default port, so only processes on the host can reach it.
    An API subscription key from Intel's Provisioning Certificate Service was required to setup and configure PCCS.

1. QGS (Quote Generation Service) opens a socket in `/var/run/tdx-qgs/qgs.socket` and the TDX launch script connects the guest to this socket.
    A quote requested inside the guest goes through QEMU to QGS, which signs it using an attestation key certificied by a certificate fetched from PCCS.

### Enabling CPU Confidential Computing mode

Confidential computing mode was enabled by switching on TDX in the server's BIOS. On boot the firmware loads Intel's TDX module. The AlmaLinux 10.2 kernel then boots with `kvm_intel.tdx=Y` and starts the TDX module.

The relevant settings in the HPE BIOS were:

- TDX and SEAM `on`
- TDX keys 32 (TME-MT keys 31)
- SGX `on` with a 2 GB PRMRR
- TXT `off`
- Secure Boot `off`

### Enabling GPU Confidential Computing mode

Once TDX was enabled, the GPU CC mode was switched on from the host with the [`nvidia_gpu_tools.py`](https://github.com/NVIDIA/gpu-admin-tools/blob/main/nvidia_gpu_tools.py) script found in the public [NVIDIA gpu-admin-tools repository](https://github.com/NVIDIA/gpu-admin-tools) on GitHub. The CC mode is set by the host, but the GPU must be set into the ready state by the guest, once the [GPU attestation](#sec-gpu-attestation) is complete .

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

The memory of a non-confidential virtual machine is by default accessible by the host operating system.
We have shown that a confidential virtual machine blocks the access by encrypting the guest's memory from the host.

This can be demonstrated by injecting a marker string into the VMs memory, for example,  by declaring a variable in the python interpreter on the guest.

We attempted to read the memory of our confidential and non-confidential guests.
Each guest has a monitoring socket that is assigned in the `qemu` launch command by a flag,

```console
$ qemu-system-x86-64
…
-monitor unix:/tmp/gpuA-monitor.sock,server,nowait
…
```

We injected a unique marker string into each VMs memory through the `python` interpreter,

```python
>>> import time;str = 'MARKER_STRING_14DEC';time.sleep(3600)
```

and used the monitor socket to dump each VM's memory to file,

```console
$ echo "dump-guest-memory /path/to/guest_memory.elf" | socat - UNIX-CONNECT:/tmp/gpuA-monitor.sock
```

#### Results

Using `grep` with the `-c` option counts the occurrences of the marker string in the memory dump.

For the non-confidential VM,

```console
$ grep -aoc MARKER_STRING_14DEC notdx_guest_memory.elf
27
```

And for the confidential VM,

```console
$ grep -aoc MARKER_STRING_14DEC tdx_guest_memory.elf
0
```

confirming that the marker string cannot be read in plaintext.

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

:::{table} Benchmark results
:label: tab-bench
Benchmark                                                                                                                                | Metric                             | Host (bare metal) | Non-CC VM                   | TDX guest (CC on) | Non-CC VM / host | CC / non-CC VM
--                                                                                                                                       | --                                 | --                | --                          | --                | --               | --
[STREAM (Nvidia)](https://docs.nvidia.com/nvidia-hpc-benchmarks/index.html)                                                              | Copy (GB/s)                        | 1,477.1           | 1,469.2                     | 1,468.6           | 0.99             | 1.00
[STREAM (Nvidia)](https://docs.nvidia.com/nvidia-hpc-benchmarks/index.html)                                                              | Scale (GB/s)                       | 1,477.3           | 1,468.7                     | 1,469.8           | 0.99             | 1.00
[STREAM (Nvidia)](https://docs.nvidia.com/nvidia-hpc-benchmarks/index.html)                                                              | Add (GB/s)                         | 1,500.6           | 1,490.4                     | 1,489.8           | 0.99             | 1.00
[STREAM (Nvidia)](https://docs.nvidia.com/nvidia-hpc-benchmarks/index.html)                                                              | Triad (GB/s)                       | 1,501.3           | 1,482.6                     | 1,489.3           | 0.99             | 1.00
[nvbandwidth](https://github.com/NVIDIA/nvbandwidth)                                                                                     | H→D memcpy, CE (GB/s)              | 54.7              | 54.7                        | 6.61              | 1.00             | 0.121
[nvbandwidth](https://github.com/NVIDIA/nvbandwidth)                                                                                     | D→H memcpy, CE (GB/s)              | 56.5              | 56.5                        | 7.28              | 1.00             | 0.129
[nvbandwidth](https://github.com/NVIDIA/nvbandwidth)                                                                                     | Device-local copy, CE (GB/s)       | 730.0             | 730.3                       | 728.9             | 1.00             | 1.00
[nvbandwidth](https://github.com/NVIDIA/nvbandwidth)                                                                                     | Device-local copy, SM (GB/s)       | 720.9             | 719.7                       | 718.0             | 1.00             | 1.00
[nvbandwidth](https://github.com/NVIDIA/nvbandwidth)                                                                                     | Device-local copy, TMA (GB/s)      | 731.9             | 732.7                       | 731.6             | 1.00             | 1.00
[nvbandwidth](https://github.com/NVIDIA/nvbandwidth)                                                                                     | Device-local read-only, SM (GB/s)  | 1,539.8           | 1,539.8                     | 1,540.9           | 1.00             | 1.00
[nvbandwidth](https://github.com/NVIDIA/nvbandwidth)                                                                                     | Device-local write-only, SM (GB/s) | 1,477.7           | 1,484.4                     | 1,435.0           | 1.00             | 0.97
[sciml-bench dms_structure](https://github.com/stfc-sciml/sciml-bench/blob/master/sciml_bench/docs/markdown/benchmarks/dms_structure.md) | Time (s), mean ± sd, n=3           | 21.84 ± 0.19      | 22.85 ± 0.39                | 32.61 ± 0.92      | 1.05             | 1.43
[sciml-bench dms_structure](https://github.com/stfc-sciml/sciml-bench/blob/master/sciml_bench/docs/markdown/benchmarks/dms_structure.md) | Accuracy (%), mean ± sd, n=3       | 79.6 ± 0.6        | 79.9 ± 1.0                  | 79.3 ± 1.3        | ~1               | ~1
[sciml-bench em_denoise](https://github.com/stfc-sciml/sciml-bench/blob/master/sciml_bench/docs/markdown/benchmarks/em_denoise.md)       | Time (s), mean ± sd, n=3           | 21.80 ± 0.03      | 23.80 ± 3.79 (median 21.70) | 26.21 ± 0.51      | 1.00             | 1.21
[sciml-bench em_denoise](https://github.com/stfc-sciml/sciml-bench/blob/master/sciml_bench/docs/markdown/benchmarks/em_denoise.md)       | MSE, mean ± sd, n=3                | 0.017 ± 0.00008   | 0.017 ± 0.00027             | 0.017 ± 0.00025   | 1.00             | 1.00
[BCN20000 training](https://github.com/imatge-upc/BCN20000/tree/main)                                                                    | Step time (ms), n=5                |                   | 166.72 ± 13.86              | 104.55 ± 5.98     |                  | 1.59 |
[BCN20000 training](https://github.com/imatge-upc/BCN20000/tree/main)                                                                    | Gpu compute (ms), n=5              |                   | 80.46 ± 6.15                | 55.30 ± 2.02      |                  | 1.45 |
[BCN20000 training](https://github.com/imatge-upc/BCN20000/tree/main)                                                                    | Data data loading(ms), n=5         |                   | 85.78 ± 7.71                | 48.71 ± 3.89      |                  | 1.76 |
[BCN20000 training](https://github.com/imatge-upc/BCN20000/tree/main)                                                                    | Samples per sec, n=5               |                   | 386.13 ± 34.06              | 613.79 ± 35.57    |                  | 0.63 |
:::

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

(sec-cpu-attestation)=
#### CPU Attestation

An attestation report (with a fresh collection of attention evidence) was requested with the command,

```console
# trustauthority-cli token -c ./trustauthority_config.json > token.jwt
```

The report provided as a [JWT](https://www.jwt.io/introduction#what-is-json-web-token).
The JWT includes a payload, containing the attestation report claims as JSON, and a signature which can be used to verify the report.

::::{dropdown} Token Payload
(code-tdx-attestation-report)=
:::{literalinclude} tdx_token_payload.json
:language: json
:filename: false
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

(sec-gpu-attestation)=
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
:::{literalinclude} nvgpu_token_payloay.json
:language: json
:filename: false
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
$ trustauthority-cli verify --config ./trustauthority_config.json --token $(cat token_nvgpu.jwt)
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

### Workload

The BCN20000 training example [used in benchmarking](#sec-exp-exp-bench-workloads) was chosen as a representative sensitive data workload.
It is a reasonably complicated machine learning problem, training an image classification model.
The dataset, is public, but consists of images of skin lesions making it a good analogue to sensitive medical imaging data.

#### Data Movement

The data set was copied to the TEE from a Turing managed device using [rsync](https://rsync.samba.org/).
The data is copied over SSH, and so is encrypted, protecting the data against interception.

```console
$ rsync -az --info=progress2 bcn_20k <user>@<tee>:~/
```

#### Code and Dependencies

The [BCN 20000 project](https://github.com/imatge-upc/BCN20000/tree/main) was cloned using git,

```console
$ git clone https://github.com/imatge-upc/BCN20000.git
```

In order to support the more recent Python and CUDA versions on the TEE relative to those in the BCN 20000 publication @hernandezperez-bcn, exact versions were removed from the requirements file,

```none
# requirement.txt
torch
numpy
torchvision
pandas
scikit-learn
tqdm
opencv-python
wandb
```

```console
$ python3 -m venv ./venv
$ source ./venv/bin/activate
$ pip install -r requirements.txt
```

::::{dropdown} Python Depenedencies
:::{literalinclude} freeze.txt
:filename: false
:::
::::

#### Training

Training was conducted using the example script and data split in the [BCN 20000 repository](https://github.com/imatge-upc/BCN20000/tree/main).
Training was started from the [ResNet-50](https://huggingface.co/microsoft/resnet-50) model using the default learning and regularisation rates.

```console
$ python ./main_cval.py --train_csv ./ --data_dir ./bcn_20k/ --model_name res50
```

::::{dropdown} Training Log
:::{literalinclude} log.txt
:filename: false
:::
::::

#### Results

[](#tab-results) shows the loss and validation for the final set of weights for each of the five data splits.
Each case indicates overfitting as the accuracy for the training data is significantly higher than the accuracy for the validation data.

:::{table} Training results for each split of the BCN 20000 data set showing loss and accuracy for the training and validation data.
:label: tab-results
| split | epochs | training loss | training accuracy | validation loss | validation accuracy |
|-------|--------|---------------|-------------------|-----------------|---------------------|
| 0     | 63     | 0.3069        | 0.902             | 0.7275          | 0.729               |
| 1     | 73     | 0.3067        | 0.905             | 0.6381          | 0.772               |
| 2     | 77     | 0.2683        | 0.919             | 0.7367          | 0.764               |
| 3     | 47     | 0.331         | 0.887             | 0.8313          | 0.675               |
| 4     | 81     | 0.2649        | 0.918             | 0.7043          | 0.759               |
:::

The resulting model weights were copied back to the Turing managed device using rsync,

```console
$ rsync -az --info=progress2 <user>@<tee>:~/BCN20000/saved_models ./
```

These weights could then be used for inference inside a TRE, or be sent for output checking to be considered for public release.

### Conclusions

The trial of using a remote TEE as part of a TRE was mostly successful.
In particular, we found that with modern hardware provisioning CVMs is viable for a typical research organisation of HPC provider.
Furthermore, with compatible hardware, we are able to use GPUs within CVMs enabling modern data science and AI workloads.
There is a measurable [loss of performance](#sec-exp-exp-bench-results), strongly dependent on the workload but typically less than 2x in our tests.
This is likely an acceptable compromise for TREs considering TEEs enable strong guarantees of confidentiality from the host and efficient sharing of high performance compute resources between organisations.

However, there were some shortcomings in our approach.
The attestation process we performed was manual and relied on a person, with a administrator account, performing tasks on the guest, then reviewing the report.
A clear improvement would be to automate the requesting and handling of attestation reports, including admitting or removing CVMs from the TRE based on their report's appraisal.
We implemented such a system in our [proof of concept](./proof_of_concept.md).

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
