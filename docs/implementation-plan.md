# Implementation plan: Spec Agent MVP

Nov 27, 2026 · Status: **for review**. No code is written until this plan and
ADRs 0001–0005 are agreed.

This plan covers the **MVP pilot** of the [PRD](prd.md): every requirement marked
**M** (must have). Requirements marked S (v1) and C (v2) are out of scope here,
but the design leaves room for them.

## 1. What we are building, in one picture

A BRD goes in. Findings, questions and a draft partner spec come out. People
answer and sign off. The approved spec is saved.

```mermaid
flowchart LR
    A[BRD file<br/>.docx .pdf .md] --> B[1. Intake<br/>read, mask, hash]
    B --> C[2. Extract<br/>partner profile<br/>AI]
    C --> D{3. Checks}
    D --> D1[Completeness<br/>AI]
    D --> D2[Compliance<br/>AI]
    D --> D3[Failure cases<br/>AI]
    D --> D4[Rules<br/>plain code]
    D --> D5[API contract<br/>plain code]
    D --> D6[Difference<br/>plain code]
    D1 & D2 & D3 & D4 & D5 & D6 --> E[4. Findings → questions<br/>de-duplicated]
    C --> T[5. Test cases<br/>AI]
    E --> F[6. Jira<br/>comment + subtasks]
    E --> G[7. Review screen<br/>sign-off ×3]
    T --> G
    G --> H[8. Approved spec<br/>YAML, versioned]
    L[(Lending context<br/>checklists, lessons,<br/>standard fields,<br/>partner setups)] -.-> D
```

Two kinds of steps, kept apart on purpose (ADR-0004):

| Kind | Steps | Why |
|---|---|---|
| **AI proposes** | Extract profile, completeness, compliance, failure cases, test cases, question wording | Needs reading prose written in many styles |
| **Plain code decides** | Rule conflicts and duplicates, risk test cases, API contract, difference from closest partner | Has one right answer; must give the same result every time (NFR-11) |

## 2. How one review run works (worked example)

Take a synthetic BRD for a DO partner, **SampleLend**.

1. **Intake (INT-01 to INT-05).** The file is read, including Word tables.
   `PAN ABCDE1234F` becomes `<PAN_1>`, `9876543210` becomes `<MOBILE_1>`.
   The masked text is hashed, so a re-run knows whether the BRD changed.
2. **Extract (EXT-01 to EXT-04).** The AI fills a fixed schema: stages, rules,
   API fields, KYC, disbursement. Each rule keeps the sentence it came from:
   `bureau_score >= 680` ← "Bureau score must be at least 680". `salary` is
   mapped to the standard name `monthly_income`. Anything the BRD does not say
   stays empty.
3. **Checks.**
   - *Rules (plain code):* the BRD says income ≥ 25,000 in one place and
     ≤ 20,000 in another. No number satisfies both, so that is a conflict
     (RUL-01). The risk team's test-case sheet says applicant #4 should be
     rejected, but the extracted rules approve them, so that is a mismatch (RUL-03).
   - *API (plain code):* the standard contract requires `date_of_birth`, but the
     partner never sends it (API-01).
   - *Difference (plain code):* SampleLend is 82% similar to FatakPay. It has
     one new stage (`video_kyc`) and one changed rule (bureau score 680 vs 700)
     (DIF-01, DIF-02).
   - *Completeness (AI):* the DO checklist item "Repayment mode" is missing
     (CMP-01).
   - *Compliance (AI):* no grievance officer is named (COM-01).
   - *Failure cases (AI):* the lessons library says "an SMS failure blocked
     loans". The BRD does not say what happens if SMS fails (FAI-01).
4. **Questions (QUE-01 to QUE-03, QUE-06).** Each finding becomes one
   one-sentence question for an owner role (business, risk, tech or
   compliance). Each question has a stable key, so running the same BRD again
   creates no duplicates.
5. **Test cases (TST-01).** Given/When/Then cases are drafted: the happy path,
   each rule at its boundary (679 and 680), a stage timeout, and bad input.
6. **Jira.** A summary comment and one subtask per question are written, and the
   item moves to *Questions open*.
7. **Review screen (REV-01 to REV-03).** Business, risk and tech see everything
   and sign off. Sign-off is blocked while any question is open.
8. **Spec (SPC-01).** The approved spec is written as `SampleLend/v1.yaml` and
   linked to the Jira item.

## 3. Code layout

Python 3.12, one package, run as a container (ADR-0001).

```
spec-agent/
  pyproject.toml
  src/spec_agent/
    domain/        # Pydantic models: PartnerProfile, Rule, Finding, Question,
                   #   ReviewRun, PartnerSpec, SignOff (PRD §7)
    intake/        # readers (docx, pdf, md, txt), masking, hashing   INT-*
    context/       # loads and validates the lending-context YAML     ADM-01
    llm/           # provider interface, Claude adapter, fake for tests,
                   #   schema validation + one retry, masking guard
    agents/        # AI steps: extract, completeness, compliance,
                   #   failure_cases, test_cases                      EXT CMP COM FAI TST
    checks/        # plain code: rules, api_contract, difference      RUL API DIF
    pipeline.py    # runs one review end to end, builds questions     QUE-06
    store/         # runs, findings, questions, sign-offs (SQLAlchemy)
    spec/          # builds and versions the partner spec YAML        SPC-01
    jira/          # REST v3 client, poller, write-back               INT-01 QUE-01..03
    review/        # Streamlit review screen                          REV-01..03
    eval/          # evaluation harness and scoring sheet             EVL-01
    cli.py         # spec-agent review | poll | eval | review-ui
  context/         # lending context as data (NFR-15)
    checklists/do.yaml, cf.yaml, compliance.yaml
    lessons.yaml
    standard_fields.yaml
    partners/<partner>.yaml
  prompts/         # versioned prompt files (NFR-12, NFR-15)
  tests/           # unit tests + synthetic BRDs (never real ones)
  eval/            # past-BRD test set (masked, kept outside Git) + answer key
```

Checklists, lessons, standard fields and partner setups are **data files**.
Business people can change them without code changes (NFR-15).

## 4. Key design choices

| Topic | Choice | Requirement or ADR |
|---|---|---|
| AI provider | A small provider interface. Claude is the first adapter; a fake provider runs all tests offline. Swapping in Northern Arc's approved provider means one new adapter. | NFR-01, NFR-03, ADR-0005 |
| AI output | Every reply is checked against a JSON Schema. An invalid reply is retried once, then logged as failed. | PRD §10 |
| Evidence | A finding with no quote or context reference is dropped. | NFR-07, ADR-0004 |
| Masking | Plain-code patterns for PAN, Aadhaar, mobile, account, IFSC and labelled names. A guard blocks any AI call where a pattern still matches. | INT-04, ADR-0005 |
| Rule conflicts | Rules on the same field are turned into number ranges. If the ranges do not overlap, the rules conflict. Identical rules are flagged as duplicates. | RUL-01, RUL-02 |
| Risk test cases | The risk sheet (CSV or Excel) is run through the extracted rules, and the result is compared with the expected approve or reject. | RUL-03 |
| Similarity | A weighted overlap of stages, rule fields and API fields, scored 0–100%, compared against each live partner of the same business. | DIF-01 |
| Duplicate questions | Question key = source + item ID + field. A key that is already open is not raised again. | QUE-06 |
| Storage | SQLAlchemy: SQLite for local runs and tests, MySQL 8.4 for the pilot deployment. | ADR-0001 |
| Versioning | Every run records the model name, prompt version and context version (Git commit). | NFR-12 |
| Jira | Jira Cloud REST v3 through a service account, polling every 2 minutes, behind an interface so tests use a fake Jira. | INT-01, NFR-04 |

## 5. Build order: slices you can see working

Each slice ends with passing tests and something you can run. The order puts
the plain-code checks first, so they can be shown before any AI key or Jira
access is available.

| # | Slice | You can see | Requirements |
|---|---|---|---|
| 1 | Project skeleton, domain models, lending-context loader, synthetic SampleLend BRD and partner files | `spec-agent context check` validates the context files | ADM-01 |
| 2 | Intake: readers, masking, hashing | `spec-agent intake brd.docx` prints masked text | INT-02, INT-04, INT-05 |
| 3 | Plain-code checks: rules, risk test cases, API contract, difference | Conflicts, mismatches and the closest partner for a hand-written profile | RUL-01..03, API-01, DIF-01..02 |
| 4 | AI layer and extraction | `spec-agent extract brd.docx` gives the profile with source quotes | EXT-01..04 |
| 5 | AI checks: completeness, compliance, failure cases, test cases | Findings with evidence | CMP-01..02, COM-01, FAI-01, TST-01 |
| 6 | Pipeline, questions, run store, spec YAML | `spec-agent review brd.docx --business do` gives a full report and a draft spec | QUE-06, SPC-01, NFR-12 |
| 7 | Jira: poller, comment, subtasks, status change | End to end against a fake Jira; then a real test project once access is granted | INT-01, INT-03, QUE-01..03 |
| 8 | Review screen with sign-off | Streamlit screen; sign-off blocked while questions are open | REV-01..03 |
| 9 | Evaluation harness | Scoring sheet: catch rate, useful-question rate, false alarms, extraction accuracy | EVL-01 |

Slices 1–6 match PRD phase 1 ("Build MVP agents"); slices 7–8 match phase 2
("Jira and review screen"). Slice 9 is needed before the pilot (phase 3).

## 6. Testing

- **Unit tests** for every plain-code check, masking pattern and reader.
  Masking is tested with synthetic PAN, Aadhaar and mobile numbers only.
- **Contract tests** for every AI step against the fake provider: schema
  validation, retry, evidence filtering, masking guard.
- **End-to-end test**: the synthetic SampleLend BRD through the full pipeline
  with a fake provider and a fake Jira. It must find the planted conflict,
  the missing API field and the missing checklist item.
- **Evaluation** with the real provider on the masked past-BRD set, scored by
  someone who did not write the prompts (PRD §10).

## 7. What only Northern Arc can provide

These do not block slices 1–6, which run on synthetic data. They block the pilot.

| Need | For | PRD |
|---|---|---|
| An AI provider and key approved for this use | Slices 4–5 on real BRDs; the evaluation | NFR-01, NFR-03 |
| Jira Cloud or Data Center? A service account limited to PONB | Slice 7 against real Jira | INT-01, NFR-04 |
| 10–15 past BRDs with known issues, masked | Evaluation test set | EVL-01 |
| DO and CF checklists, compliance items and lessons, agreed with business, risk and Priyanka | Context files | CMP-01, COM-01, FAI-01 |
| Current partner setups (stages, rules, API fields) from Vignesh and Mukesh | Difference check | DIF-01 |
| Risk test-case sheets | RUL-03 | RUL-03 |

Until these arrive, the repository ships with **synthetic** context and BRDs,
clearly marked, and the real files are added by Northern Arc without code
changes.

## 8. Decisions needed before coding

1. Accept ADRs 0001–0005 (or say what to change).
2. Development AI provider: use the Claude API with **synthetic data only**
   until Northern Arc approves a provider for real BRDs?
3. Merge the docs branch to `main` first, then build each slice as its own
   pull request?
