# 🖐️ Energy-Efficient Palmprint Recognition using Spiking Neural Networks (SNN)

An event-driven, low-power biometric authentication system that utilizes **Spiking Neural Networks (SNN)** for palmprint recognition, integrated into a desktop application pipeline via **FastAPI** and **C# (Avalonia UI)**.

---

## 🎯 Research Overview & Hypothesis

Biometric security systems (e.g., access control in hospitals, corporate buildings, or hotels) operate 24/7. Continuous image processing with classical Deep Learning (CNNs) incurs high computational and energy costs. 

This project aims to prove that processing palmprint/vein features using **Spiking Neural Networks (snnTorch)**—which rely on event-driven, spike-based dynamics—can drastically reduce power consumption at the hardware level while maintaining high recognition accuracy.

---

## 🏗️ System Architecture & Pillars

1. **Spike Encoding (Rate/Latency Coding):** Translating static 2D palmprint images into temporal spike trains suitable for SNN dynamics.
2. **Benchmarking & Analysis:** Comparative performance and energy efficiency evaluation between traditional CNNs (PyTorch) and SNNs (`snnTorch`).
3. **End-to-End Application:** Deploying the trained model as a **FastAPI** microservice and serving it through a **C# (Avalonia UI)** desktop application for real-time camera inference.

---

## 📁 Repository Structure

```text
SNN-Palmprint-Recognition/
├── docs/          # Research notes, literature review, and system specifications
├── notebooks/     # Exploratory data analysis, PyTorch & snnTorch experiments
└── src/           # Source code for model training, FastAPI service, and desktop UI
```

## 🚀 Status & Roadmap

* [x] Project architecture and research hypothesis defined
* [ ] Literature review & dataset acquisition
* [ ] Baseline CNN model training (PyTorch)
* [ ] SNN model implementation & Rate Coding (`snnTorch`)
* [ ] Benchmark comparison (Accuracy & Energy Efficiency)
* [ ] FastAPI microservice & C# UI integration
