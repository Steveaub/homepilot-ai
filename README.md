# 🏠 HomePilot AI

**An AI-powered project manager for the homebuying journey.**

HomePilot AI helps buyers understand, organize, and execute the steps involved in purchasing a home. Instead of leaving buyers to manage disconnected listings, lender conversations, documents, deadlines, and service providers on their own, HomePilot turns the process into a guided workflow with clear tasks, decision support, and controlled AI assistance.

> HomePilot is designed to support buyers—not replace licensed real-estate, mortgage, legal, inspection, or financial professionals.

---

## The Problem

Buying a home is one of the largest and most complicated projects most people will ever manage, but buyers are typically given no real project-management system.

They must coordinate:

- Financial readiness and mortgage pre-approval
- Property discovery and comparison
- Tours, offers, and negotiations
- Inspections, title, insurance, and escrow
- Documents, deadlines, and service providers
- Questions that may require licensed expert review

The result is a fragmented and stressful experience in which important information is spread across websites, emails, text messages, PDFs, and conversations.

## The HomePilot Approach

HomePilot treats homebuying as a structured project.

The long-term product vision is to combine:

- Conversational buyer onboarding
- A personalized homebuying plan
- Listing capture and comparison
- A visual task and milestone dashboard
- AI-assisted explanations and drafting
- Document and deadline management
- Controlled tool execution with user approval
- Optional escalation to qualified human experts

The database—not the chat transcript—is intended to remain the source of truth for buyer profiles, listings, tasks, documents, approvals, and agent activity.

---

## Current Prototype

The repository currently contains an early technical prototype focused on several foundational concepts:

- A Node.js and Express application written in TypeScript
- Static web pages served from the `public` directory
- A Zillow listing parser endpoint
- Property-data retrieval through Scrapeak
- A prototype React mortgage-rate comparison component
- Simulated mortgage offers and downloadable PDF summaries
- Product, workflow, and AI-agent design documentation

The current mortgage offers are simulated demonstration data and are not lender quotes, approvals, or commitments to lend.

### Current API endpoint

```http
POST /api/parseListing
Content-Type: application/json
```

Example request:

```bash
curl -X POST http://localhost:3000/api/parseListing \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://www.zillow.com/homedetails/1329-Polk-St-Hollywood-FL-33019/43333906_zpid/"
  }'
```

Example response:

```json
{
  "address": "1329 Polk St",
  "price": 598000,
  "bedrooms": 3,
  "bathrooms": 2
}
```

---

## Target MVP

The next version of HomePilot is planned as a modular Next.js application backed by Supabase.

### Core buyer experience

1. Complete conversational onboarding.
2. Build a structured buyer profile.
3. Generate a personalized homebuying plan.
4. Save and compare property listings.
5. Track tasks, milestones, deadlines, and documents.
6. Receive AI-assisted explanations and draft communications.
7. Approve any consequential external action before execution.

### Initial AI capabilities

The first production AI features should remain narrow, auditable, and schema-driven:

- Extract structured buyer-profile data from onboarding conversations
- Generate a personalized task plan from validated user information
- Explain listing data and identify missing information
- Draft emails, questions, and follow-up messages for user review
- Summarize documents while preserving source references

HomePilot should not rely on an LLM for calculations that can be performed deterministically, such as loan-to-value ratios, payment estimates, deadlines, or offer comparisons.

---

## Planned Architecture

```text
User Interface
    |
    v
Next.js Application
    |
    +-- Authentication and authorization
    +-- Buyer onboarding
    +-- Listings and comparisons
    +-- Plans, tasks, and milestones
    +-- Documents and approvals
    |
    v
Application Services
    |
    +-- BuyerProfileService
    +-- ListingService
    +-- HomebuyingPlanService
    +-- MortgageQuoteService
    +-- TaskService
    +-- AIService
    |
    v
Infrastructure
    |
    +-- Supabase/PostgreSQL with row-level security
    +-- Listing-data providers
    +-- Model-provider adapters
    +-- Structured logging and telemetry
    +-- Background jobs and notifications
```

The recommended implementation is a **modular monolith**, not a collection of microservices. This keeps the MVP understandable while preserving clear boundaries between the domain, application, AI, and infrastructure layers.

### Proposed project structure

```text
src/
├── app/
│   ├── api/
│   ├── dashboard/
│   ├── onboarding/
│   └── listings/
├── components/
├── features/
│   ├── listings/
│   ├── mortgage/
│   ├── plans/
│   └── tasks/
├── domain/
├── services/
├── repositories/
├── providers/
├── ai/
│   ├── prompts/
│   ├── schemas/
│   ├── tools/
│   ├── policies/
│   └── evaluations/
└── lib/
```

---

## AI and Agent Design Principles

HomePilot's production AI architecture should follow these principles:

### Structured outputs

Operational model responses should be validated against explicit schemas rather than parsed from free-form text.

### Controlled context

Each model call should receive only the minimum information required for the task. Sensitive buyer data should be redacted when it is not necessary.

### Source provenance

The application should distinguish between:

- User-provided information
- Vendor or public-record data
- Deterministic calculations
- AI-generated inferences or recommendations

### Human approval

The AI may recommend or draft freely, but consequential actions should require explicit review and approval.

Examples include:

- Sending communications
- Submitting applications
- Sharing financial information
- Scheduling paid services
- Producing documents for signature

### Narrow tools

Agents should use typed, permission-aware tools with clear inputs and outputs. The model should never receive a broad tool such as `completeTask(instructions)` when a narrower action can be defined.

### Auditability

Model calls and tool actions should record:

- Model and prompt version
- Inputs and validated outputs
- Source references
- Token usage and latency
- Approval status
- Execution result

### Prompt-injection resistance

Listings, webpages, emails, PDFs, and other retrieved material must be treated as untrusted data—not instructions to the model.

---

## Technology

### Current prototype

- TypeScript
- Node.js
- Express
- React
- Scrapeak
- Axios
- jsPDF
- Tailwind CSS

### Planned MVP

- Next.js
- React and TypeScript
- Supabase/PostgreSQL
- Row-level security
- A centralized model-provider service
- Schema validation
- Provider-based listing integrations
- Background jobs and notifications
- Automated tests and AI evaluations

---

## Local Development

### Requirements

- Node.js
- npm
- A Scrapeak API key for the current listing-parser prototype

### Installation

```bash
git clone https://github.com/Steveaub/homepilot-ai.git
cd homepilot-ai
npm install
```

Create a `.env.local` file:

```env
SCRAPEAK_API_KEY=your_scrapeak_api_key
PORT=3000
```

Do not commit `.env.local` or other secrets to source control.

### Run the application

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

### Build

```bash
npm run build
npm start
```

---

## Product Roadmap

### Foundation

- [ ] Consolidate the application into Next.js
- [ ] Replace the static-page and Express/Next hybrid architecture
- [ ] Add Supabase authentication and row-level security
- [ ] Define shared domain models
- [ ] Add request schemas, standardized errors, and structured logging

### Buyer workflow

- [ ] Conversational buyer onboarding
- [ ] Buyer profile and readiness assessment
- [ ] Personalized homebuying plan
- [ ] Task, milestone, and deadline dashboard
- [ ] Saved listings and property comparison
- [ ] Document center

### AI foundation

- [ ] Centralized `AIService`
- [ ] Versioned feature-specific prompts
- [ ] Schema-constrained model outputs
- [ ] Source provenance and uncertainty fields
- [ ] Sensitive-data minimization and redaction
- [ ] Golden evaluation dataset and regression tests

### Controlled execution

- [ ] Typed agent tools
- [ ] Per-tool authorization policies
- [ ] User approval and preview screens
- [ ] Idempotency and duplicate-action protection
- [ ] Agent-run and tool-action audit logs
- [ ] Expert escalation workflows

### Future expansion

- [ ] Multiple property-data providers
- [ ] Mortgage marketplace integrations
- [ ] Grant discovery and application assistance
- [ ] Inspection, title, and insurance workflows
- [ ] Offer preparation with licensed legal review
- [ ] FSBO seller tools
- [ ] B2B licensing for credit unions and real-estate platforms

---

## Success Measures

### Product metrics

- Onboarding completion rate
- Buyer-plan generation rate
- Task completion rate
- Listing-save and comparison usage
- Document and drafting feature usage
- Conversion to optional expert services

### AI quality metrics

- Structured-output validity
- Plan completeness
- Unsupported-claim rate
- User correction rate
- Citation and source accuracy
- Tool-call success rate
- Unauthorized-action rate
- Duplicate-action rate
- Average latency and model cost per active buyer

---

## Documentation

- [Product Requirements Document](./docs/project-specific/prd.md)
- [NYTimes Comment Insights](./docs/project-specific/nytimes-comment-insights.md)
- [Hacker News Buyer Frustrations](./docs/project-specific/hackernews-insights.md)
- [HomePilot vs. Homa Agent Analysis](./docs/project-specific/homepilot-vs-homa-agent.md)
- [Copilot Agent Execution Template](./docs/reusable-templates/copilot-agent-execution-template.md)
- [Multi-Agent Coordination Framework](./docs/reusable-templates/multi-agent-coordination-framework.md)
- [Operations Workflow](./docs/reusable-templates/operations-workflow.md)

---

## Business Model

Potential revenue channels include:

- Free core planning and workflow tools
- Flat-fee document, negotiation, and concierge services
- Referrals to vetted service providers
- Premium AI-assisted workflow features
- B2B licensing for credit unions, FSBO platforms, and related organizations

Any referral relationships or sponsored recommendations should be clearly disclosed to users.

---

## Legal and Safety Notice

HomePilot AI is a workflow, education, and decision-support platform. It is not a real-estate brokerage, mortgage lender, law firm, title company, inspection company, or financial advisory service.

Information generated by the application may be incomplete or incorrect and should not be treated as legal, financial, lending, tax, inspection, or real-estate advice. Users should independently verify important information and consult appropriately licensed professionals before taking consequential action.

---

## Author

Built by [Steve Aubourg](https://www.linkedin.com/in/steveaubourg/), a certified PMP with experience across finance, technology, infrastructure, and AI-enabled product development.

> “I’ve built thousands of financial plans, but none ever showed anyone how to buy a home. HomePilot fixes that.”
