# Monetary Agent — AI-Powered Personal Finance SaaS

> Open-source AI assistant that replaces your expense tracker.
> Register transactions via photo, voice, or text. Migrate from any app automatically.
>
> **Live in production · Freemium model · Competing in top 50 Finance apps (Play Store)**

---

## The Problem It Solves

Every existing expense tracker has the same UX: open app → tap "+" → fill 5 fields → save.

**Monetary Agent replaces that entire flow with:**
- Take a photo of your receipt → AI extracts all line items as separate transactions
- Say "I spent $45 at the supermarket" → logged instantly
- Screenshot a bank transfer → AI parses amount, merchant, category
- Already using Fintonic/Wallet/Spendee? Import your CSV → AI migrates everything

---

## Key Features

### Multimodal Transaction Entry

**Receipt OCR → Multiple Transactions**
Upload a receipt photo. The AI doesn't just read the total —
it parses each individual item, maps categories automatically,
and creates one transaction per item. A single photo can register 10+ entries.

```
Input:  [photo of supermarket receipt]
Output: 12 categorized transactions with amounts, names, and auto-detected category
Time:   ~3 seconds
```

**Voice Registration**
Say what you spent in natural language. No forms, no taps.
```
"Pagué 8500 pesos en nafta con tarjeta de crédito"
→ Expense: $8,500 · Category: Transport · Method: Credit card
```

**Screenshot Parsing**
Bank app notification, WhatsApp transfer confirmation, digital receipt —
screenshot it, the AI reads it.

### AI Migration (Competitive Moat)

The hardest part of switching apps is the data. Monetary Agent solves it:

1. Export your data from any app as CSV
2. Upload to Monetary Agent
3. AI maps their column names to our schema automatically
4. Handles currency formats, date formats, category mismatches
5. Review → confirm → done

No manual mapping. No lost history. Switch in minutes, not hours.

### Conversational Finance Assistant

Ask your money questions in plain language:
- "How much did I spend on food last month vs this month?"
- "What's my biggest expense category this week?"
- "Am I on track with my budget?"

The AI has full context of your transaction history and responds with
charts, comparisons, and actionable insights — not just numbers.

---

## Business Model

| Plan | Price | Features |
|------|-------|---------|
| **Free** | $0 | AI models (free tier), 10 queries/day, AdSense |
| **Pro** | ARS $4,990/mo | Unlimited queries, premium models, no ads |
| **Ultra** | ARS $9,990/mo | Pro + API access + priority support + data export |

Payment via **MercadoPago Checkout Pro** — Argentina's dominant payment gateway.

---

## Technical Architecture

```
User input (text/voice/image/QR)
         ↓
POST /api/ai/chat (SSE streaming)
         ↓
buildSystemPrompt()
  ← user context (categories, budgets, recent transactions)
  ← financial rules and formatting instructions
         ↓
OpenRouter API (model selection by plan)
         ↓
Tool calling loop:
  create_transaction()     ← write to DB
  analyze_receipt()        ← vision model for images
  search_transactions()    ← semantic search over history
  render_chart()           ← generate Recharts component
  import_csv()             ← AI-mapped migration
         ↓
TanStack Query invalidation → UI updates in real time
```

### AI Models by Plan

| Plan | Model | Why |
|------|-------|-----|
| Free | Gemini 2.0 Flash (free) | Cost = $0 |
| Pro | Claude Haiku 4.5 | Fast + accurate |
| Ultra | Claude Sonnet 4.6 | Best reasoning |

All routing via **OpenRouter** — model switching without code changes.

---

## Tech Stack

| Layer | Tech |
|-------|------|
| Frontend | Next.js 15 (App Router) + TypeScript strict |
| UI | Tailwind CSS + shadcn/ui + Radix UI |
| State | Zustand + TanStack Query v5 |
| Charts | Recharts v3 |
| Backend | Next.js Route Handlers (SSE streaming) |
| Database | PostgreSQL + Prisma 6 |
| Auth | NextAuth v5 + Google OAuth |
| AI | OpenRouter (multi-model) |
| Payments | MercadoPago Checkout Pro |
| QR | html5-qrcode |
| Voice | Web Speech API |
| Ads | Google AdSense (Free plan) |
| Deploy | Vercel (frontend) + Railway (DB) |

---

## Security & Data

- **AES-256-GCM encryption** for all financial data at rest
- API keys stored encrypted in DB, never in client
- Rate limiting on all public endpoints
- Zod validation on every API route
- HMAC signature verification on MercadoPago webhooks

---

## Current Status

- Live in production on Vercel
- 10 active beta testers
- Competing in **top 50 Finance apps** category on Play Store
- Open source — contributions welcome

---

## Roadmap

- [ ] **CSV AI Migration** — import from any app (in progress)
- [ ] **Shared wallets** — split expenses with family/roommates
- [ ] **Budget alerts** — AI warns before you overspend
- [ ] **Bank sync** — automatic import via Open Banking
- [ ] **Tax export** — structured report for accountants

---

## Why This Matters for AI Engineering

This project demonstrates:

- **Multimodal AI pipelines**: vision (receipt OCR), audio (voice), text — unified agent
- **SSE streaming**: real-time AI responses without polling
- **Tool calling**: structured function calls for DB writes and chart rendering
- **Cost management**: model routing by plan to control LLM spend
- **Production SaaS**: auth, payments, rate limiting, encryption — not a demo
- **Market validation**: real users paying for AI features

---

## Built by

**Alessandro Trimarco** — AI Solutions Engineer
- GitHub: [github.com/AlessandroTrimarco](https://github.com/AlessandroTrimarco)
- Company: [Vitali Solutions](https://github.com/AlessandroTrimarco)

*Built with Claude Code + MCP tooling + OpenRouter.*
*Designed to demonstrate what one engineer with AI leverage can ship.*
