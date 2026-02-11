# MELA.ONE — Technical Design Specification

## 1. High-Level Architecture

```
Frontend (Web / PWA)
│
├── AI Orchestration Layer
│   ├── Intent Detection (LLM)
│   ├── Response Structuring
│
├── RAG Layer (City Knowledge Base)
│   ├── Places
│   ├── Ritual Logic
│   ├── En-route Pairings
│   ├── Help Points
│   ├── Accommodations
│
├── Backend APIs (AWS)
│   ├── User Session API
│   ├── Planning API
│   ├── Admin Management API
│
└── External Services
    ├── Google Maps (Navigation)
    ├── Voice APIs (Optional)
```

---

## 2. Frontend Design (Hackathon A Focus)

### Technology Stack
- **Framework**: React / Next.js
- **Styling**: Tailwind CSS / CSS Modules
- **Deployment**: PWA-friendly

### UI Principles
- One action per screen
- Card-based layouts
- Calm color palette
- Icon-first design

### Key Screens
1. **Home** — Entry point with primary actions
2. **Trip Planner Flow** — Multi-step wizard for itinerary creation
3. **Ask & Go** — Natural language query interface
4. **Ritual Planner** — Preference-based ritual recommendations
5. **Lost Mode** — Emergency assistance interface
6. **Accommodation Cards** — Verified lodging options

### Frontend Responsibilities
- AI response handling
- RAG data display
- Map deep links generation
- Offline-first caching (PWA)

---

## 3. AI & RAG Design

### RAG Data Model (Simplified)

```json
{
  "name": "Trimbakeshwar Temple",
  "type": "ritual",
  "paired_with": ["Mahaprasad Hall"],
  "best_time": "morning",
  "crowd_behavior": "high_after_8am",
  "enroute_spots": ["Anjaneri"],
  "coordinates": {
    "lat": 19.9333,
    "lng": 73.5333
  }
}
```

### AI Workflow
1. **User Input** → Natural language query
2. **Intent Detection** → LLM classifies intent (plan, navigate, ritual, emergency)
3. **RAG Retrieval** → Fetch relevant local data
4. **Contextual Reasoning** → Apply crowd index, time, preferences
5. **Structured Response** → Generate cards + actions

### AI Safety Guardrails
- Only retrieve from verified knowledge base
- No external web search
- Explicit "I don't know" for out-of-scope queries
- Admin-reviewed content only

---

## 4. Backend Design (Hackathon B — AWS)

### Suggested AWS Services

| Service | Purpose |
|---------|---------|
| **AWS Lambda** | Business logic execution |
| **API Gateway** | REST API endpoints |
| **DynamoDB** | RAG data storage |
| **S3** | Admin uploads (images, documents) |
| **Cognito** | Sysadmin authentication only |
| **CloudFront** | CDN for static assets |

### API Endpoints

#### User-Facing APIs
- `POST /api/plan` — Generate trip itinerary
- `POST /api/ask` — Natural language query
- `GET /api/accommodations` — Fetch lodging options
- `GET /api/help-points` — Emergency assistance locations

#### Admin APIs (Auth Required)
- `POST /api/admin/accommodations` — Upload new accommodation
- `PUT /api/admin/accommodations/:id` — Update accommodation
- `DELETE /api/admin/accommodations/:id` — Remove accommodation
- `POST /api/admin/help-points` — Add help point
- `POST /api/admin/rag-data` — Upload city knowledge base

### Admin Panel Features
- Upload accommodations with contact details
- Manage help points
- Control content visibility
- Update crowd status manually
- Bulk import city data

---

## 5. Security & Governance

### Access Control
- **No user accounts required** for public features
- **Admin-only write access** via Cognito
- **Read-only public data** for all users

### Data Privacy
- No personal data collection
- Location used only for navigation (not stored)
- Admin data encrypted at rest

### AI Safety
- Guardrails prevent hallucination
- Responses limited to verified data
- Explainability built into recommendations

---

## 6. Deployment Strategy

### Modular Deployment
- **Frontend**: Deployed independently (Vercel/Netlify)
- **Backend**: AWS services per city/region
- **City RAG Data**: Swappable (Nashik → Prayagraj)

### Scalability
- Lambda auto-scales with demand
- DynamoDB on-demand pricing
- CloudFront caching reduces backend load

### Multi-City Support
```
/cities
  /nashik
    rag-data.json
    accommodations.json
  /prayagraj
    rag-data.json
    accommodations.json
```

Each city can be deployed as an independent module.

---

## 7. Technology Choices Rationale

| Choice | Reason |
|--------|--------|
| **React/Next.js** | Fast development, SSR for SEO, PWA support |
| **Tailwind CSS** | Rapid UI prototyping, consistent design |
| **AWS Lambda** | Serverless, cost-effective for variable load |
| **DynamoDB** | NoSQL flexibility for RAG data |
| **RAG over Fine-tuning** | Faster updates, no retraining needed |

---

## 8. Why This Is a Perfect Hackathon System

✅ **Frontend-centric AI** — Judges see intelligent UX  
✅ **Backend-ready** — Scalable AWS architecture  
✅ **Civic & community impact** — Real-world problem solving  
✅ **Real-world deployable** — Not just a demo  
✅ **Scalable & modular** — Multi-city expansion ready  

---

## 9. Future Enhancements (Post-Hackathon)

- Real-time crowd tracking via IoT sensors
- Multilingual voice interface
- Offline-first mobile app (React Native)
- Predictive analytics for crowd management
- Integration with local government systems
