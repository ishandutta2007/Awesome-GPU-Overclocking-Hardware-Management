# ⚡ Awesome GPU Overclocking & Hardware Management

<p align="center">
  <img src="./assets/banner.svg" alt="Awesome GPU Overclocking & Hardware Management Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Aweoome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-GPU-Overclocking-Hardware-Management"><img src="https://img.shields.io/badge/Awesome-GPU--Overclocking-00f2fe?style=for-the-badge&logo=awesome" alt="Awesome List"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-GPU-Overclocking-Hardware-Management/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-GPU-Overclocking-Hardware-Management?style=for-the-badge&color=white" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-GPU-Overclocking-Hardware-Management/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-GPU-Overclocking-Hardware-Management?style=for-the-badge&color=white" alt="GitHub forks" /></a>
  <a href="https://github.com/ishandutta2007"><img src="https://img.shields.io/github/followers/ishandutta2007?style=for-the-badge&color=white" alt="GitHub followers" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-GPU-Overclocking-Hardware-Management/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="License"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

---

## 📖 Introduction & Overview

> **A comprehensive, curated directory of SaaS/commercial utilities and open-source GitHub projects for GPU overclocking, voltage-frequency (V/F) curve undervolting, hardware telemetry monitoring, custom fan curves, and GPU stress benchmarking.**

Whether tuning NVIDIA RTX, AMD Radeon, or Intel Arc graphics cards for competitive gaming, low-power silent workstation operation, or heavy AI/deep learning workloads, this guide tracks industry-standard proprietary software and active open-source alternatives.

### 🎯 Key Focus Areas
- ⚡ **Core & Memory Overclocking**: Frequency offsets, power limit unlocking, and voltage boost.
- ❄️ **Efficiency & Undervolting**: Fine-grained V/F curve optimization for reduced temperatures and higher sustained boost clocks.
- 📊 **Telemetry & OSD Overlays**: Real-time FPS, frame times, sensor thermals, wattage, and GPU compute utilization.
- 🌪️ **Acoustic & Fan Curves**: Zero-RPM fan control, multi-sensor fan curve smoothing, and case cooling orchestration.
- 🔥 **Stress Testing & Benchmarking**: OpenGL, Vulkan, and compute burn-in suites for rock-solid stability validation.

---

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS & Commercial Platforms](#️-saas--commercial-platforms)
- [💻 Open-Source GitHub Projects](#-open-source-github-projects)
- [🛠️ How to Contribute](#️-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)
- [💖 Support & Thank You](#-support--thank-you)

---

## 📊 Sector Overview & Market Dynamics

The global PC Hardware Enthusiast, GPU Tuning & Workstation Telemetry Software market is valued at approximately **$6.4B–$8.5B+ in 2026**, expanding at an estimated **~14%–19% CAGR** fueled by high-TDP next-gen architectures (NVIDIA RTX 40/50 series, AMD RDNA 3/4, Intel Arc Battlemage), AI workstation power efficiency demands, and localized LLM inference. 

From a market concentration perspective, the sector is **moderately concentrated at the top among major GPU chipmakers and hardware OEMs** (NVIDIA, AMD, ASUS, MSI) who distribute free proprietary utilities bundled with drivers and boards, yet **highly fragmented and decentralized across independent cross-platform utilities, open-source Linux tools, and custom fan/telemetry frameworks** where no single vendor holds a monopoly. While proprietary vendor suites control standard Windows gaming desktops, the cross-platform hardware sensor, Linux GPU overclocking, Vulkan OSD overlay, and headless compute stress-testing ecosystems are overwhelmingly led by open-source community innovation (`btop`, `FanControl`, `MangoHud`, `nvtop`, `LibreHardwareMonitor`, `LACT`).

---

## ☁️ SaaS & Commercial Platforms

*Curated commercial tools and vendor platforms sorted in descending order by parent company valuation / annual revenue scale.*

| 🚀 Platform | 📝 Description | 🏢 Company Scale (Valuation / Revenue) | 💳 Starting Paid Tier | 🎁 Free Tier / Trial Limit |
| :--- | :--- | :--- | :--- | :--- |
| **[NVIDIA GeForce Experience / NVIDIA App](https://nvidia.com)** | Official NVIDIA GPU utility offering 1-click automatic GPU tuning, voltage/power sliders, Alt+R performance telemetry HUD, and driver updates. | **Part of NVIDIA Corp.** (~$130B+ annual revenue; ~$3T+ market cap) | **$0 / Free Proprietary Software** (Bundled free for all NVIDIA GeForce and RTX GPU owners) | **100% Free Forever** (Unlimited automatic GPU overclocking, power/thermal limits, and real-time latency/FPS telemetry) |
| **[AMD Software: Adrenalin Edition](https://amd.com)** | Official AMD Radeon tuning suite featuring per-game clock/voltage curves, VRAM timing presets, zero-RPM fan control, and telemetry logging. | **Part of AMD Inc.** (~$25B+ annual revenue; ~$220B+ market cap) | **$0 / Free Proprietary Software** (Bundled free for all AMD Radeon RX and Ryzen GPU owners) | **100% Free Forever** (Unlimited manual/auto overclocking, undervolting, custom fan curves, and performance overlays) |
| **[ASUS GPU Tweak III](https://asus.com)** | Vendor-agnostic GPU overclocking and voltage-frequency curve editor with OSD monitor, Power Detector+, and cloud profile sharing across NVIDIA/AMD cards. | **Part of ASUSTeK Computer Inc.** (~$16B+ annual revenue; ~$12B+ public market cap) | **$0 / Free Proprietary Software** (Works across ASUS and non-ASUS NVIDIA/AMD graphics cards) | **100% Free Forever** (Unlimited core/memory clock offsets, VF-curve tuning, custom fan curves, and OSD telemetry) |
| **[MSI Afterburner & RivaTuner Cloud Ecosystem](https://msi.com)** | Legendary cross-vendor GPU overclocking utility paired with RivaTuner Statistics Server (RTSS) for V/F curve undervolting, custom fan curves, and OSD. | **Part of Micro-Star International (MSI)** (~$6B+ annual revenue; ~$4B+ public market cap) | **$0 / Free Proprietary Software** (Created by Alexey Nicolaychuk / Unwinder in partnership with MSI) | **100% Free Forever** (Unlimited cross-brand NVIDIA/AMD/Intel clock/voltage tuning, custom fan control, and RTSS frame-time HUD) |
| **[3DMark Cloud / UL Benchmarks (UL Solutions)](https://ul.com)** | Industry-standard DirectX 12, Vulkan, and ray-tracing GPU benchmarking suite with cloud Hall of Fame leaderboards and stress-test stability validation. | **Part of UL Solutions Inc.** (~$2.8B+ annual revenue; ~$10B+ public market cap on NYSE) | **$34.99 one-time** on Steam (frequent promotional discounts to ~$8.74) or **$2,995+/yr** Enterprise Edition | **Forever Free 3DMark Basic / Demo Edition** (Unlimited runs of Time Spy, Steel Nomad, and Night Raid with online score verification) |
| **[Razer Synapse Cloud](https://razer.com)** | Cloud-synced hardware configuration, thermal/power performance mode, and Chroma RGB lighting platform for laptops, GPUs, and peripherals. | **~$2B+ Peak Valuation** (~$1.5B+ annual revenue; privately held gaming hardware giant) | **$0 / Free Proprietary Software** (Bundled free with Razer Blade laptops, Core eGPUs, and peripherals) | **100% Free Forever** (Unlimited cloud-synced GPU/CPU power profiles, fan speed modes, and RGB lighting presets) |
| **[EVGA Precision X1](https://evga.com)** | Dedicated NVIDIA GeForce RTX overclocking and real-time wattage/iCX thermal sensor utility with asynchronous fan control and LED sync. | **Privately Held US Hardware Vendor** (Iconic GPU & motherboard enthusiast brand) | **$0 / Free Proprietary Software** (Free download on EVGA website and Steam) | **100% Free Forever** (Unlimited clock/voltage offsets, OC Scanner, multi-sensor thermal monitoring, and fan curves) |
| **[GPU-Z Cloud / TechPowerUp VBIOS Database](https://techpowerup.com)** | Lightweight graphics subsystem diagnostic tool with 1-click cloud validation IDs, sensor logging, and the world's largest VBIOS archive. | **Independent Enthusiast Media & Software** (TechPowerUp; profitable PC hardware portal) | **$0 / Free Proprietary Software** (Zero subscription fees or paywalls) | **100% Free Forever** (Unlimited GPU sensor monitoring, PCIe/ReBAR verification, VBIOS backup, and cloud validation links) |
| **[HWMonitor / HWMonitor PRO (CPUID)](https://cpuid.com)** | Classic hardware monitoring program reading GPU core/hotspot/VRAM temperatures, voltages, power draw, and fan speeds across PCs. | **Bootstrapped French Software Vendor** (CPUID; creators of CPU-Z & HWMonitor) | **€19.95 one-time** (2-year updates) for HWMonitor PRO (adds remote network monitoring & graphs) | **Forever Free Standard Edition** (100% free real-time GPU/CPU temperature, voltage, clock, and wattage telemetry) |
| **[FurMark Cloud / Geeks3D](https://geeks3d.com)** | Intensive OpenGL/Vulkan GPU thermal stress-testing and stability burner utility with online GPU score submissions and artifact checking. | **Independent French Graphics Software Studio** (Geeks3D; maintained by JeGX) | **$0 / Free Proprietary Software** (Optional Patreon support for independent developer) | **100% Free Forever** (Unlimited OpenGL/Vulkan GPU thermal burn-in tests, artifact scanning, and online score comparison) |

---

## 💻 Open-Source GitHub Projects

*Actively maintained open-source repositories for GPU overclocking, undervolting, hardware monitoring, fan control, and stress testing. Sorted in descending order by GitHub stargazers count.*

| 📦 Repository | ⭐ GitHub_Stars | ⚖️ License | 📝 Description |
| :--- | :--- | :--- | :--- |
| **[aristocratos/btop](https://github.com/aristocratos/btop)** | [![Stars](https://img.shields.io/github/stars/aristocratos/btop?style=social&color=white)](https://github.com/aristocratos/btop/stargazers) | `Apache-2.0` | Resource monitor that shows usage and stats for processor, memory, disks, network, and processes with native NVIDIA, AMD, and Intel GPU monitoring support. |
| **[Rem0o/FanControl.Releases](https://github.com/Rem0o/FanControl.Releases)** | [![Stars](https://img.shields.io/github/stars/Rem0o/FanControl.Releases?style=social&color=white)](https://github.com/Rem0o/FanControl.Releases/stargazers) | `Custom Open` | Highly customizable fan control software for Windows with fine-grained GPU temperature triggers, mixed curves, and sensor integrations. |
| **[Zagitta/gpu-unlock](https://github.com/Zagitta/gpu-unlock)** | [![Stars](https://img.shields.io/github/stars/Zagitta/gpu-unlock?style=social&color=white)](https://github.com/Zagitta/gpu-unlock/stargazers) | `Open-Source` | Unlocks tensor throughput on GeForce RTX 20/30/40 series cards, recovering up to 2× FP16 / BF16 / TF32 compute performance for AI workloads. |
| **[Syllo/nvtop](https://github.com/Syllo/nvtop)** | [![Stars](https://img.shields.io/github/stars/Syllo/nvtop?style=social&color=white)](https://github.com/Syllo/nvtop/stargazers) | `GPL-3.0` | High-performance htop-like interactive GPU & accelerator process monitor supporting AMD, Apple, Huawei, Intel, NVIDIA, and Qualcomm hardware. |
| **[LibreHardwareMonitor/LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor)** | [![Stars](https://img.shields.io/github/stars/LibreHardwareMonitor/LibreHardwareMonitor?style=social&color=white)](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor/stargazers) | `MPL-2.0` | Comprehensive hardware monitor reading GPU/CPU temperature sensors, fan speeds, voltages, memory clocks, and power consumption across Windows PCs. |
| **[flightlessmango/MangoHud](https://github.com/flightlessmango/MangoHud)** | [![Stars](https://img.shields.io/github/stars/flightlessmango/MangoHud?style=social&color=white)](https://github.com/flightlessmango/MangoHud/stargazers) | `MIT` | Industry-standard Vulkan and OpenGL overlay for monitoring GPU/CPU temperature, VRAM usage, clock speeds, frame-times, and benchmark metrics. |
| **[cjbassi/gotop](https://github.com/cjbassi/gotop)** | [![Stars](https://img.shields.io/github/stars/cjbassi/gotop?style=social&color=white)](https://github.com/cjbassi/gotop/stargazers) | `AGPL-3.0` | Terminal-based graphical activity monitor written in Go with real-time GPU metrics and system resource visualizers. |
| **[ilya-zlobintsev/LACT](https://github.com/ilya-zlobintsev/LACT)** | [![Stars](https://img.shields.io/github/stars/ilya-zlobintsev/LACT?style=social&color=white)](https://github.com/ilya-zlobintsev/LACT/stargazers) | `MIT` | Modern Linux GPU configuration, overclocking, undervolting, power-limit setting, and fan curve control utility supporting AMD and NVIDIA GPUs. |
| **[CalcProgrammer1/OpenRGB](https://github.com/CalcProgrammer1/OpenRGB)** | [![Stars](https://img.shields.io/github/stars/CalcProgrammer1/OpenRGB?style=social&color=white)](https://github.com/CalcProgrammer1/OpenRGB/stargazers) | `GPL-2.0` | Cross-platform, vendor-agnostic RGB lighting and peripheral hardware control that replaces bloated proprietary OEM software. |
| **[ColinIanKing/stress-ng](https://github.com/ColinIanKing/stress-ng)** | [![Stars](https://img.shields.io/github/stars/ColinIanKing/stress-ng?style=social&color=white)](https://github.com/ColinIanKing/stress-ng/stargazers) | `GPL-2.0` | Powerful stress testing utility supporting system subsystem burn-in, memory pressure, and hardware stress verification. |
| **[FlyGoat/RyzenAdj](https://github.com/FlyGoat/RyzenAdj)** | [![Stars](https://img.shields.io/github/stars/FlyGoat/RyzenAdj?style=social&color=white)](https://github.com/FlyGoat/RyzenAdj/stargazers) | `LGPL-3.0` | Adjust power limits, TDP, thermal throttling curves, and boost frequencies on AMD Ryzen APUs and integrated Radeon Vega/RDNA graphics. |
| **[wilicc/gpu-burn](https://github.com/wilicc/gpu-burn)** | [![Stars](https://img.shields.io/github/stars/wilicc/gpu-burn?style=social&color=white)](https://github.com/wilicc/gpu-burn/stargazers) | `BSD-2-Clause` | Multi-GPU CUDA compute stress test tool designed to push GPUs to maximum thermal power draw and detect computational artifacts. |
| **[NVIDIA/gpu-monitoring-tools](https://github.com/NVIDIA/gpu-monitoring-tools)** | [![Stars](https://img.shields.io/github/stars/NVIDIA/gpu-monitoring-tools?style=social&color=white)](https://github.com/NVIDIA/gpu-monitoring-tools/stargazers) | `Apache-2.0` | Official Golang bindings and tools for monitoring NVIDIA GPUs on Linux clusters via NVML. |
| **[clbr/radeontop](https://github.com/clbr/radeontop)** | [![Stars](https://img.shields.io/github/stars/clbr/radeontop?style=social&color=white)](https://github.com/clbr/radeontop/stargazers) | `GPL-3.0` | Lightweight real-time utilization monitor for AMD Radeon graphics cards displaying shader, VRAM, and memory bus load. |
| **[marazmista/radeon-profile](https://github.com/marazmista/radeon-profile)** | [![Stars](https://img.shields.io/github/stars/marazmista/radeon-profile?style=social&color=white)](https://github.com/marazmista/radeon-profile/stargazers) | `GPL-2.0` | Feature-rich Qt GUI for monitoring GPU clock speeds, voltages, temperatures, and controlling fan profiles on AMD Radeon cards. |
| **[LunarPSD/NvidiaOverclocking](https://github.com/LunarPSD/NvidiaOverclocking)** | [![Stars](https://img.shields.io/github/stars/LunarPSD/NvidiaOverclocking?style=social&color=white)](https://github.com/LunarPSD/NvidiaOverclocking/stargazers) | `CC-BY-4.0` | In-depth documentation, scripts, and guides on NVIDIA GPU core offset, memory tuning, and power states. |
| **[glmark2/glmark2](https://github.com/glmark2/glmark2)** | [![Stars](https://img.shields.io/github/stars/glmark2/glmark2?style=social&color=white)](https://github.com/glmark2/glmark2/stargazers) | `GPL-3.0` | Benchmark suite for OpenGL 2.0 and OpenGL ES 2.0 measuring graphics driver performance and raster throughput. |
| **[codifryed/coolercontrol](https://github.com/codifryed/coolercontrol)** | [![Stars](https://img.shields.io/github/stars/codifryed/coolercontrol?style=social&color=white)](https://github.com/codifryed/coolercontrol/stargazers) | `GPL-3.0` | GUI and daemon for Linux providing advanced fan curves, liquid cooler management, and GPU temperature monitoring. |
| **[vkmark/vkmark](https://github.com/vkmark/vkmark)** | [![Stars](https://img.shields.io/github/stars/vkmark/vkmark?style=social&color=white)](https://github.com/vkmark/vkmark/stargazers) | `LGPL-2.1` | Extensible Vulkan benchmarking suite offering standardized graphics workload validation across modern GPUs. |
| **[leinardi/gwe](https://github.com/leinardi/gwe)** | [![Stars](https://img.shields.io/github/stars/leinardi/gwe?style=social&color=white)](https://github.com/leinardi/gwe/stargazers) | `GPL-3.0` | GreenWithEnvy (GWE) - GTK system utility to view NVIDIA GPU stats, manage fan profiles, and adjust power limits / clock frequencies on Linux. |

---

## 🛠️ How to Contribute

Contributions to expand this list are warmly welcomed! Please follow these guidelines:

1. 🍴 **Fork the repository** and create a feature branch (`git checkout -b feature/add-gpu-utility`).
2. 🔍 **Verify eligibility**:
   - For SaaS/commercial platforms, ensure exact pricing and trial/free limits are cited with public links.
   - For open-source GitHub repositories, ensure the repository is active and open-source licensed.
3. 📝 **Maintain alphabetical or star-sorted ordering** in the respective table.
4. 🚀 **Submit a Pull Request** with a concise description of why the tool is valuable to hardware enthusiasts.

---

## ⚠️ Disclaimer

Overclocking, overvolting, or modifying GPU voltage-frequency curves carries inherent risks of hardware instability, system crashes, and potential thermal throttling. Always monitor hotspot and VRAM junction temperatures carefully and increase clock frequencies in small incremental steps. The authors and contributors of this list are not responsible for any hardware damage resulting from using these tools.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-GPU-Overclocking-Hardware-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-GPU-Overclocking-Hardware-Management&type=date&legend=top-left)

---

## 💖 Support & Thank You

Thank you for exploring this curated guide! If this project helped you optimize, undervolt, or monitor your GPU setup:

- ⭐ **Star this repository** to help others discover it.
- 🍴 **Fork and share** with fellow hardware enthusiasts, gamers, and PC builders.
- ☕ **Buy me a coffee / Sponsor**: If you'd like to support ongoing curation and maintenance of this list, consider sponsoring via the **[GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)**! Every bit of support is deeply appreciated.
