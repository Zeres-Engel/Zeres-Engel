<!-- ================================================================= -->
<!--                        CYBERPUNK NEON HEADER                      -->
<!-- ================================================================= -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B0C10,25:1F2833,50:0052D4,75:4364F7,100:00F2FE&height=240&section=header&text=Andrew%20(Thanh)%20Nguyen%20⚡&fontSize=42&fontAlignY=36&fontColor=ffffff&desc=Senior%20AI%20Engineer%20%7C%20Distributed%208K%20Video%20Systems%20%7C%20CUDA%20%26%20Edge%20Silicon&descFontSize=15&descAlignY=60&descAlign=50&animation=twinkling"/>
</div>

<div align="center">
  <a href="https://readme-typing-svg.herokuapp.com">
    <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=600&size=18&duration=2200&pause=800&color=00F2FE&center=true&vCenter=true&width=920&lines=Senior+AI+Engineer+%40+VinSmart+Future+(Vingroup);Mission-Critical+CV+Infrastructure+%C2%B7+Enterprise+Super+GPU+Clusters;Distributed+8K%2F4K+Multi-Stream+Video+Analytics+(100%2B+Concurrent+Feeds);Hand-Crafted+CUDA+Kernels+%C2%B7+Tensor+Cores+(WMMA%2FCUTLASS)+%C2%B7+CUDA+Graphs;Heterogeneous+Edge+AI+%C2%B7+NVIDIA+Jetson+(AGX+Orin%2FXavier%2FNano)+DeepStream;Zero-Copy+Inference+Pipelines+%C2%B7+TensorRT+INT8%2FPQ+Quantization;Generative+AI+%C2%B7+Domain-Specific+LLM%2FVLM+%C2%B7+Multimodal+OCR;ICPC+Asia+Regional+Medalist+%C2%B7+Vietnam+Olympic+AI+Gold+Medal;Obsessed+with+sub-millisecond+latencies+and+zero-frame-drop+reliability" alt="Typing SVG" />
  </a>
</div>

<p align="center">
  <a href="mailto:ngpthanh15@gmail.com"><img src="https://img.shields.io/badge/Email-ngpthanh15%40gmail.com-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white" alt="Email" /></a>
  <a href="https://www.linkedin.com/in/nguyễn-phước-thành"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://github.com/Zeres-Engel"><img src="https://img.shields.io/badge/GitHub-Zeres--Engel-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://codeforces.com/profile/ZeresEngel"><img src="https://img.shields.io/badge/Codeforces-ZeresEngel-1F8ACB?style=for-the-badge&logo=codeforces&logoColor=white" alt="Codeforces" /></a>
  <a href="https://oj.vnoi.info/user/AndrewNguyen"><img src="https://img.shields.io/badge/VNOJ-AndrewNguyen-FF6B35?style=for-the-badge&logo=codeforces&logoColor=white" alt="VNOJ" /></a>
  <a href="https://kaggle.com/zeresengel"><img src="https://img.shields.io/badge/Kaggle-zeresengel-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle" /></a>
  <a href="https://www.researchgate.net/profile/Thanh-Nguyen-Phuoc-2?ev=prf_overview"><img src="https://img.shields.io/badge/ResearchGate-Publications-00CCBB?style=for-the-badge&logo=researchgate&logoColor=white" alt="ResearchGate" /></a>
</p>

---

## ⚡ System Architecture & Engineering Identity

```rust
struct SeniorAIEngineer {
    name       : "Andrew (Thanh) Nguyen",
    affiliation: "VinSmart Future (Vingroup Ecosystem)",
    specialty  : ["Distributed 8K Video Analytics", "CUDA Kernel Acceleration", "Edge AI (Jetson)"],
    philosophy : "Zero copy across CPU-GPU boundaries · Squeeze every last TFLOPS from silicon",
    latency_sla: "Sub-millisecond inference engines or bust",
}
```

As a **Senior AI Engineer at VinSmart Future (Vingroup)**, I architect and build enterprise-grade, mission-critical **Computer Vision Infrastructure** powering large-scale deployments across smart cities, intelligent automotive systems, industrial monitoring, and high-security operations.

My work spans from **heavyweight Super GPU Servers (H100 / A100 / L40S)** running distributed multi-stream 4K/8K camera processing pipelines down to **resource-constrained Edge Silicon (NVIDIA Jetson AGX Orin / Xavier / Nano)** operating at micro-watt efficiency.

---

## 🏗️ High-Throughput Vision & Edge-to-Cloud Pipeline

```text
 ┌───────────────────────────────────────────────────────────────────────────────────────────────────────┐
 │                   ENTERPRISE 8K / 4K DISTRIBUTED HIGH-CONCURRENCY VISION PIPELINE                     │
 └───────────────────────────────────────────────────────────────────────────────────────────────────────┘
  [ 100+ Concurrent 8K/4K Streams ] 
       │ (RTSP / WebRTC / PCIe / GMSL2 Cameras)
       ▼
 ┌───────────────────────────────────────┐     ┌────────────────────────────────────────────────────────┐
 │   HARDWARE ACCELERATED INGESTION      │     │            HETEROGENEOUS RUNTIME PLATFORMS             │
 │   • NVDEC / NvBufSurface Zero-Copy   │     │                                                        │
 │   • GPUDirect Video & NVMM Memory     │────▶│ ⚡ Super GPU Cluster (H100 / A100 / L40S / Triton)     │
 │   • Lock-Free Ring Buffers & C++20    │     │ 🔌 Edge Embedded (Jetson AGX Orin / Xavier / Nano)     │
 └───────────────────────────────────────┘     └───────────────────────────┬────────────────────────────┘
                                                                           │
       ┌───────────────────────────────────────────────────────────────────┘
       ▼
 ┌───────────────────────────────────────────────────────────────────────────────────────────────────────┐
 │                      HAND-CRAFTED CUDA & TENSORRT INFERENCE ACCELERATION ENGINE                       │
 │   • Custom CUDA Kernels: Warp Shuffle (__shfl_sync), Shared-Memory Tiling, Async Copy (cudaMemcpyAsync)│
 │   • Tensor Cores: Mixed-Precision FP16 / BF16 & INT8 (PTQ Calibration & QAT Fine-Tuning)             │
 │   • Dynamic Model Graph: Custom TRT IPluginV2/V3, CUDA Graphs Execution, Zero Overhead Launch         │
 └───────────────────────────────────┬───────────────────────────────────────────────────────────────────┘
                                     │
       ┌─────────────────────────────┴─────────────────────────────┐
       ▼                                                           ▼
 ┌───────────────────────────────────────────┐       ┌───────────────────────────────────────────┐
 │   REAL-TIME DOWNSTREAM ANALYTICS          │       │   GENERATIVE AI & MULTIMODAL EXTRACTION   │
 │   • CUDA-Accelerated Multi-Object Tracker │       │   • Automated Multimodal OCR & VLM Engines│
 │     (ByteTrack / BoT-SORT Tensor Core Ops)│       │   • Domain-Specific LLM Fine-Tuning       │
 │   • Spatial-Temporal Threat & Anomaly     │       │   • Structured Intelligence Extraction    │
 └───────────────────────────────────────────┘       └───────────────────────────────────────────┘
```

---

## 🚀 Deep-Dive Core Specializations

### 🖥️ 1. Enterprise Super GPU Clusters & Distributed 8K Video Engines
- **Massive Concurrency**: Engineered video analytics backends processing **100+ concurrent 4K/8K video streams** on multi-GPU server nodes with zero frame loss.
- **Hardware-Accelerated Decode**: Implemented direct hardware video decoding pipelines using **NVIDIA NVDEC**, **DeepStream SDK**, and **GStreamer C++ plugins**, completely bypassing CPU bottlenecks via unified GPU memory allocation.
- **Triton High-Density Serving**: Deployed **Triton Inference Server** clusters leveraging dynamic batching, concurrent model execution, Model Ensemble pipelines, and custom C++ backend extensions for ultra-high QPS.

### 🔌 2. Heterogeneous Edge AI & Embedded Deployment (NVIDIA Jetson)
- **Constrained Silicon Mastery**: Pushed compute limits on **NVIDIA Jetson AGX Orin, Orin Nano, Xavier NX, and Nano**, balancing tight power envelopes (10W–60W), thermal throttling, and real-time SLAs.
- **Unified Memory Architecture (UMA)**: Optimized memory layouts leveraging `cudaHostAllocMapped` and unified memory pools to eliminate Host-to-Device transfer latency on Jetson SoC.
- **Precision Quantization (INT8 / FP16)**: Executed Post-Training Quantization (PTQ with KL-Divergence / MinMax calibration) and Quantization-Aware Training (QAT) to preserve full model accuracy while doubling FPS.

### ⚡ 3. Hand-Tuned CUDA Kernels & Low-Level C++ Systems
- **Custom GPU Kernels**: Authored custom CUDA kernels for non-standard neural network operations, memory-coalesced multi-channel image preprocessing (warp-level reduction, bilinear/bicubic resizing, normalization), and GPU-accelerated NMS.
- **Micro-Optimization**: Utilized CUDA Shared Memory tiling, register pressure tuning, Tensor Core primitives (**WMMA / CUTLASS**), and **CUDA Graphs** to eliminate driver launch latency.
- **Modern C++ Engine Design**: Built native C++17/20 inference harnesses with lock-free ring buffers, thread pools, and zero-allocation memory arenas.

### 🧠 4. Generative AI, Multimodal OCR & Vision-Language Models
- **Automated Multimodal OCR**: Architected high-throughput end-to-end document and media processing pipelines combining layout analysis, text detection (DBNet/PaddleOCR), recognition, and multimodal VLM parsing.
- **LLM / VLM Fine-Tuning**: Practical experience fine-tuning domain-specific Large Language & Vision Models (**LLaMA 3, Qwen 2.5, CLIP, Whisper**) utilizing **LoRA, QLoRA, and PEFT**, coupled with vLLM / TensorRT-LLM optimized serving.

---

## 🛠️ The High-Performance Tech Arsenal

<div align="center">

### ⚡ Systems Programming, Low-Level CUDA & Acceleration
<p align="center">
  <img src="https://img.shields.io/badge/C++17/20-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/NVIDIA_CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white" alt="CUDA" />
  <img src="https://img.shields.io/badge/NVIDIA_TensorRT-76B900?style=for-the-badge&logo=nvidia&logoColor=white" alt="TensorRT" />
  <img src="https://img.shields.io/badge/Triton_Server-76B900?style=for-the-badge&logo=nvidia&logoColor=white" alt="Triton" />
  <img src="https://img.shields.io/badge/NVIDIA_DeepStream-76B900?style=for-the-badge&logo=nvidia&logoColor=white" alt="DeepStream" />
  <img src="https://img.shields.io/badge/CUTLASS_/_WMMA-76B900?style=for-the-badge&logo=nvidia&logoColor=white" alt="CUTLASS" />
  <img src="https://img.shields.io/badge/ONNX_Runtime-005CED?style=for-the-badge&logo=onnx&logoColor=white" alt="ONNX" />
  <img src="https://img.shields.io/badge/CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white" alt="CMake" />
  <img src="https://img.shields.io/badge/Linux_Kernel_%2F_RT-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
</p>

### 🔌 Edge Devices & Hardware Platforms
<p align="center">
  <img src="https://img.shields.io/badge/Jetson_AGX_Orin-76B900?style=for-the-badge&logo=nvidia&logoColor=white" alt="Orin" />
  <img src="https://img.shields.io/badge/Jetson_Xavier_%2F_Nano-76B900?style=for-the-badge&logo=nvidia&logoColor=white" alt="Xavier" />
  <img src="https://img.shields.io/badge/Server_H100_%7C_A100_%7C_L40S-76B900?style=for-the-badge&logo=nvidia&logoColor=white" alt="H100" />
  <img src="https://img.shields.io/badge/INT8_PTQ_%2F_QAT-FF4154?style=for-the-badge&logo=target&logoColor=white" alt="Quantization" />
  <img src="https://img.shields.io/badge/GStreamer_%2F_NVDEC-FF6B6B?style=for-the-badge" alt="GStreamer" />
  <img src="https://img.shields.io/badge/Docker_%2F_K8s-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
</p>

### 🔬 Computer Vision, Deep Learning & Generative AI
<p align="center">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/OpenCV_CUDA-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV" />
  <img src="https://img.shields.io/badge/YOLO_v8_%2F_v10_%2F_v11-00FFFF?style=for-the-badge&logo=yolo&logoColor=black" alt="YOLO" />
  <img src="https://img.shields.io/badge/Vision_Transformers-FFD93D?style=for-the-badge&logo=transformers&logoColor=black" alt="ViT" />
  <img src="https://img.shields.io/badge/PaddleOCR_%2F_DocAI-FF4B4B?style=for-the-badge&logo=baidu&logoColor=white" alt="PaddleOCR" />
  <img src="https://img.shields.io/badge/LLaMA_3_%7C_Qwen_2.5-FF6B35?style=for-the-badge&logo=meta&logoColor=white" alt="LLMs" />
  <img src="https://img.shields.io/badge/LoRA_%2F_PEFT-9B59B6?style=for-the-badge" alt="LoRA" />
  <img src="https://img.shields.io/badge/vLLM_%2F_TRT--LLM-00D9FF?style=for-the-badge" alt="vLLM" />
</p>

</div>

---

## 🏆 Honors, Awards & Competitive Programming

<div align="center">
  <a href="https://codeforces.com/profile/ZeresEngel">
    <img src="https://codeforces-readme-stats.vercel.app/api/card?username=ZeresEngel&theme=tokyo-night" alt="Codeforces Stats" />
  </a>
</div>

<p align="center">
  <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fcodeforces.com%2Fapi%2Fuser.info%3Fhandles%3DZeresEngel&query=%24.result[0].rating&label=CF%20Rating&color=00F2FE&logo=codeforces" alt="Rating" />
  <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fcodeforces.com%2Fapi%2Fuser.info%3Fhandles%3DZeresEngel&query=%24.result[0].maxRating&label=Max%20Rating&color=FF8C00&logo=codeforces" alt="Max Rating" />
  <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fcodeforces.com%2Fapi%2Fuser.info%3Fhandles%3DZeresEngel&query=%24.result[0].rank&label=Rank&color=FFD700&logo=codeforces" alt="Rank" />
</p>

### 🥇 Hall of Fame

| Tier | Competition / Championship | Standing & Recognition |
| :---: | :--- | :--- |
| 🥇 | **Vietnam Olympic AI 2025 (First Round)** | **Gold Medal** *(Rank 4 Southern Vietnam, Rank 6 National)* |
| 🥉 | **Vietnam Olympic AI 2025 (Final Round)** | **Bronze Medal** *(Rank 23 National)* |
| 🥈 | **ICPC Southern Vietnam Regional Contest 2024** | **Silver Medal** |
| 🥉 | **ICPC Vietnam National Contest 2024, 2025** | **Honorable Mention** |
| 🏅 | **ICPC Asia Regional Contest 2024, 2025** | **Honorable Mention** *(Rank 59 Asia-Pacific)* |
| 🎯 | **VNOI Cup 2025** | **Top 35 Nationwide** *(Vietnam Olympiad in Informatics)* |
| 🌍 | **Constructor Cup (Germany)** | **Top 29 Worldwide · Top 1 Vietnam** |
| ⚡ | **Meta Hacker Cup (Human Track)** | **Rank 927 / 5,972 globally** *(Top 15.5%)* |
| 🔥 | **FPT University Olympiad Selection 2024** | **2nd out of 200+ competitors** |

---

## 🔬 Peer-Reviewed Research & Academic Work

- 📄 **ISDS 2023 International Conference** — *First Author*:
  - **Publication**: *Optimizing Real-time Sign Language Recognition Pipeline utilizing MediaPipe and Deep Spatio-Temporal Models*.
  - **Contribution**: High-speed spatio-temporal feature extraction, real-time inference latency minimization for constrained edge nodes.
  - 🔗 Explore scientific contributions & citations: [ResearchGate Profile](https://www.researchgate.net/profile/Thanh-Nguyen-Phuoc-2?ev=prf_overview)

---

## 📊 Live Metrics & Code Activity

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=Zeres-Engel&theme=tokyo-night&hide_border=true&bg_color=0D1117&color=00F2FE&line=00F2FE&point=76B900" alt="Contribution Graph" />
</p>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Zeres-Engel&layout=compact&theme=tokyo-night&hide_border=true&bg_color=0D1117&title_color=00F2FE" alt="Top Languages" />
</p>

---

<div align="center">
  <img src="https://media.giphy.com/media/26tn33aiTi1jkl6H6/giphy.gif" alt="Coding Cat" width="230" />
  <br><br>
  <i>"Writing high-level AI is easy. Making it run concurrently across 100+ 8K streams and on 15W Jetson silicon without dropping a single frame is engineering art."</i>
  <br><br>
  <sub>Built with ☕, C++20, CUDA, TensorRT & Jetson · © Andrew (Thanh) Nguyen</sub>
</div>
