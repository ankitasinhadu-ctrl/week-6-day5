# Green Retrofit Audit — Retrofit Audit Template (Path B)

> Completed audit template backing the slide deck `Green_Retrofit_Audit_BANT_Agent.pptx`.
> Functional unit **R = one qualified lead** (one full conversation run through Greet → BANT → Score).

---

**Artifact:** BANT Lead Qualification Agent — a finance-sector autonomous agent built with LangGraph, RAG (Chroma + HuggingFace embeddings), LangChain, delivered via a Streamlit app.
Audited repo: https://github.com/ankitasinhadu-ctrl/Week-4-Day-5-Autonomous-Agent

**Primary user journey:** A lead chats with the Streamlit app → the LangGraph state machine runs **Greet → BANT extract → Score** → the lead is classified hot / warm / cold. A guardrail refuses regulated financial advice. (Note: n8n / Airtable / Telegram routing was *planned but not built*; this audit covers what runs today.)

**Hotspots (compute / data movement):**
1. **LLM inference across every node** — Greet, RAG answer generation, BANT extraction, scoring, and guardrail checks each call the model. Inference dominates energy use.
2. **Embeddings, including repeated work** — the user query is embedded per question, and the *entire knowledge base is re-embedded on every app startup* (pure repeated work). The Chroma vector search itself is comparatively negligible.

**Green opportunities (prioritized):**
1. **Persist the embeddings** — embed the knowledge base once, save the Chroma store to disk, reload on startup; re-embed only on KB change. *Pillar: Energy. GSF pattern: Cache static data.*
2. **Cache answers to common product questions** — reuse responses to frequent generic FAQs instead of a fresh retrieval + LLM call. *Pillar: Energy + Carbon. GSF pattern: Cache static data.*
3. **Smaller model for BANT extraction + scoring** — route these structured tasks to a smaller model, validated by a sample eval (not a blind downgrade). *Pillar: Energy + Hardware. No GSF pattern forced — honest non-match.*
4. **Scale the app to zero when idle / mind the region** — serverless / scale-to-zero hosting so capacity matches the spiky, low traffic; prefer a lower-carbon region where compliance allows. *Pillar: Hardware + Carbon. GSF pattern: Scale infrastructure with user load.*

**What I would measure to prove improvement** (per R = one qualified lead, over 1–2 weeks):
| Metric | Success signal | Ties to fix |
|---|---|---|
| LLM calls per lead | Falls per lead | 2, 3 |
| Tokens per lead | Falls per lead | 2, 3 |
| Startup embedding ops | ~0 after first run | 1 |
| Cache hit rate | ≥ ~30% on FAQs | 2 |
| Sample-eval quality | Holds vs baseline | 3 |
| Idle hours / API cost | Falls | 4 |

Cost and tokens are an honest **proxy** for energy — kWh cannot be read directly from a hosted API.

**Risks / tradeoffs:**
- **Persist embeddings:** stale data if the KB changes without re-embedding → re-embed on update.
- **Cache answers:** stale finance info, and GDPR risk if lead-specific data is cached → cache generic FAQs only, set an expiry.
- **Smaller model:** misclassifying a hot lead as cold (lost revenue) or weakening the compliance guardrail (financial-advice drift) → keep the guardrail strict; ship only if the sample eval holds.
- **Scale-to-zero / region:** cold-start latency works against the fast-response goal; region choice constrained by EU data residency (GDPR).

**Overarching honesty caveats:** measurements are a proxy, not kWh; no unverifiable "carbon neutral" claims; chart values in the deck are illustrative until the measurement plan produces real data.
