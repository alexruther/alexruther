# Alexander Rutherford

I build software where a user action becomes a durable business event.

Most of my work sits below the interface layer, where product intent turns into application state, payment logic, automation, AI output, API behavior, and operator control.

```txt
USER INTENT
   ↓
VALIDATION
   ↓
STATE TRANSITION
   ↓
AUTOMATION / API EVENT
   ↓
RECOVERY PATH
   ↓
OPERATOR VISIBILITY
```

## Operating Layer

I focus on product systems that become complex after real usage starts.

```txt
AI WORKFLOWS
Outputs need review, memory, status, usage logs, and traceability.

BILLING SYSTEMS
Payments need entitlement logic, retries, reconciliation, and access control.

MARKETPLACES
Buyers, vendors, listings, bookings, payments, and admins need aligned state.

INTERNAL TOOLS
Teams need queues, ownership, status history, follow-up rules, and reporting.

API-HEAVY SAAS
External events need logs, replay paths, boundary control, and recovery.
```

## Engineering Bias

I prefer explicit behavior over hidden assumptions.

```txt
State before screens
Events before integrations
Review paths before automation
Entitlements before checkout
Visibility before scale
Recovery before production traffic
```

## Current Focus

```txt
AI SaaS
  ├─ LLM workflows
  ├─ RAG pipelines
  ├─ Reviewable outputs
  └─ Usage logs

Fintech Workflows
  ├─ Stripe events
  ├─ Subscriptions
  ├─ Entitlements
  └─ Reconciliation

Marketplace Systems
  ├─ Listings
  ├─ Roles
  ├─ Approvals
  └─ Booking flows

Internal Operations
  ├─ Intake
  ├─ Queues
  ├─ Ownership
  └─ Reporting
```

## Technical Surface

```txt
Frontend       Next.js, React, TypeScript, Tailwind
Backend        Node.js, FastAPI, C#, Go, Java
Data           PostgreSQL, Supabase, Prisma, Redis
AI             OpenAI API, Claude API, LangChain, RAG
Payments       Stripe, PayPal, webhooks, subscriptions
Cloud          Vercel, AWS, Azure, Docker
```

## Build Standard

A system should make its own behavior observable.

When a payment fails, an AI result changes, a webhook arrives twice, a vendor record is approved, or a task becomes overdue, the product should show what happened, what changed, who owns it, and how it can recover.

That is the line between a working demo and software that survives real usage.
