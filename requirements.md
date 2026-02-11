# MELA.ONE — Requirements Specification

## 0. System Overview

**MELA.ONE is architected as a modular system so that frontend intelligence and backend infrastructure can evolve independently.**

This AI-powered Civic Navigation & Planning Platform is designed for mass gatherings with:
- **Hackathon A Focus**: Frontend + AI (UX, AI reasoning, RAG, decision-making)
- **Hackathon B Focus**: AWS/Backend (Scalable infrastructure, admin systems, data ingestion, APIs)

---

## 1. Functional Requirements

### 1.1 Core User Features

#### FR-1: AI Trip Planner (Pre-Trip)

**Users must be able to:**
- Select destination (country/state/city)
- Select interests/preferences
- Input trip duration (days)
- Review and curate suggested places
- Generate a day-wise itinerary

**The system must:**
- Allow user control before automation
- Generate balanced day-wise plans
- Provide map-ready navigation links

---

#### FR-2: Ask & Go Navigator (On-Ground)

**Users must be able to:**
- Ask natural-language queries (text/voice)
- Receive concise, actionable suggestions

**The system must:**
- Use local RAG data
- Convert responses into visual cards
- Provide one-tap navigation actions

---

#### FR-3: Ritual Planner

**Users must be able to:**
- Select ritual preferences (peaceful, elder-friendly, etc.)

**The system must:**
- Recommend appropriate locations and timings
- Consider crowd behavior and cultural context
- Provide alternate suggestions if risk increases

---

#### FR-4: Lost-but-Not-Helpless Mode

**Users must be able to:**
- Activate emergency mode with one tap

**The system must:**
- Fetch current location automatically
- Identify nearest verified help point
- Provide voice guidance and navigation
- Work without login or typing

---

#### FR-5: Crowd Calm Index

**The system must:**
- Classify crowd levels as Calm / Busy / Risky
- Display crowd status passively across the app
- Influence AI recommendations dynamically

---

#### FR-6: Accommodation Access System

**Users must be able to:**
- View verified accommodations
- Contact owners directly
- Navigate to the location

**Sysadmin must be able to:**
- Upload accommodations
- Add contact details
- Control availability and visibility

---

## 2. AI Requirements

### AR-1: Intent Detection
The system must use an LLM to infer user intent from inputs.

### AR-2: RAG-Based Local Intelligence
- The system must retrieve information only from a verified local knowledge base
- The AI must not hallucinate unknown places

### AR-3: Explainability
The system must provide simple "Why this?" explanations for recommendations.

---

## 3. Non-Functional Requirements

### NFR-1: Accessibility
- Large touch targets
- Voice guidance
- Minimal text
- Multilingual-ready

### NFR-2: Performance
- Must work on low bandwidth
- Must degrade gracefully if AI is unavailable

### NFR-3: Safety & Trust
- No forced automation
- No public data uploads
- Admin-verified content only

---

## 4. Success Criteria

- Users can plan a trip in under 3 minutes
- Emergency mode activates in under 2 seconds
- AI responses are contextually accurate 95%+ of the time
- System works on 2G networks with graceful degradation
- Zero hallucinated locations in recommendations
