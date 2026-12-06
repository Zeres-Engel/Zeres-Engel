<!-- ================================================================= -->
<!--               VINGROUP CRIMSON RED HERO BANNER                    -->
<!-- ================================================================= -->
<div align="center">
  <img src="assets/images/hero-banner.svg" alt="Andrew (Thanh) Nguyen - Senior AI Engineer @ VinSmart Future (Vingroup)" width="100%" />
</div>

<p align="center">
  <a href="mailto:ngpthanh15@gmail.com"><img src="https://img.shields.io/badge/Email-ngpthanh15%40gmail.com-D91A2A?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://www.linkedin.com/in/nguyễn-phước-thành"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://github.com/Zeres-Engel"><img src="https://img.shields.io/badge/GitHub-Zeres--Engel-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://codeforces.com/profile/ZeresEngel"><img src="https://img.shields.io/badge/Codeforces-ZeresEngel-EA2027?style=for-the-badge&logo=codeforces&logoColor=white" alt="Codeforces" /></a>
  <a href="https://oj.vnoi.info/user/AndrewNguyen"><img src="https://img.shields.io/badge/VNOJ-AndrewNguyen-FF4757?style=for-the-badge&logo=codeforces&logoColor=white" alt="VNOJ" /></a>
  <a href="https://kaggle.com/zeresengel"><img src="https://img.shields.io/badge/Kaggle-zeresengel-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle" /></a>
  <a href="https://www.researchgate.net/profile/Thanh-Nguyen-Phuoc-2?ev=prf_overview"><img src="https://img.shields.io/badge/ResearchGate-Publications-00CCBB?style=for-the-badge&logo=researchgate&logoColor=white" alt="ResearchGate" /></a>
</p>

---

## ⚡ The Lore (Who Am I?)

<div align="center">
  <img src="https://media.giphy.com/media/26tn33aiTi1jkl6H6/giphy.gif" width="260" height="200" alt="Coding Cat GIF" />
</div>

- 🔴 **Day Job @ VinSmart Future (Vingroup Ecosystem)**: Senior AI Engineer architecting and deploying mission-critical, ultra-low-latency **Computer Vision Infrastructure** powering flagship applications across the **Vingroup ecosystem**. When the server handles $100+$ concurrent 8K camera streams, dropping frames is simply not an option.
- 🔌 **The Silicon Whisperer (Edge & Super GPU Servers)**: Specializing in pushing compute limits across the spectrum — from $15\text{W}$ power-constrained **NVIDIA Jetson (AGX Orin / Xavier / Nano)** up to enterprise **H100 / A100 GPU server clusters**. My secret weapon? **Zero-Copy memory architectures**, **DeepStream**, and **TensorRT INT8 / FP16 quantization**.
- 🎯 **Detection Transformer Specialist**: Fluent in the modern real-time detector families, **RT-DETR v1 & v2, RF-DETR, D-FINE and DEIMv2**: picking the right one for the latency budget, fine-tuning it, and shipping it through **TensorRT** onto Jetson or L4 / H100 servers.
- ⚡ **Hand-Crafted CUDA Over High-Level Fluff**: When standard frameworks lag, I dive into hand-tuned **CUDA kernels (Warp Shuffles, Tensor Cores / WMMA)** and low-overhead **C++20 inference engines** to squeeze every last theoretical TFLOPS out of the silicon.
- 🧠 **GenAI & Multimodal Side-Quests**: Beyond real-time video analytics, I design high-throughput **Multimodal OCR pipelines** and fine-tune domain-specific **LLMs / VLMs (LLaMA 3, Qwen 2.5, CLIP)** with LoRA / PEFT for intelligent document and data extraction.
- 🎮 **Competitive Programming in the DNA**: ICPC Asia Regional medalist, Vietnam Olympic AI Gold medalist, Codeforces grinder. Turning algorithmic mastery into bulletproof, zero-allocation production systems.
- ☕ **Fuel Source**: Pure Vietnamese iced coffee, 2 AM terminal sessions, and the dopamine hit of watching pipeline latency drop below $1\text{ ms}$.

---

## 🎮 Character Build & Combat Stats

```rust
struct EngineerStats {
    affiliation   : "VinSmart Future · Vingroup Corporation 🔴",
    class         : "Edge Silicon Sorcerer & Distributed Vision Archmage",
    signature_move: "Custom CUDA Warp Reduction & Zero-Copy Inference",
    detector_deck : "RT-DETR v1/v2 · RF-DETR · D-FINE · DEIMv2",
    favorite_spell: "__syncthreads() && cudaMemcpyAsync()",
    kryptonite    : "Unoptimized Python loops inside real-time pipelines",
}
```

| Ability / Skill | Level | Special Passive Perk |
| :--- | :---: | :--- |
| ⚡ **CUDA & Hardware Acceleration** | `MAX` | Writes custom warp-level reduction kernels without looking at docs |
| 🔌 **Edge Silicon Mastery (Jetson)** | `Lv. 99` | Forces heavy vision models to run at 60+ FPS on 15W power budgets |
| 🎯 **Real-Time Detection Transformers** | `Lv. 96` | Fine-tunes RT-DETR, RF-DETR, D-FINE and DEIMv2, then squeezes them through TensorRT |
| 🎥 **8K Multi-Stream Ingestion** | `Lv. 95` | Zero-copy NVDEC decoding for 100+ concurrent high-res camera streams |
| 🧠 **Generative AI & Multimodal OCR**| `Lv. 90` | Turns chaotic unconstrained documents into clean structured data |
| 🏆 **Algorithmic Problem Solving** | `Master` | ICPC Asia Medalist · Solves NP-hard problems while sipping coffee |
| ☕ **Caffeine Dependency** | `∞` | Converts $C_8H_{10}N_4O_2$ directly into sub-millisecond inference speeds |

---

## 🛠️ Weapons of Mass Computation (Tech Stack)

<div align="center">

### ⚡ Low-Level Systems, CUDA & Acceleration
<p align="center">
  <img src="https://img.shields.io/badge/C++17/20-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/NVIDIA_CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white" alt="CUDA" />
  <img src="https://img.shields.io/badge/NVIDIA_TensorRT-76B900?style=for-the-badge&logo=nvidia&logoColor=white" alt="TensorRT" />
  <img src="https://img.shields.io/badge/Triton_Server-76B900?style=for-the-badge&logo=nvidia&logoColor=white" alt="Triton" />
  <img src="https://img.shields.io/badge/NVIDIA_DeepStream-76B900?style=for-the-badge&logo=nvidia&logoColor=white" alt="DeepStream" />
  <img src="https://img.shields.io/badge/CUTLASS_/_WMMA-76B900?style=for-the-badge&logo=nvidia&logoColor=white" alt="CUTLASS" />
  <img src="https://img.shields.io/badge/CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white" alt="CMake" />
  <img src="https://img.shields.io/badge/Linux_Kernel-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
</p>

### 🔌 Edge Hardware & Enterprise Super Servers
<p align="center">
  <img src="https://img.shields.io/badge/Jetson_AGX_Orin-76B900?style=for-the-badge&logo=nvidia&logoColor=white" alt="Orin" />
  <img src="https://img.shields.io/badge/Jetson_Xavier_%2F_Nano-76B900?style=for-the-badge&logo=nvidia&logoColor=white" alt="Xavier" />
  <img src="https://img.shields.io/badge/Server_H100_%7C_A100_%7C_L40S-76B900?style=for-the-badge&logo=nvidia&logoColor=white" alt="H100" />
  <img src="https://img.shields.io/badge/INT8_PTQ_%2F_QAT-FF334B?style=for-the-badge&logo=target&logoColor=white" alt="Quantization" />
  <img src="https://img.shields.io/badge/NVDEC_%2F_GStreamer-D91A2A?style=for-the-badge" alt="NVDEC" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
</p>

### 🎯 Real-Time Detectors (NMS-free Transformers)
<p align="center">
  <img src="https://img.shields.io/badge/RT--DETR_v1-FF334B?style=for-the-badge" alt="RT-DETR v1" />
  <img src="https://img.shields.io/badge/RT--DETR_v2-D91A2A?style=for-the-badge" alt="RT-DETR v2" />
  <img src="https://img.shields.io/badge/RF--DETR-9E000B?style=for-the-badge" alt="RF-DETR" />
  <img src="https://img.shields.io/badge/D--FINE-FF3B3F?style=for-the-badge" alt="D-FINE" />
  <img src="https://img.shields.io/badge/DEIMv2-C2101E?style=for-the-badge" alt="DEIMv2" />
</p>

### 🔬 Deep Learning, Vision & GenAI
<p align="center">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/OpenCV_CUDA-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV" />
  <img src="https://img.shields.io/badge/YOLO_v8_%2F_v10_%2F_v11-00FFFF?style=for-the-badge&logo=yolo&logoColor=black" alt="YOLO" />
  <img src="https://img.shields.io/badge/ViT_%26_CLIP-FFD93D?style=for-the-badge&logo=transformers&logoColor=black" alt="ViT" />
  <img src="https://img.shields.io/badge/PaddleOCR-FF4B4B?style=for-the-badge&logo=baidu&logoColor=white" alt="PaddleOCR" />
  <img src="https://img.shields.io/badge/LLaMA_3_%7C_Qwen_2.5-FF6B35?style=for-the-badge&logo=meta&logoColor=white" alt="LLMs" />
  <img src="https://img.shields.io/badge/LoRA_%2F_PEFT-9B59B6?style=for-the-badge" alt="LoRA" />
  <img src="https://img.shields.io/badge/vLLM_%2F_TRT--LLM-00D9FF?style=for-the-badge" alt="vLLM" />
</p>

</div>

---

## 🎯 Detector Arsenal

| Detector | Signature idea |
| :--- | :--- |
| **RT-DETR v1** | The first real-time end-to-end DETR: a hybrid encoder plus IoU-aware query selection, and **no NMS**, so latency stays predictable in TensorRT |
| **RT-DETR v2** | v1 plus a bag of freebies: per-scale sampling points in deformable attention and an optional discrete sampling operator that makes deployment easier |
| **RF-DETR** | Roboflow's real-time DETR on a **DINOv2** backbone, tuned across accuracy-latency trade-offs, and strong when fine-tuned on small custom datasets |
| **D-FINE** | Redefines box regression as **Fine-grained Distribution Refinement**, with self-distillation for sharp localization |
| **DEIMv2** | The DEIM matching recipe on top of D-FINE, now with **DINOv3** features, scaling from ultra-light to extra-large variants |

<p align="center"><sub>My go-to question is never "which model is best" but "which one fits this latency budget, resolution and hardware". 🎛️</sub></p>

---

## 🚀 Quests & Projects

<p align="center"><i>Click any demo to open the repo. 🎬</i></p>

<table align="center">
  <tr>
    <td align="center" valign="top" width="50%">
      <a href="https://github.com/Zeres-Engel/FireStadium"><img src="assets/images/firestadium-detection.webp" alt="FireStadium fire and smoke detection on four camera feeds" width="100%" /></a>
      <h3>🔥 <a href="https://github.com/Zeres-Engel/FireStadium">FireStadium</a></h3>
      <sub>Scaling a detection model across a fleet of 40 MP cameras: dynamic tiling, CUDA analytics, Kafka and MinIO. Sizing: <b>40 cameras × 40 MP × 10 FPS on 7 NVIDIA L4</b>. <i>Inspired by my multi-camera work at Vingroup.</i></sub>
      <br /><br />
      <sub>🎓 <b>Knowledge on display:</b> multi-camera sizing, TensorRT detector serving, GPU pipelines, event-driven systems</sub>
      <br /><br />
      <sub><code>C++20</code> · <code>CUDA</code> · <code>DeepStream</code> · <code>TensorRT</code> · <code>D-FINE</code> · <code>Kafka</code></sub>
    </td>
    <td align="center" valign="top" width="50%">
      <a href="https://github.com/Zeres-Engel/InsightNote"><img src="assets/images/demo-insightnote.gif" alt="InsightNote demo" width="100%" /></a>
      <h3>🧠 <a href="https://github.com/Zeres-Engel/InsightNote">InsightNote</a></h3>
      <sub>Multi-notebook <b>GraphRAG</b> workspace. Ingest documents, chat with grounded answers, explore a live 3D knowledge graph.</sub>
      <br /><br />
      <sub>🎓 <b>Knowledge on display:</b> RAG architecture, knowledge graphs, vector search, document parsing</sub>
      <br /><br />
      <sub><code>React</code> · <code>FastAPI</code> · <code>Neo4j</code> · <code>Qdrant</code> · <code>MinerU</code></sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%">
      <a href="https://github.com/Zeres-Engel/VoxDynamics"><img src="assets/images/demo-voxdynamics.gif" alt="VoxDynamics demo" width="100%" /></a>
      <h3>🎙️ <a href="https://github.com/Zeres-Engel/VoxDynamics">VoxDynamics</a></h3>
      <sub>Real-time <b>speech emotion recognition</b>. 97.25% accuracy 1D-CNN, Silero VAD segmentation, live WebSocket streaming, 5 interactive charts.</sub>
      <br /><br />
      <sub>🎓 <b>Knowledge on display:</b> audio ML, voice-activity detection, streaming inference, data visualization</sub>
      <br /><br />
      <sub><code>TensorFlow</code> · <code>FastAPI</code> · <code>PostgreSQL</code> · <code>Docker</code></sub>
    </td>
    <td align="center" valign="top" width="50%">
      <a href="https://github.com/Zeres-Engel/Eco-Design"><img src="assets/images/demo-ecodesign.gif" alt="Eco-Design nesting demo" width="100%" /></a>
      <h3>✂️ <a href="https://github.com/Zeres-Engel/Eco-Design">Eco-Design</a></h3>
      <sub>Online SVG editor with <b>automatic nesting</b> in C++ that squeezes shapes onto material for laser cutting and CNC.</sub>
      <br /><br />
      <sub>🎓 <b>Knowledge on display:</b> computational geometry, 2D packing (the NP-hard kind), C++ performance</sub>
      <br /><br />
      <sub><code>C++</code> · <code>Web</code> · <code>SVG</code></sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" colspan="2">
      <a href="https://github.com/Zeres-Engel/ILLUMINUS"><img src="assets/images/demo-illuminus.gif" alt="ILLUMINUS lip-sync demo" height="300" /></a>
      <h3>👄 <a href="https://github.com/Zeres-Engel/ILLUMINUS">ILLUMINUS</a></h3>
      <sub>Real-time AI <b>lip-sync platform</b> built on Wav2Lip, with GPU acceleration and a WebSocket API.</sub>
      <br /><br />
      <sub>🎓 <b>Knowledge on display:</b> generative video models, GPU inference serving, real-time streaming APIs</sub>
      <br /><br />
      <sub><code>PyTorch</code> · <code>CUDA</code> · <code>FastAPI</code> · <code>Docker</code></sub>
    </td>
  </tr>
</table>

<p align="center"><sub>FireStadium footnote: its dashboard demo replays recorded feeds through a simulated core engine, and the L4 figure is one measured operating point scaled linearly to other configurations.</sub></p>

---

## 🏆 Trophy Room & Bragging Rights

<div align="center">
  <a href="https://codeforces.com/profile/ZeresEngel">
    <img src="https://codeforces-readme-stats.vercel.app/api/card?username=ZeresEngel&theme=radical" alt="Codeforces Stats" />
  </a>
</div>

<p align="center">
  <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fcodeforces.com%2Fapi%2Fuser.info%3Fhandles%3DZeresEngel&query=%24.result[0].rating&label=CF%20Rating&color=D91A2A&logo=codeforces" alt="Rating" />
  <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fcodeforces.com%2Fapi%2Fuser.info%3Fhandles%3DZeresEngel&query=%24.result[0].maxRating&label=Max%20Rating&color=FF334B&logo=codeforces" alt="Max Rating" />
  <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fcodeforces.com%2Fapi%2Fuser.info%3Fhandles%3DZeresEngel&query=%24.result[0].rank&label=Rank&color=FFD700&logo=codeforces" alt="Rank" />
</p>

### 🥇 Hall of Fame

| Badge | Quest / Tournament | Legendary Loot |
| :---: | :--- | :--- |
| 🥇 | **Vietnam Olympic AI 2025 (First Round)** | **Gold Medal** *(Rank 4 Southern Vietnam, Rank 6 National)* |
| 🥉 | **Vietnam Olympic AI 2025 (Final Round)** | **Bronze Medal** *(Rank 23 National)* |
| 🥈 | **ICPC Southern Vietnam Regional Contest 2024** | **Silver Medal** |
| 🥉 | **ICPC Vietnam National Contest 2024, 2025** | **Honorable Mention** |
| 🏅 | **ICPC Asia Regional Contest 2024, 2025** | **Honorable Mention** *(Rank 59 Asia-Pacific)* |
| 🎯 | **VNOI Cup 2025** | **Top 35 Nationwide** *(Vietnam Olympiad in Informatics)* |
| 🌍 | **Constructor Cup (Germany)** | **Top 29 Worldwide · Top 1 Vietnam** |
| ⚡ | **Meta Hacker Cup (Human Track)** | **Rank 927 / 5,972 globally** *(Top 15.5%)* |
| 🔥 | **FPT University Olympiad Selection 2024** | **2nd out of 200+ tryhards** |

---

## 🔬 Peer-Reviewed Receipts

- 📄 **ISDS 2023 Conference** — *First Author*:
  - **Title**: *Optimizing Real-time Sign Language Recognition Pipeline utilizing MediaPipe and Deep Spatio-Temporal Models*.
  - **Focus**: Squeezing real-time feature extraction onto constrained edge devices without melting them.
  - 🔗 Verified proof: [ResearchGate Profile](https://www.researchgate.net/profile/Thanh-Nguyen-Phuoc-2?ev=prf_overview)

---

## 📊 Live Metrics: Proof of Life

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=Zeres-Engel&theme=radical&hide_border=true&background=0D1117&ring=D91A2A&fire=FF334B&currStreakLabel=FF334B" alt="GitHub Streak" />
</p>

<p align="center">
  <img src="https://ghchart.rshah.org/D91A2A/Zeres-Engel" alt="Contribution Heatmap" />
</p>

---

<div align="center">
  <img src="https://media.giphy.com/media/3oKIPnAiaMCws8nOsE/giphy.gif" width="300" alt="Cyber Hacker Red" />
  <br><br>
  <i>"Powered by Vingroup crimson spirit, Vietnamese coffee, and custom CUDA kernels running at sub-millisecond speeds."</i>
  <br><br>
  <sub>VinSmart Future (Vingroup) · Built with C++20, CUDA & TensorRT · © Andrew (Thanh) Nguyen</sub>
</div>
