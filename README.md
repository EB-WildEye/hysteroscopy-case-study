# Hysteroscopy complexity - an LLM decision-support study

A retrospective diagnostic accuracy study at a hospital gynecology department. From a Hebrew admission note and ultrasound report, the system decides, for each stage of a hysteroscopy, whether it should be performed by a **young specialist** or an **experienced specialist**, and shows the exact words behind every finding. Its decisions are compared with physicians' independent ratings, collected in a blinded rating app built for the study.

> The model's source code is private. The rating app is open source: [Hystro](https://github.com/EB-WildEye/Hystro-).

<p align="center">
  <img src="hysteroscopy-overview.gif" alt="Overview video" width="85%">
  <br>
  <sub><a href="hysteroscopy-overview.mp4">Watch in full quality</a></sub>
</p>


**Role:** sole engineer - pipeline design, model integration, evaluation methodology, infrastructure, both web apps and the rating platform. Clinical rules and annotations by the study's physicians.

**Stack:** AWS Bedrock · Claude Sonnet 4.5 · Python 3.12 · Lambda · API Gateway · Cognito · AWS CDK · AWS Amplify · Next.js · Supabase - Postgres with Row Level Security · Render

---

## The problem it solves

Specialists spend hours deciding who should perform each hysteroscopy, a young or an experienced specialist, stage by stage. It is a structured decision a model can take on. Automating it frees their time for more surgery and clinical procedures, instead of desk work.

## By the numbers

| | |
|---|---|
| **101** | cases in a split drawn once: **30** development, **71** held out |
| **17** | clinical features, each tagged with a verbatim quote |
| **2** | stages decided per case: diagnostic entry and the operative procedure |
| **3** | physicians rating blind |
| **85** | automated database checks proving the blinding |
| **30 s** | API limit that every request is built to finish within |

## Status

| | |
|---|---|
| **Rating app** | Complete - three physicians rated every case, blinded |
| **Model** | Frozen version run once on the held-out test set |
| **Validation** | Comparison with the physicians' ratings in progress |

---

## Two projects, one study

```mermaid
flowchart LR
    N[De-identified<br/>admission notes] --> M[Complexity model<br/>tags + decision rules]
    N --> H[Hystro rating app<br/>3 physicians, blinded]
    M --> D[Model decision<br/>per stage]
    H --> R[Physician ratings<br/>per stage]
    D --> V[Validation<br/>agreement · Cohen's kappa · Gwet's AC1 · McNemar]
    R --> V
```

## The model

The model works in two phases, each tested on its own:

```mermaid
flowchart LR
    IN[Admission note<br/>+ ultrasound] --> PHI[PHI masking]
    PHI --> T[Phase 1: tagging<br/>Claude on Bedrock<br/>17 clinical features]
    T --> Q{Evidence quote<br/>found in text?}
    Q -- no --> F[Failed extraction]
    Q -- yes --> RULES[Phase 2: decision rules<br/>deterministic code]
    RULES --> OUT[Young or experienced<br/>for diagnostic entry<br/>and for the operative stage]
    OUT --> EXP[Explanation:<br/>each flag + its exact words]
```

- **Every tag carries a verbatim evidence quote.** A quote that does not appear in the source text counts as a failed extraction, so hallucinated findings are caught automatically.
- **No clinical knowledge lives in code.** Features, the glossary of terms, clinical notes and decision thresholds all come from a workbook the physicians own. Changing a rule means changing the workbook, never the code.
- **PHI masking runs before every model call**, even though the notes arrive de-identified.

## Evaluation methodology

- **Split drawn once, before any run:** 30 development cases in batches of 10, and 71 held-out test cases, stratified by pathology type.
- **The test set runs only on frozen code:** the working tree must be clean and the commit must carry a `frozen-` tag.
- **The physicians' ratings stay sealed during development** and are opened only for the final validation.
- **Reproducible runs:** a pinned, dated model version, and a cache keyed on the model, prompt, schema and masking rules, so any change starts a fresh run.
- **Metrics:** agreement, Cohen's kappa, Gwet's AC1 and an exact McNemar test, per stage.

## The product

A doctor pastes an admission note and gets a decision for each stage, with the reasoning shown as tagged findings and the quotes behind them.

```mermaid
flowchart LR
    U[Doctor] --> WEB[Next.js page<br/>AWS Amplify]
    WEB -->|signed in| API[API Gateway<br/>Cognito authorizer]
    API --> L[Lambda<br/>mask · tag · decide]
    L --> BR[Claude on Bedrock<br/>hospital AWS account]
```

<p align="center">
  <img src="demo-decision.png" alt="The decision page on a synthetic case: a decision per stage, the findings with their quotes, and the masked text sent to the model" width="70%">
  <br>
  <sub>A synthetic demo case. Identifiers are masked before the model sees the text, and every finding is highlighted where it was found.</sub>
</p>

Infrastructure is defined as code with AWS CDK. API Gateway's 30-second limit could not be raised, so every request is designed to finish within it.

## Hystro - the blinded rating app

Three physicians rated each case, in two separate steps, without seeing each other's answers.

- **Rating is a card deck.** Each case is two cards, one per stage. Swipe right for a young specialist, left for an experienced one; buttons and arrow keys do the same, and the operative card can also be marked not applicable.

- **Blinding is enforced in the database, not in the UI.** Row Level Security returns only a reviewer's own ratings; another reviewer's rating cannot be read, written or inferred through the API.
- **Append-only audit trail** of every rating change, readable only by the admin.
- **Admin dashboard** with agreement statistics - Fleiss' and Cohen's kappa - disputed cases, and Excel and PDF exports.
- **85 automated database checks** run the real migrations on an in-memory Postgres to prove the blinding rules hold.
- Public repository with no patient data, names or keys.

