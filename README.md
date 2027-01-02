# Awesome Confidential Computing [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources on Confidential Computing: protecting data while it is in use with hardware-based Trusted Execution Environments (TEEs).

Hardware, operating systems, open-source software, attestation, confidential AI, security research and cloud offerings, in one place. New to the topic? Begin with [Start Here](#start-here).

## Contents

- [Start Here](#start-here)
- [Big Picture](#big-picture)
- [Overview](#overview)
- [Hardware](#hardware)
- [Operating Systems](#operating-systems)
- [Open-Source Software Stack](#open-source-software-stack)
- [Attestation](#attestation)
- [Confidential AI](#confidential-ai)
- [Security Threats and Vulnerabilities](#security-threats-and-vulnerabilities)
- [Products and Offerings](#products-and-offerings)
- [Academic Papers](#academic-papers)
- [Related Lists and Community](#related-lists-and-community)
- [Contributing](#contributing)

## Start Here

- 📖 **[Confidential Computing: A Practical Deep Dive](https://cc-book.github.io/cc-book/)** - Online book on TEEs, remote attestation, AMD SEV-SNP, Intel TDX, confidential VMs, Confidential Containers and confidential GPUs, with hands-on Kubernetes and Azure labs.
- [Understanding a Confidential Computing Solution](https://pradiptabanerjee.medium.com/understanding-a-confidential-computing-solution-a50c77bf7122?source=friends_link&sk=39195669d6d71c7425e921e085d7e941) - A mental model of the parts of a confidential computing solution and how they fit together.
- [Confidential Computing Overview and Use Cases](https://confidentialcomputing.io/wp-content/uploads/sites/85/2021/03/confidentialcomputing_outreach_whitepaper-8-5x11-1.pdf) - Introductory white paper from the Confidential Computing Consortium (CCC).

## Big Picture

Confidential computing protects your workload from unauthorized entities: the host or hypervisor, system administrators, service providers, other VMs and other processes on the host.

![A VM inside a TEE, with access from the system admin, an unauthorized third party, the hypervisor, the host, other VMs and other processes blocked](./images/cc.png)

A Trusted Execution Environment (TEE) is at the heart of a confidential computing solution. A TEE is a secure, isolated environment provided by confidential computing (CC) enabled hardware. It prevents unauthorized access to, or modification of, applications and data while they are in use.

The diagram below gives a logical view of a confidential computing solution. Use it as a mental model: each layer maps to a section of this list ([Hardware](#hardware), [Operating Systems](#operating-systems), [Software Stack](#open-source-software-stack) and [Attestation](#attestation)).

![Layers of a confidential computing solution: hardware with CC support, OS or hypervisor with CC support, the CC software stack and confidential apps, plus CC services such as attestation and key management, on-prem or in a public cloud](./images/cc-solution.png)

Source: [Understanding a confidential computing solution](https://pradiptabanerjee.medium.com/understanding-a-confidential-computing-solution-a50c77bf7122?source=friends_link&sk=39195669d6d71c7425e921e085d7e941)

## Overview

- [Process-Based and VM-Based TEEs](https://next.redhat.com/2019/12/02/current-trusted-execution-environment-landscape/) - The two main TEE models and the hardware that implements them.
- [Confidential Computing Consortium – White Papers and Reports](https://confidentialcomputing.io/resources/white-papers-reports/) - Includes the CCC / Linux Foundation adoption studies.

## Hardware

- [AMD SEV / SEV-SNP](https://www.amd.com/en/developer/sev.html) - Confidential VMs on AMD EPYC processors.
- [ARM TrustZone](https://www.arm.com/technologies/trustzone-for-cortex-a) - Hardware-isolated secure world on Arm Cortex-A processors.
- [ARM Confidential Compute Architecture (CCA)](https://www.arm.com/architecture/security-features/arm-confidential-compute-architecture) - Confidential VMs ("Realms") on Armv9-A.
- [IBM Secure Execution](https://www.ibm.com/docs/en/linux-on-systems?topic=linux-components) - Confidential VMs on IBM Z and LinuxONE.
- [IBM Protected Execution Facility (PEF)](https://github.com/open-power/ultravisor) - Secure VMs on IBM Power, enforced by the Ultravisor firmware.
- [Intel SGX](https://www.intel.com/content/www/us/en/developer/tools/software-guard-extensions/overview.html) - Process-based enclaves.
- [Intel TDX](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-trust-domain-extensions.html) - Confidential VMs ("Trust Domains") on Intel Xeon processors.
- [NVIDIA H100/H200 Confidential Computing](https://www.nvidia.com/en-us/data-center/solutions/confidential-computing/) - GPU TEE that extends a confidential VM to the GPU.
- [RISC-V CoVE (Confidential VM Extension)](https://github.com/riscv-non-isa/riscv-ap-tee) - Specification for confidential VMs on RISC-V.

## Operating Systems

Linux kernel documentation for each TEE:

- [AMD SEV](https://docs.kernel.org/virt/kvm/x86/amd-memory-encryption.html)
- [ARM CCA](https://docs.kernel.org/arch/arm64/arm-cca.html)
- [IBM PEF](https://docs.kernel.org/arch/powerpc/ultravisor.html)
- [Intel SGX](https://docs.kernel.org/arch/x86/sgx.html)
- [Intel TDX](https://docs.kernel.org/arch/x86/tdx.html)

## Open-Source Software Stack

- [CNCF Confidential Containers](https://github.com/confidential-containers) - Run unmodified containers in confidential VMs on Kubernetes.
- [C8s](https://github.com/confidential-dot-ai/confidential-kubernetes) - Open-source confidential Kubernetes: runs Kubernetes workloads inside hardware-backed TEEs.
- [Libkrun](https://github.com/libkrun/libkrun#variants) - Library-based VMM, with variants for AMD SEV and Intel TDX.
- [Apache Teaclave](https://github.com/apache/teaclave) - Universal secure computing platform.
- [SCONE](https://sconedocs.github.io) - Run containers in Intel SGX enclaves.
- [Gramine Library OS](https://github.com/gramineproject/gramine) - Run unmodified Linux applications in Intel SGX enclaves.
- [EGo](https://github.com/edgelesssys/ego) - Build confidential apps for Intel SGX in Go.
- [Enarx](https://github.com/enarx/enarx) - Run WebAssembly workloads in TEEs.
- [Microsoft Confidential Consortium Framework (CCF)](https://github.com/microsoft/CCF) - Build confidential, highly available multi-party services.
- [MarbleRun](https://github.com/edgelesssys/marblerun) - Control plane for confidential microservices on Kubernetes.
- [Occlum Library OS](https://github.com/occlum/occlum) - Memory-safe, multi-process library OS for Intel SGX.
- [Open Enclave SDK](https://github.com/openenclave/openenclave) - SDK to build enclave applications in C and C++.
- [Hypervisor (ARM64 S-EL2 SPMC)](https://github.com/willamhou/hypervisor) - ARM64 Type-1 bare-metal hypervisor and S-EL2 SPMC in `no_std` Rust, with FF-A v1.1 memory sharing that can coexist with pKVM.
- [ST-DP](https://github.com/Secure-RADS/st-dp) - Research prototype for attested, auditable GDPR personal data processing on AWS Nitro Enclaves with KMS-gated decryption, `nsjail` sandboxing, and queryable access logs.

## Attestation

- [Remote ATtestation procedureS (RATS) Architecture – RFC 9334](https://www.rfc-editor.org/rfc/rfc9334.html) - IETF reference architecture and terminology for remote attestation.
- [Understanding the Attestation Process](https://pradiptabanerjee.medium.com/understanding-attestation-process-in-a-confidential-computing-solution-ef8f876f34eb) - How remote attestation works in a confidential computing solution.
- [An Exploratory Study of Attestation Mechanisms for TEEs (SysTEX 2022)](https://systex22.github.io/papers/systex22-final79.pdf) - Compares attestation in Intel SGX, Arm TrustZone, AMD SEV and emerging RISC-V TEEs.
- [Trustee](https://github.com/confidential-containers/trustee) - Remote attestation and secret delivery services from Confidential Containers.
- [Veraison](https://github.com/veraison) - Open-source attestation verification (CCC project).
- [Keylime](https://github.com/keylime/keylime) - TPM-based remote attestation (CNCF project).
- [Azure Attestation](https://docs.microsoft.com/en-us/azure/attestation/overview) - Microsoft's managed service that verifies TEE evidence and issues attestation tokens.
- [Intel Trust Authority](https://www.intel.com/content/www/us/en/security/trust-authority.html) - Intel's attestation service for Intel TDX, Intel SGX and NVIDIA GPUs.
- [IETF CoRIM - Concise Reference Integrity Manifest](https://datatracker.ietf.org/doc/draft-ietf-rats-corim/) - Format for the reference values and endorsements that a verifier compares evidence against.
- [ARM CCA Attestation Token Specification](https://datatracker.ietf.org/doc/draft-ffm-rats-cca-token/) - Format of the attestation token for Arm CCA platforms and Realms.
- [Intel CoRIM Profile for Remote Attestation](https://datatracker.ietf.org/doc/draft-cds-rats-intel-corim-profile/) - CoRIM extensions for Intel TEE reference values.
- [voltage-verify](https://github.com/VoltageGPU/voltage-verify) - Tenant-side verifier for Intel TDX quotes and NVIDIA GPU attestation tokens, online or offline, with dated evidence bundles from 8x H100 and 8x H200 nodes.
- [aws-nitro-attestation-verifier](https://github.com/prdai/aws-nitro-attestation-verifier) - Go reference implementation for AWS Nitro Enclaves remote attestation, covering enclave NSM document generation, EC2 vsock relay, and client-side certificate chain, COSE signature, nonce, and PCR verification.

## Confidential AI

### Background

- [NVIDIA Confidential Computing for Secure AI](https://developer.nvidia.com/blog/confidential-computing-on-h100-gpus-for-secure-and-trustworthy-ai/) - How H100 GPUs protect AI models and data while in use.
- [NVIDIA Secure AI Whitepaper (Blackwell and Hopper)](https://docs.nvidia.com/nvidia-secure-ai-with-blackwell-and-hopper-gpus-whitepaper.pdf) - Confidential computing architecture and attestation on NVIDIA Hopper and Blackwell GPUs.
- [Google Confidential Accelerators for AI Workloads](https://cloud.google.com/blog/products/identity-security/how-confidential-accelerators-can-boost-ai-workload-security) - Running AI workloads on Google Cloud confidential VMs with attached GPUs.
- [Red Hat: AI Inference with Confidential Computing](https://next.redhat.com/2025/10/23/enhancing-ai-inference-security-with-confidential-computing-a-path-to-private-data-inference-with-proprietary-llms/) - Protecting private data and proprietary LLMs during inference.
- [Red Hat: Confidential Containers with NVIDIA Accelerated Computing](https://www.redhat.com/en/blog/ai-meets-security-poc-run-workloads-confidential-containers-using-nvidia-accelerated-computing) - Proof of concept that runs AI workloads in Confidential Containers on NVIDIA GPUs.
- [OpenAI's Private Inference, Explained](https://www.grep.tips/articles/openai-private-inference-explained) - Plain-language read of what OpenAI's confidential inference seals, and the limits in its white paper.
- [I ❤ PETs (Confidential RAG)](https://i-love-pets.github.io/pet-architectures/confidential-rag/) - A worked design for running retrieval-augmented generation in a TEE, with attestation, document access controls, and logging limits.

### Tools and Services

- [Arcium Blackthorn](https://docs.arcium.com/blackthorn) - OpenAI-compatible inference API on attested NVIDIA GPUs, using multi-party computation or Intel TDX depending on the model.
- [CIFER](https://cifer.network/) - Zero-key post-quantum encryption infrastructure (NIST FIPS 203 ML-KEM-768 and AES-256-GCM) that shards private keys across TEE enclave clusters via threshold cryptography, with an open-source SDK ([cifer-sdk](https://github.com/cifer-security/cifer-sdk)).
- [Confidential AI](https://confidential.ai) - Private, verifiable AI inference, agents and training. Hosted and self-hosted.
- [Confidential Inference Directory](https://confidentialinference.net/) - Compare TEE-based AI inference providers by models, pricing and live attestation evidence.
- [Decision Models](https://decisionmodels.io/tee) - Hosted decision-model API; REAX 1.5 serves text and image requests exclusively on attested TEE hardware in the EU.
- [dstack](https://github.com/Dstack-TEE/dstack) - Deploy containerized apps into TEEs.
- [Inference Watch](https://inference.watch/?tee=1) - Live telemetry tracker for decentralized confidential AI inference networks (Phala, Tinfoil, Confidential AI, NEAR AI, Oasis, 0G, Arcium) showing TEE attestation status, model pricing, and 24h usage.
- [Morse Private Inference](https://trymorse.ai/inference) - OpenAI-compatible API behind attested AWS Nitro Enclaves; check the running enclave against [published releases](https://github.com/trymorse/morse-enclave) with `npx @askmorse/verify inference.trymorse.ai`.
- [Private Mode AI](https://www.privatemode.ai/) - End-to-end encrypted generative AI service.
- [SayGm](https://saygm.com) - OpenAI-compatible gateway to Claude, GPT and open-weight models that routes prompts through Intel TDX.
- [SealedIn](https://sealedin.ai/) - Attested LLM API gateway in Intel TDX in front of GPU enclaves.
- [Super Protocol](https://superprotocol.com) - Hardware-attested execution of AI workloads in CPU and GPU TEEs for regulated industries.
- [Tinfoil](https://tinfoil.sh/) - Verifiable secure enclaves for AI.
- [venice-e2ee-proxy](https://github.com/AxLabs/venice-e2ee-proxy) - Local proxy that adds end-to-end encryption with verified TEE attestation (Intel TDX + NVIDIA GPU) to Venice.ai API calls from any OpenAI-compatible client.

## Security Threats and Vulnerabilities

### Side-Channel and Physical Attacks

- [TEE.Fail](https://tee.fail/) - DDR5 memory bus attack on Intel SGX/TDX and AMD SEV-SNP (2025).
- [BadRAM](https://badram.eu/) - Rogue memory modules that break AMD SEV-SNP.
- [Heracles](https://heracles-attack.github.io/Heracles-CCS2025.pdf) - Chosen-plaintext attack on AMD SEV-SNP (CCS 2025).
- [CounterSEVeillance](https://www.researchgate.net/publication/390109557_CounterSEVeillance_Performance-Counter_Attacks_on_AMD_SEV-SNP) - Performance-counter attacks on AMD SEV-SNP.

### Attack Surveys and Analysis

- [A Survey of RISC-V Secure Enclaves and TEE Vulnerabilities (2025)](https://www.mdpi.com/2079-9292/14/21/4171)
- [TEE Security Analysis - Trust Issues in Execution Environments](https://libroot.org/posts/trusted-execution-environments)

## Products and Offerings

### Cloud Providers

- [AWS Nitro Enclaves](https://docs.aws.amazon.com/enclaves/latest/user/nitro-enclave.html)
- [Azure Confidential Computing](https://azure.microsoft.com/en-us/solutions/confidential-compute/#products)
- [Google Cloud Confidential Computing](https://cloud.google.com/confidential-computing)
- [IBM Cloud Confidential Computing](https://www.ibm.com/cloud/confidential-computing)
- [Red Hat Confidential Containers](https://www.redhat.com/en/blog/learn-about-confidential-containers)

### Other Offerings

- [Acurast](https://acurast.com/) - Confidential compute on smartphone TEEs.
- [Hippius Confidential Compute](https://hippius.com/confidential-compute) - Linux VMs, managed PostgreSQL, Kubernetes and GitHub Actions runners in AMD SEV-SNP confidential VMs; the disk unlocks only after attestation succeeds.
- [VoltageGPU](https://voltagegpu.com/confidential-compute) - H100, H200 and RTX PRO 6000 Blackwell VMs in Intel TDX trust domains, with tenant-verifiable TDX and GPU attestation.
- [ISV Offerings](https://www.ventureradar.com/keyword/Confidential%20Computing) - Directory of confidential computing companies.

### Market and Adoption Studies

- [IDC Spotlight: Confidential Computing Use Is Growing](https://my.idc.com/getdoc.jsp?containerId=US52508524)
- [IDC Research: Confidential Computing as a Strategic Imperative (2025)](https://confidentialcomputing.io/wp-content/uploads/sites/10/2025/11/US53866125.pdf)

## Academic Papers

- [SCONE: Secure Linux Containers with Intel SGX (OSDI 2016)](https://www.usenix.org/system/files/conference/osdi16/osdi16-arnautov.pdf)
- [Keystone: An Open Framework for Architecting TEEs (EuroSys 2020)](https://arxiv.org/abs/1907.10119)
- [CoVE: Confidential Computing on RISC-V Platforms](https://arxiv.org/abs/2304.06167)
- [virtCCA: Virtualized ARM CCA with TrustZone](https://arxiv.org/abs/2306.11011)
- [PORTAL: Fast Device Access with ARM CCA (2025)](https://taesoo.kim/pubs/2025/sang:portal.pdf)
- [GATOR-V: Production-Grade TEE for RISC-V](https://www.researchgate.net/publication/398472509_GATOR-V_Accelerating_the_RISC-V_Confidential_Computing_Ecosystem_with_a_Production-Grade_TEE)
- [NVIDIA GPU Confidential Computing Demystified](https://arxiv.org/html/2507.02770v1)
- [Confidential Computing across Edge-to-Cloud for ML: A Survey](http://arxiv.org/abs/2307.16447)
- [Survey of Research on Confidential Computing (IET 2024)](https://ietresearch.onlinelibrary.wiley.com/doi/full/10.1049/cmu2.12759)
- [Privacy-Preserving Decentralized AI with Confidential Computing](https://arxiv.org/html/2410.13752v1)
- [Efficient Privacy-Preserving ML with Lightweight TEE (PETS 2024)](https://petsymposium.org/popets/2024/popets-2024-0119.pdf)

## Related Lists and Community

- [Awesome SGX Open Source](https://github.com/Maxul/Awesome-SGX-Open-Source) - Open-source projects that use Intel SGX.
- [Awesome SGX](https://github.com/Jim8y/awesome-sgx) - Intel SGX papers, tools and other resources.
- [Intel Confidential Computing Zoo](https://github.com/intel/confidential-computing-zoo) - Reference solutions for confidential computing on Intel platforms.
- [Confidential Computing Consortium on GitHub](https://github.com/confidential-computing) - The CCC's governance, glossary and landscape repositories.
- [Confidential Computing Summit](https://www.confidentialcomputingsummit.com/) - Industry conference on confidential computing.

## Contributing

Contributions are welcome! Read the [contribution guidelines](CONTRIBUTING.md) first.
