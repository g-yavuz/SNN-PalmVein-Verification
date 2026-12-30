# 🖐️ Palm Vein Verification with Spiking Neural Networks

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![snnTorch](https://img.shields.io/badge/snnTorch-SNN-6A5ACD)
![Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)
![Status](https://img.shields.io/badge/status-in%20progress-yellow)
![License](https://img.shields.io/badge/license-MIT-green)

🎓 Senior (graduation) project · Department of Computer Engineering, Artvin Çoruh University
👤 **Student:** Gökhan Yavuz · 🧑‍🏫 **Advisor:** Assoc. Prof. Dr. Hakan Temiz

> **Nöromorfik Hesaplama Yaklaşımıyla Uç Cihazlarda Düşük Güç Tüketimli Avuç İçi Damar (Palm Vein) Doğrulama Sistemi**

---

## 🎯 What is this project about?

Biometric verification on edge devices has to be both **secure** and **low-power**. Conventional neural networks rely on dense multiply–accumulate (MAC) operations, while **Spiking Neural Networks (SNNs)** compute only when a neuron fires, which can save energy. That saving, however, depends on spike sparsity, the number of time steps and the network it is compared against.

This project compares a lightweight **SNN** with an **INT8-quantized CNN** for one-to-one **near-infrared palm vein verification** and asks:

> ❓ Can an SNN keep the EER gap below 1 percentage point while using at least 50% less analytic compute energy than the INT8 CNN — and under which time step (T) and firing rate conditions?

**Planned approach**

- 📷 Own NIR palm vein dataset (850 nm illumination, single-board computer) after ethics approval, plus public datasets
- 🧱 From-scratch lightweight CNN → INT8 quantization (reference model)
- ⚡ SNN on the same backbone with `snnTorch`: direct encoding (main), TTFS and rate encoding (ablation), T ∈ {1, 2, 4, 8}
- 📏 Open-set verification: EER on identities never seen in training, person-based splits
- 🔋 Analytic energy (MAC / SOP × 45 nm energy per operation) + latency and power measured on the device

---

## 🕰️ Project history

The repository was started in **August 2026** as *Energy-Efficient Palmprint Recognition using SNNs*. In **December 2026** the topic was narrowed to near-infrared **palm vein** verification, the evaluation moved from closed-set accuracy to **open-set EER**, and the planned application stack changed from FastAPI + Avalonia to a **Python / PySide6** application on a **Raspberry Pi 5**.

---

## 📓 Notebooks

| Notebook | Content |
|---|---|
| `notebooks/01_fashionmnist.ipynb` | Linear, linear + ReLU and TinyVGG models on FashionMNIST (SGD, lr 0.1, 3 epochs) |
| `notebooks/02a_pizza_steak_sushi_imagefolder.ipynb` | Small-data training on pizza–steak–sushi with `ImageFolder`, TinyVGG, under- and overfitting |
| `notebooks/02b_pizza_steak_sushi_custom_dataset.ipynb` | Same task with a hand-written `Dataset` class (paths and labels from the folder structure) |
| `notebooks/03_oxford_pets.ipynb` | Custom `Dataset` (labels from file names), train/test split with separate transforms, TinyVGG, transfer learning with EfficientNet-B0 |

▶️ All notebooks run on **Google Colab** (GPU runtime). Datasets are not included; the notebooks download them or read them from the paths noted inside.

---

## 📊 Results so far

| Experiment | Best test accuracy |
|---|---|
| 👕 FashionMNIST – linear / linear + ReLU / TinyVGG (3 epochs) | 83.43% / 83.99% / 88.57% |
| 🍕 Pizza–steak–sushi – TinyVGG from scratch, `ImageFolder` / custom `Dataset` (30 epochs) | 58.3% / 59.5% |
| 🐶 Oxford-IIIT Pet – TinyVGG, horizontal flip (64×64, 30 epochs) | 19.5% |
| 🐱 Oxford-IIIT Pet – TinyVGG, TrivialAugmentWide (64×64, 30 epochs) | 21.5% |
| 🚀 Oxford-IIIT Pet – EfficientNet-B0, frozen backbone, new head (224×224, 30 epochs) | **90.8%** |

Oxford-IIIT Pet: 7,390 images, 37 breeds, 80/20 random split with a fixed seed (5,912 / 1,478); all three runs use the same split.

💡 **Takeaway:** a small CNN trained from scratch on ~160 images per class overfits and plateaus around 20%, while a pretrained backbone reaches ~91% on the same split — the reason the thesis plans pretraining on public palm vein data before fine-tuning on the own dataset.

---

## 🗺️ Roadmap

- [x] Research question, hypothesis and analytic energy model
- [x] Literature review
- [x] TÜBİTAK 2209-A project application (November 2026)
- [x] PyTorch preliminary experiments (FashionMNIST, pizza–steak–sushi, Oxford-IIIT Pet, transfer learning)
- [x] Ethics committee documents prepared (submission pending)
- [x] Public palm vein dataset access (Tongji Contactless Palmvein obtained; others requested)
- [ ] Baseline CNN on public palm vein data (closed-set, then open-set EER)
- [ ] SNN model with direct / TTFS / rate encoding
- [ ] INT8 quantization, analytic energy and on-device measurement
- [ ] Own NIR palm vein dataset and fine-tuning

---

## 📁 Repository structure

```text
├── docs/        # project summary and research notes
├── notebooks/   # PyTorch experiments (Colab)
└── README.md
```

---

## 🙏 Acknowledgements

📚 The PyTorch fundamentals were learned by following Daniel Bourke's *Zero to Mastery Learn PyTorch for Deep Learning* (https://www.learnpytorch.io).
🤖 Model training and experiments were carried out by me, and the code was written by me following the course material. AI tools were used for guidance and debugging, and for drafting project documents.

📄 License: MIT
