# Product Requirements Document (PRD): FortuneGuard

**Version:** 1.0  
**Track:** Track 5: Secure Digital (FinTech & Security)  
**Target:** UTM Hackathon 2026  

---

## 1. Executive Summary & Problem Clarity (20 Marks)
### 1.1 The Problem
In 2023, Malaysia lost **RM1.3B** to digital scams. Current security solutions are **reactive, boring, and anxiety-inducing**, leading to **"Apathy Friction"**. Users, particularly the elderly, often ignore critical alerts due to cognitive overload or fear-based fatigue.

### 1.2 The Solution: FortuneGuard
FortuneGuard is an AI-native "Trust Layer" that transforms security from a chore into a gamified family experience. It moves beyond simple blacklisting to **proactive, agentic defense** and **social resilience**.

---

## 2. AI Implementation & Technical Execution (25 Marks)
### 2.1 AI Integration Depth (Gemini API)
* **Multimodal Linguistic Analysis:** Uses Gemini 1.5 Flash to analyze the sentiment, urgency, and authority markers in incoming messages (WhatsApp/SMS) to detect social engineering.
* **Contextual Reasoning:** Not just keyword matching. The AI understands the *intent* (e.g., an impersonated LHDN refund vs. a legitimate tax notice).

### 2.2 Agentic Workflow Design
* **The Interceptor Agent:** A background worker that orchestrates a multi-step verification:
    1.  **Extract:** Pulls URLs/Phone numbers.
    2.  **Verify:** Cross-references with RAG-fed NSRC (National Scam Response Centre) datasets.
    3.  **Risk Assess:** Determines if a "Pause & Breathe" intervention is required.
* **RAG (Retrieval-Augmented Generation):** Keeps the AI updated with the latest 2025/2026 scam tactics without retraining.

### 2.3 Technical Complexity & Reliability
* **Architecture:** Java-based microservices utilizing `com.fortuneguard.ai` for agent orchestration and `com.fortuneguard.security` for AES-256 encryption.
* **Scalability:** Designed for high-throughput real-time message scanning.

---

## 3. Innovation & National Relevance (20 Marks)
### 3.1 Originality: The "Digital Keris"
* A culturally resonant gamification mechanic where the user's protective avatar evolves from Bronze to Gold based on "Security Hygiene" and "Scam Drill" performance.
* **Innovation:** Shifting the UX from "Avoiding Loss" to "Gaining Status."

### 3.2 National Strategic Alignment (Malaysia Madani)
* **Local Nuance:** AI fine-tuned for Manglish and Malaysian cultural contexts (e.g., Festive season "Duit Raya" scams, Zakat fraud).
* **Empowerment:** Moving Malaysia from a "Technology Consumer" to a "Technology Creator" in the cybersecurity space.

---

## 4. UI/UX & Presentation (10 Marks)
### 4.1 "Calm Tech" Interface
* **Psychological Intervention:** When a high-risk threat is detected, the UI applies a "Cooling Effect"—dimming the screen and providing a guided breathing prompt to break the scammer's "urgency spell."
* **Guardian Circle:** A simplified dashboard for family members to "vouch" for elderly relatives' transactions, reducing anxiety through social proof.

### 4.2 Accessibility
* **Voice-First Interaction:** High-legibility fonts and voice-query capabilities for users with low digital literacy or visual impairments.

---

## 5. Code Quality & Documentation (15 Marks)
### 5.1 Best Practices
* **Security:** 100% environment-variable driven (Secrets Management).
* **Modularity:** Clean, documented Java code following OOP principles (Swing for GUI, Spring Boot for Backend).
* **Input Validation:** Strict sanitization of all strings before AI processing to prevent prompt injection.

---

## 6. Success Metrics
* **Friction Reduction:** Measured by the user engagement rate with "Shield Drill" notifications.
* **Community Intelligence:** Number of crowdsourced scam reports verified by the AI Agent.
* **Vulnerability Gap:** Time taken to alert a "Guardian Circle" of a potential threat.