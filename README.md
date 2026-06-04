# MindReflect AI

> An AI-powered CBT support platform that explores how Large Language Models can provide reflective support between therapy sessions while maintaining clear therapeutic boundaries.

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-App-red)
![Firestore](https://img.shields.io/badge/Google-Firestore-orange)
![LLM](https://img.shields.io/badge/LLM-Powered-green)

## Why I Built This

Most digital mental health tools rely on static worksheets, reminders, or symptom tracking. Through my MSc dissertation research, I explored whether conversational AI could better support reflection and CBT practice between therapy sessions.

MindReflect investigates how different AI conversational styles impact user engagement, reflection depth, and perceived support.

---

## Key Features

### 🧠 Dual AI Personas

**Listener**

* Empathetic and reflective
* Focuses on active listening and emotional validation

**Guide**

* Structured and CBT-inspired
* Encourages problem-solving and actionable next steps

### 📊 Analytics Dashboard

Built a research dashboard that measures:

* User engagement
* Reflection depth
* Advice frequency
* Persona fidelity
* Safety response compliance

### 🔒 Safety-Focused Design

* Crisis-response safeguards
* Clear AI-not-therapist boundaries
* Anonymous conversation logging
* Human oversight principles

---

## Tech Stack

**Frontend**

* Streamlit

**Backend**

* Python

**AI**

* Cohere
* Gemini
* Hugging Face

**Database**

* Google Firestore

**Analytics**

* Pandas
* NumPy

---

## Highlights

* Designed and developed a full-stack AI application
* Created a multi-provider LLM architecture
* Implemented dual-prompt conversational personas
* Built a Firestore-based research data pipeline
* Conducted mixed-methods user research with 19 participants
* Designed metrics to evaluate AI role fidelity and engagement

---

## Architecture

```text
User
  ↓
Streamlit App
  ↓
Listener / Guide Persona Layer
  ↓
LLM Providers
(Cohere • Gemini • Hugging Face)
  ↓
Firestore
  ↓
Analytics Dashboard
```

---

## Research Outcome

The study found that users preferred a combination of empathetic listening and structured guidance, while also highlighting the challenge of maintaining consistent AI personas over longer conversations.

The project demonstrates how AI can augment mental health support while reinforcing the importance of human therapists in the loop.

---

## Author

**Mansi Ramteke**

UX Designer • Front-End Developer • HCI Researcher

Interested in Human-Centred AI, Digital Health, Conversational Interfaces, and AI-Augmented User Experiences.
