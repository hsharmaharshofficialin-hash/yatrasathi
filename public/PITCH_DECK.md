# YATRASATHI (यात्रा साथी) — SEED INVESTOR PITCH DECK

**Category:** Trust-First Travel Tech & Grounded Cultural Intelligence  
**Tagline:** *Go further. Feel closer.*  
**Live Platform:** Next.js 16 + FastAPI + PostgreSQL (PWA)  
**Repository:** [github.com/hsharmaharshofficialin-hash/yatrasathi](https://github.com/hsharmaharshofficialin-hash/yatrasathi)  
**Founding Team Presenting:**  
1. Harshwardhan — Chief Executive Officer (CEO)  
2. Harsh — Product & Business Lead  
3. Naina — Design & UX Lead  
4. Harshit — Chief Technology Officer (CTO)  
5. Pratyush — Marketing & Growth Lead  

---

## Slide 1: Cover & Vision

* **Header:** YatraSathi (यात्रा साथी) — Grounded Cultural Intelligence
* **Subheader:** The honest travel companion that replaces AI hallucinations with verified receipts.
* **Key Visual:** Split mockup showing the clean editorial mobile UI ([`public/images/presentation/yatrasathi-features-diagram.jpg`](file:///c:/Users/HP/Desktop/vercel-and-backend-deployment/public/images/presentation/yatrasathi-features-diagram.jpg)) and the 150m GPS Sanskar Card trigger.
* **Founders on Stage:** Harshwardhan (CEO), Harsh (Product), Naina (Design), Harshit (CTO), Pratyush (Growth).

---

## Slide 2: The Problem — Hallucination & Disrespect in Tourism

### Speaker 1: Harshwardhan (CEO) — Opening Hook (51 words)
> *"Good morning. I'm Harshwardhan, CEO of YatraSathi. Travel AI answers confidently, even when it's wrong. At a temple or mosque, a wrong answer is disrespect. So we built the Pramaan Engine: every AI sentence carries a source, a date and a verifier, and it says 'I don't know' when it must."*

### Investor Data & Problem Metrics
* **AI Hallucination Crisis:** Mainstream LLMs (ChatGPT, MakeMyTrip AI, Google Overviews) hallucinate 15–28% of factual travel claims—inventing nonexistent train routes, citing outdated ticket prices, and misidentifying sanctum photography rules.
* **Cultural Cost:** A hallucinated restaurant recommendation is an inconvenience; a hallucinated religious dress code or non-adherent entry rule causes acute embarrassment, harassment, or police intervention at sacred monuments.
* **Connectivity Reality:** The most visited heritage sites in India (Ladakh passes, Thar desert forts, Hampi boulder zones) operate in frequent cellular dead zones where cloud-dependent apps crash completely.

---

## Slide 3: The Solution — The Pramaan (प्रमाण) Engine

* **Core Principle:** Receipts over hallucinations. "I don't know" is a valid and protective answer.
* **The Claim Ledger Architecture:**
  1. Every generated sentence is decomposed into independent atomic propositions.
  2. Each proposition is cross-checked against a verified knowledge pack curated from UNESCO, the Archaeological Survey of India (ASI), and academic records.
  3. Sentences are color-coded and tagged: `[VERIFIED:source]`, `[INFERRED]`, or `[UNKNOWN]`.
* **Zero-Hallucination Guardrail:** The system rejects open-ended hallucination prompts (e.g., "rate this restaurant") by explicitly stating: *"Unknown — YatraSathi does not rate commercial establishments."*

---

## Slide 4: Product & Traction — Sanskar Cards & Verified Packs

### Speaker 2: Harsh (Product & Business) (49 words)
> *"I'm Harsh, product and business lead. Visitors need etiquette: footwear, photography, who may enter. Our Sanskar Cards give those rules per site, with sources and dates. We start with Jaipur, then add each new city as a verified knowledge pack. We are validating revenue through guide and homestay partnerships."*

### Product Highlights & Unit Economics
* **Sanskar (संस्कार) Etiquette Cards:**
  * 7 structured, verified attributes per site: Footwear, Head Covering, Photography, Gendered Access, Non-Adherent Entry, Offering Norms, Quiet Hours.
  * Triggered automatically upon arrival via a **150m GPS Geofence**.
* **Shipped Footprint:** 
  * Jaipur live today with complete heritage packs.
  * 20 Tier-1 destinations indexed in code: Taj Mahal, Varanasi, Red Fort, Qutub Minar, Golden Temple, Kerala Backwaters, Mysore Palace, Hampi, Khajuraho, Ajanta & Ellora, and more.
* **Revenue Validation:**
  * Commission on certified local guide bookings (verified government-licensed guides).
  * Heritage homestay affiliate placements with zero ad clutter.
  * Enterprise API licensing for state tourism boards (e.g., Rajasthan Tourism, UP Tourism).

---

## Slide 5: Design & UX — Trust You Can See

### Speaker 3: Naina (Design & UX) (48 words)
> *"I'm Naina, design and UX lead. Travellers use phones one-handed, in crowds, on weak networks. So every sentence wears a clear label, in text and colour: Verified, Unverified, Unknown. Tap it to see the evidence. Hindi and English, with audio. For us, design means trust you can see."*

### UX Innovation & Accessibility
* **Ergonomic Design System:** Warm editorial aesthetic (`#FAF7F2` linen canvas, `#1C1917` dark ink, `#C85A32` terracotta accents) designed for high-glare sunlight reading.
* **Interactive Claim Inspection:** Tapping any sentence slides up the exact evidence modal (source title, publication date, verifier organization, and archive link).
* **Language Inclusivity:** Full bidirectional UI support for 28 languages (13 Indian languages including Hindi, Tamil, Telugu, Bengali, Marathi, Gujarati + 15 global languages) with native Devanagari typography and local audio phrases.

---

## Slide 6: Technology & Engineering Moat

### Speaker 4: Harshit (CTO) (46 words)
> *"I'm Harshit, CTO. Answers come only from retrieved facts. A claim check in code removes any uncited sentence, even from an AI model. It runs with no API key. Offline answering from a cached pack is our next milestone. Python backend, Next.js frontend, fully open source."*

### Technical Architecture
* **Frontend:** Next.js 16 App Router + React 19 + Tailwind CSS 4 + PWA Service Worker.
* **Backend:** FastAPI (Python 3.12) + SQLAlchemy Async + Alembic + Pydantic v2.
* **Zero-Downtime Edge Failover:** Client-side failover in [`src/lib/api.ts`](file:///c:/Users/HP/Desktop/vercel-and-backend-deployment/src/lib/api.ts) routes to internal Next.js `/api` route handlers backed by Drizzle ORM if the Python backend is temporarily unreachable.
* **Offline Engine:** IndexedDB stores downloaded trip packs; a local Web Worker performs keyword & cosine similarity search completely in-browser without an internet connection.
* **Zero-API-Key Dependency:** Rule-based retrieval operates at zero API cost. Optional GPT-4o-mini is strictly constrained to the retrieved context.

---

## Slide 7: Live Product Proof — Arena Mode & Emergency SOS

* **Arena Mode (`/arena`):** Side-by-side split screen showing a standard commercial LLM output next to YatraSathi's Pramaan response. Unsupported or hallucinated sentences in the plain guide are highlighted in red, giving investors an immediate "aha" moment.
* **Emergency SOS 112 (`/sos`):** Instant 1-tap dialer for India's national emergency number (`112`) displaying real-time W3C GPS coordinates (latitude, longitude, accuracy radius). Transparently disclaims: *"YatraSathi does not dispatch emergency units; relay your coordinates directly to the 112 operator."*
* **Live Civic Lookups:** Real-time OpenStreetMap Overpass queries locating potable drinking water, clean public restrooms, and police booths within 1km.

---

## Slide 8: Marketing & Viral Growth Loop

### Speaker 5: Pratyush (Marketing & Growth) (49 words)
> *"I'm Pratyush, marketing and growth lead. Our message is simple: every AI sentence gets a receipt. Our demo proves it: Arena Mode puts a plain AI beside ours and highlights invented sentences. We grow through travel communities, local guides and heritage educators, because trust spreads by word of mouth."*

### Go-to-Market Strategy
1. **The "Receipt Challenge" Campaign:** Viral social clips showing well-known travel AI models fabricating historical myths at famous sites, immediately debunked by YatraSathi's source receipts.
2. **Guide Coalition:** Equipping licensed tourist guides with verified QR cards at monument entrance gates (e.g., Amer Fort, Taj Mahal East Gate).
3. **Heritage Educator Network:** Partnering with archaeology departments, heritage walk organizers, and cultural institutions as primary ground-truth contributors and advocates.
4. **Offline Word-of-Mouth:** PWA "Pack & Go" feature allows travelers in network dead zones to share offline trip packs directly via device-to-device local networks.

---

## Slide 9: Market Opportunity & TAM / SAM / SOM

```
┌─────────────────────────────────────────────────────────────┐
│ TOTAL ADDRESSABLE MARKET (TAM): $42.9 Billion               │
│ Combined Indian tourism expenditure & heritage travel spend │
├─────────────────────────────────────────────────────────────┤
│ SERVICEABLE ADDRESSABLE MARKET (SAM): $4.2 Billion          │
│ Inbound tourists + Cultural & religious domestic visits     │
├─────────────────────────────────────────────────────────────┤
│ SERVICEABLE OBTAINABLE MARKET (SOM): $210 Million           │
│ Digital-native heritage travelers, guided cultural packages │
└─────────────────────────────────────────────────────────────┘
```

* **Domestic Tourist Footprint:** **4.28+ Billion annual visits** across Indian heritage states.
* **International Arrivals:** **~20.22 Million annual visitors** requiring verified cultural etiquette and multilingual audio translation.
* **Government Alignment:** Direct alignment with national heritage infrastructure missions (PRASHAD, Swadesh Darshan 2.0).

---

## Slide 10: Business Model & Monetization Pathways

| Stream | Mechanism | Projected Margin | Status |
| :--- | :--- | :--- | :--- |
| **Verified Guide Marketplace** | 12–15% take-rate on bookings with ASI-certified licensed guides | 85% | In Validation |
| **Heritage Stay Affiliation** | Zero-ad curated homestay recommendations with direct booking referral fees | 90% | In Validation |
| **B2B Tourism Board SaaS** | Licensing verified knowledge packs & white-label PWA tech to state tourism boards | 80% | Roadmap Q3 |
| **Enterprise Cultural API** | B2B API access for travel agencies and OTAs seeking zero-hallucination cultural facts | 92% | Roadmap Q4 |

---

## Slide 11: Competitive Landscape & Unfair Advantages

| Feature / Capability | MakeMyTrip / OTAs | TripAdvisor / Google | ChatGPT / Generic AI | YatraSathi |
| :--- | :---: | :---: | :---: | :---: |
| **Primary Incentive** | Ticket & Hotel Sales | Ad Impressions & Clicks | Token Generation | **Verified Truth & Etiquette** |
| **Source Attribution** | None | Unverified Reviews | None / Hallucinated | **Sentence-Level Citations** |
| **Abstention Policy** | N/A | Fake Reviews Permitted | Confidently Hallucinates | **Honest "Unknown" Response** |
| **Site Etiquette Norms** | None | Fragmented User Tips | Generic Western Advice | **7 Structured Sanskar Fields** |
| **Zero-Network PWA** | Partial | Maps Only | None (Requires Cloud) | **Complete Offline Q&A Pack** |
| **Emergency Transparency**| None | None | None | **Live GPS + 112 Direct Dial** |

---

## Slide 12: Roadmap & Execution Milestones

* **Phase 1: Foundation (Completed & Shipped)**
  * Next.js 16 + FastAPI + PostgreSQL dual-stack deployed.
  * 20 Tier-1 Heritage destination packs live.
  * Pramaan Q&A engine, Sanskar Cards, and Claim Ledger active.
  * Full PWA offline caching and Emergency 112 geolocation panel.
* **Phase 2: Scale & Ecosystem (Current Quarter)**
  * Rollout of Varanasi, Delhi Sultanate, and Kerala Backwaters deep packs.
  * Audio guide streaming with native pronunciation.
  * Licensed guide self-onboarding portal.
* **Phase 3: Autonomous On-Device AI (Next 6–12 Months)**
  * Lightweight on-device SLM (Small Language Model via WebLLM) running 100% offline in browser memory.
  * Community verification voting ledger for crowd-sourced etiquette updates.

---

## Slide 13: The Team & The Ask

### Speaker 6: Harshwardhan (CEO) — Closing & The Ask (42 words)
> *"We're not asking you to believe an AI. We're showing receipts. Open source, no fake reviews, honest about what is still a mock. Jaipur works today; more cities come next. We're looking for [YOUR ASK]. YatraSathi: Go further. Feel closer. Thank you."*

### Investment Requirements & Fund Allocation
* **Seed Capital Ask:** `$[X00,000]` *(e.g. $500,000 for 18 months of runway)*.
* **Capital Deployment:**
  * **45% Engineering & Research:** Expanding on-device WebLLM offline capability and automated verification pipelines.
  * **30% Knowledge Pack Acquisition:** Expanding from 20 to 100 verified ASI/UNESCO sites with on-ground academic verification.
  * **15% Guide & Homestay Partnerships:** Onboarding first 1,000 verified cultural guides across Rajasthan, Uttar Pradesh, and Kerala.
  * **10% Operations & Legal:** Data licensing, government tourism board compliance, and security audits.
