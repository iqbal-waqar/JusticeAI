<div align="center">

<img src="docs/emblem.png" alt="" width="72">

# Justice AI

**A bilingual legal research assistant and practice workspace for Pakistani lawyers.**

Ask a question of Pakistani law in English, Urdu or Roman Urdu and get an answer built only from real judgments and statutes, every source linked to the court's own document. Then run the practice — clients, cases, hearings, documents and fees — from the same place.

[Features](#what-it-does) · [How it answers](#how-an-answer-is-made) · [Results](#measured-results) · [Architecture](#architecture) · [Report](docs/Justice_AI_Report.pdf)

</div>

<img src="docs/screenshots/landing.jpg" alt="Justice AI landing page">

## Why

Pakistani case law is published as PDFs scattered across court websites, searchable only by title or citation. Finding the authority for one point of law takes hours. General chatbots fill the gap by inventing cases: in *Mata v. Avianca* (2023) a lawyer was sanctioned for filing six judgments that ChatGPT had made up, and a Stanford study found general-purpose models hallucinate in 58–88% of answers about case law.

Justice AI answers **only from retrieved sources**, checks each citation against them, and says plainly when the law it was asked about is not in its collection.

## What it does

**Legal research**
- Questions in **English, Urdu or Roman Urdu**, typed or spoken; answers in the language asked, with case names and citations kept in English.
- A collection of **87,450 indexed passages** from judgments of the Supreme Court, the Lahore and Islamabad High Courts and Punjab district courts, plus federal and Punjab statutes, the full PPC and Cr.P.C., and the LHC Rules and Orders.
- Every source **links to the court's own PDF**. Citations that cannot be verified are marked. When nothing on point is found, the system says so instead of guessing.
- Corrects common slips (Section 497 *PPC* when 497 *Cr.P.C.* is meant) and maps Indian provisions to their Pakistani equivalents.

**Case summariser** — upload a judgment or case file as PDFs or phone photos; scanned pages are read with OCR; a page-referenced brief is written in English or Urdu: parties, facts, issues, arguments, findings, decision, statutes and precedents.

**Practice workspace**
- **Court Case Auto-Fill** — fills a case record from the Lahore High Court and Punjab district court portals by case number, FIR or a judge's cause list, and files the proceedings in the case diary.
- **Hearing reminders** by email and WhatsApp, two days and one day before.
- **Daily legal tip** each morning, written from a passage of the collection and sent by email and WhatsApp.
- **Encrypted document vault** (AES-256-GCM) with a full access log.
- **Maker-checker billing** in rupees, with PDF client statements.
- **Client portal** (password-free, one-time code) and a public **lawyer directory**.
- Firms with owner, partner, associate and clerk roles; the whole interface in **English and Urdu** with right-to-left layout.

<table>
<tr>
<td width="50%"><img src="docs/screenshots/research-answer.jpg" alt="Research answer in English with bold statutes and cited cases"></td>
<td width="50%"><img src="docs/screenshots/research-urdu.jpg" alt="The same answer in Urdu"></td>
</tr>
<tr>
<td align="center"><sub>Answer with bold provisions, cited judgments and linked sources</sub></td>
<td align="center"><sub>The same question answered in Urdu, citations kept in English</sub></td>
</tr>
</table>

## How an answer is made

The research assistant is **one agent built as a LangGraph state graph of 15 nodes**. A question passes through four stages, with three checks between the search and the user.

```
Question
  │
  ▼
Understand ──── intent, language, search query, section corrections
  │
  ▼
Hybrid search ─ 96 passages by meaning (Voyage voyage-3.5 dense vectors)
  │             96 passages by exact words (BM25), fused with RRF into 48
  ▼
Re-rank ─────── Voyage rerank-2.5-lite orders all 48; top 4 judgments kept
  │             (6 for statute or multi-part questions), ≤ 2 passages each
  ▼
Three checks ── 1. the sections asked about appear in the results
  │             2. relevance gate: each judgment must be proved relevant by a
  │                passage quoted from it, and the quote is verified in the text
  │             3. after writing, every statement is checked against the sources
  ▼
Answer ──────── written only from the kept sources, streamed with citations
```

A weak search is retried once with different phrasings. If nothing passes the relevance gate, the agent replies that the point is not covered. Answers to first questions are cached in Redis.

## Measured results

Evaluated with [Ragas](https://github.com/explodinggradients/ragas) on 20 questions across criminal, civil, family, Punjab and federal law in English, Urdu and Roman Urdu, judged by gpt-4.1-mini against key-point references written from the statutes.

| Metric | Score |
|---|---|
| Faithfulness — statements supported by the retrieved sources | **1.00** |
| Context recall — the needed passages were retrieved | **1.00** |
| Context precision — relevant passages ranked first | **0.97** |
| Factual correctness (recall) — key points of a correct answer present | **0.95** |
| Answer relevancy | 0.82 |
| Not-covered question handled honestly | pass |

Average answer time 21.7 s including the relevance gate and verification. Separately, **71 system test cases** covering sign-up, roles, the vault, billing, notifications, auto-fill against the live court portals and the summariser were run on real data; all met their expected results. Method, per-question scores and limits are in Chapter 6 of the [report](docs/Justice_AI_Report.pdf).

<img src="docs/screenshots/client-portal.jpg" alt="Client portal showing a shared case, hearings and approved fees" width="800">

## Architecture

| Layer | Built with |
|---|---|
| Frontend | React 18, Vite, Tailwind CSS; English and Urdu with RTL |
| API | FastAPI on Uvicorn, Server-Sent Events for streaming, JWT sessions, Firebase for Google sign-in |
| Research agent | LangGraph state graph; OpenAI gpt-4.1-mini in four roles (understand, assess, write, verify) |
| Retrieval | Qdrant with dense (Voyage voyage-3.5, 1,024-dim) and sparse (BM25) vectors, RRF fusion, Voyage re-ranking |
| Data | PostgreSQL (20 tables, Alembic migrations), Redis answer cache, AES-256-GCM vault on local disk or S3-compatible storage |
| Documents | pdfplumber, Tesseract OCR (English + Urdu), vision model for unclear pages |
| Messaging | Gmail SMTP, Meta WhatsApp Cloud API, ElevenLabs speech-to-text |
| Court data | Punjab District Judiciary and Lahore High Court case-status portals |

The backend is layered: routes validate requests, interactors hold the business rules (roles, maker-checker, firm separation), services wrap the agent and external systems. Every query on firm data is scoped to the signed-in user's firm.

## About

Final-year project, BS Computer Science, COMSATS University Islamabad (Sahiwal campus), 2023–2027.
**Waqar Iqbal** and **Ali Haroon**, supervised by Dr. Yawar Abbas Abid and Dr. Inaam-Ul-Haq.

The full report — requirements, design, implementation, testing and evaluation — is in [`docs/Justice_AI_Report.pdf`](docs/Justice_AI_Report.pdf).

> Justice AI is a research aid. Its answers and summaries must be checked by a qualified advocate before being relied on in court.
