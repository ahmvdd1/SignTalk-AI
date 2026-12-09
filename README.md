
<div align="center">

# 🧤 SignTalk AI
### Smart Bidirectional Sign Language Translation Ecosystem

**Turning Sign Language into Real-Time Natural Speech, and Spoken Words into Instant Wearable Text.**

[![Status](https://img.shields.io/badge/Stage-Prototype_%26_Validation-blue?style=for-the-badge)]()
[![Domain](https://img.shields.io/badge/Focus-Assistive_Tech_%7C_Edge_AI_%7C_IoT-teal?style=for-the-badge)]()
[![Validation](https://img.shields.io/badge/User_Validation-35_Respondents_(94.3%25_Impact)-success?style=for-the-badge)]()
[![Demo Video](https://img.shields.io/badge/Watch-Concept_Video-red?style=for-the-badge&logo=youtube)](https://youtu.be/3IA57upXWeg)

[Overview](#-overview) • [Demo Video](#-concept--demo-video) • [The Problem](#-the-problem) • [How It Works](#-how-it-works-bidirectional-architecture) • [Hardware & Tech Stack](#️-hardware--tech-stack) • [Validation Data](#-community--market-validation) • [Roadmap](#️-development-roadmap) • [Repository Structure](#-recommended-repository-structure)

</div>

---

## 🌟 Overview

**SignTalk AI** is an AI-powered wearable ecosystem designed to eliminate daily communication barriers between the Deaf and hard-of-hearing community and non-signers. By combining **embedded motion sensing**, **low-latency machine learning**, and **wearable visual feedback**, SignTalk AI enables seamless, natural, two-way conversations without relying on human interpreters or pulling out a smartphone to type.

---

## 🎥 Concept & Demo Video

Watch our explanatory concept video showcasing how **SignTalk AI** bridges the communication gap in real-world scenarios:

👉 **[Watch the SignTalk AI Explanatory Video on YouTube](https://youtu.be/3IA57upXWeg)**

---

## 🎯 The Problem

Over **70 million people worldwide** rely on sign language as their primary means of communication, yet less than 1% of the general population understands it. This creates critical accessibility gaps in everyday life:
* **High-Stakes Environments:** In hospitals, clinics, pharmacies, and banks, miscommunication can delay care or compromise independence.
* **Limitations of Existing Apps:** Current smartphone translation apps require stopping a conversation, unlocking a phone, and typing text—which is slow, unnatural, and breaks essential eye contact.
* **Lack of Two-Way Fluidity:** Most experimental glove prototypes focus solely on translating gestures into text, ignoring how the Deaf user receives spoken responses in real time.

---

## 💡 How It Works (Bidirectional Architecture)

SignTalk AI solves both sides of a live conversation through a continuous, real-time loop:

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│                        DIRECTION 1: SIGN ➔ SPEECH                           │
│                                                                             │
│  [Hand Gestures] ➔ [Flex & IMU Sensors] ➔ [ESP32 + BLE] ➔ [AI Classifier]   │
│                                                                 │           │
│                                                  [Natural Voice Output (TTS)]│
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                        DIRECTION 2: SPEECH ➔ WEARABLE TEXT                  │
│                                                                             │
│  [Spoken Response] ➔ [Speech-to-Text AI] ➔ [Smartwatch / Smart Glasses HUD] │
│                         (Zero smartphone handling • 100% eye contact)       │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 1. Sign-to-Speech (Glove $\rightarrow$ Voice)
* **Wear the Glove:** A lightweight, breathable textile glove embedded with finger-flex and spatial orientation sensors captures static handshapes and dynamic gestures.
* **AI Gesture Processing:** Sensor streams are filtered and classified in real time using machine learning models trained to recognize individual signs and contextual phrases.
* **Natural Speech Output:** Translated phrases are converted into clear, natural spoken audio via a Text-to-Speech (TTS) engine.

### 2. Speech-to-Text (Voice $\rightarrow$ Wearable HUD / Smartwatch)
* **Hands-Free Reception:** When the other person speaks, real-time Speech-to-Text (STT) transcribes their words instantaneously.
* **Uninterrupted Eye Contact:** Instead of forcing the user to look down at a smartphone, live captions appear directly on a **Smartwatch** or as a transparent **Heads-Up Display (HUD)** on smart glasses.

---

## 🛠️ Hardware & Tech Stack

| Layer | Components / Technologies | Role in System |
| :--- | :--- | :--- |
| **Sensing Hardware** | Flex Sensors + 6-Axis IMU (`MPU6050`) | Measures finger joint bend angles, hand tilt, acceleration, and orientation. |
| **Embedded Compute** | `ESP32` Microcontroller | High-speed analog-to-digital signal acquisition and wireless data packet streaming. |
| **Connectivity** | Bluetooth Low Energy (`BLE`) | Ultra-low-power, low-latency wireless communication between glove and companion devices. |
| **AI & ML Pipeline** | Python, TensorFlow Lite / Scikit-Learn | Feature extraction, gesture classification, and error correction for similar signs. |
| **Audio & Display** | TTS & STT Engines + Wearable Companion UI | Generates natural voice output and pushes live captions to smartwatch/HUD displays. |

---

## 📊 Community & Market Validation

To ensure our solution addresses real user needs before scaling hardware production, we conducted structured concept and prototype validation with **35 participants** (including students, academic evaluators, and general guests) using our visual prototype, poster, and explanatory video:

| Validation Metric | Key Result | Breakdown |
| :--- | :--- | :--- |
| **Concept Clarity** | **91.4% High Clarity** | **80.0%** rated workflow clarity **5/5**; **11.4%** rated **4/5**. |
| **Social Impact Potential** | **94.3% Transformative** | **80.0%** rated societal impact **5/5**; **14.3%** rated **4/5**. |
| **Primary Use-Case Demand** | **85.7% Cross-Sector** | Selected **All Sectors Combined** (Healthcare, Education, Customer Service, Daily Life). |
| **Investor & Market Viability** | **91.4% Positive** | **74.3%** strong candidate for funding/production; **17.1%** with further technical validation. |

### Top User-Driven Engineering Priorities
1. **Multi-Language & Regional Dialect Support (`80.0%`):** Prioritizing Arabic Sign Language (ArSL) alongside ASL and regional dialects.
2. **Lightweight & Comfortable Ergonomics (`77.1%`):** Flexible, washable fabric integration suitable for all-day wear.
3. **Extended Battery Life (`77.1%`):** Low-power BLE sleep states and efficient battery management.
4. **Compact Form Factor (`28.6%` design insight):** Miniaturizing sensor enclosures based on early user feedback to eliminate bulkiness.

---

## 🗺️ Development Roadmap

### Phase 1: Concept Architecture & Community Validation *(Completed)*
- [x] Define bidirectional hardware-software system architecture.
- [x] Design product concept poster, visual prototype, and [explanatory demo video](https://youtu.be/3IA57upXWeg).
- [x] Conduct community validation survey ($N = 35$) and analyze ergonomic/feature priorities.

### Phase 2: Embedded Hardware & Sensor Acquisition *(In Progress)*
- [ ] Integrate 5-finger flex sensors and `MPU6050` IMU onto a flexible textile glove.
- [ ] Implement `ESP32` firmware for real-time sensor calibration, noise filtering, and BLE packet transmission.

### Phase 3: AI Model Training & Real-Time Inference *(Planned)*
- [ ] Build a labeled multi-gesture dataset covering essential healthcare, educational, and daily phrases.
- [ ] Train and benchmark a low-latency gesture classification model with contextual sentence smoothing.

### Phase 4: Two-Way Companion App & Wearable Integration *(Planned)*
- [ ] Develop companion mobile/wearable interface for real-time Text-to-Speech (TTS) audio output.
- [ ] Integrate live Speech-to-Text (STT) caption streaming to smartwatch/smart-glass interfaces.

### Phase 5: Ergonomic Refinement & Field Testing *(Planned)*
- [ ] Miniaturize PCB enclosure and optimize battery runtime based on validation insights.
- [ ] Conduct end-to-end usability trials with Deaf and hard-of-hearing participants.

---

## 📁 Recommended Repository Structure

```text
SignTalk-AI/
├── docs/                  # Concept poster, pitch presentation, and architecture diagrams
├── validation/            # Survey dataset, statistical charts, and user feedback analysis
├── hardware/              # Schematics, sensor wiring diagrams, and BOM (Bill of Materials)
├── firmware/              # ESP32 / Arduino sensor acquisition and BLE streaming code
├── ai-model/              # Gesture dataset preprocessing, training notebooks, and TFLite models
└── README.md              # Project documentation
```

---

## 🌍 Real-World Applications

* **🏥 Healthcare:** Enabling Deaf patients to communicate symptoms, allergies, and questions directly to doctors and pharmacists without waiting for an interpreter.
* **🎓 Education:** Supporting inclusive classroom participation and interactive sign language learning for students and educators.
* **🏢 Public & Customer Services:** Facilitating smooth, dignified interactions in banks, airports, retail stores, and government centers.
* **💬 Everyday Independence:** Empowering spontaneous, natural conversations with friends, colleagues, and the wider community.

---

## 🤝 Contributing & Collaboration

We welcome feedback, hardware/ML collaboration, and testing partnerships from researchers, engineers, and members of the Deaf community. Feel free to open an **Issue** or submit a **Pull Request** to contribute.