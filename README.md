# Deterministic Legal Cost Calculator

![cover](cover.svg)

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Data%20Pipeline-4169E1?logo=postgresql&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-ORM%20%2F%20Engine-D71F00)
![OpenAI](https://img.shields.io/badge/LLM-OpenAI-412991)
![Gemini](https://img.shields.io/badge/LLM-Gemini-4285F4)
![Pandas](https://img.shields.io/badge/Pandas-Analytics-150458?logo=pandas&logoColor=white)
![AST](https://img.shields.io/badge/Validation-AST%20Static%20Analysis-FFD43B)

> **Rules Engine** — deterministic legal appeal cost calculation with versioned jurisdiction rules, AI-assisted rule generation, and static validation before production promotion.

---

## Overview

Legal appeal cost calculations involve jurisdiction-specific rules, monetary precision requirements, and regulatory compliance — domains where AI hallucination is not an acceptable risk. Any incorrect value has direct financial and legal consequences.

This system addresses that constraint by separating AI from production calculations entirely. Rules are authored offline (optionally assisted by AI), validated against a typed contract, tested against reference cases, and only then promoted to the approved rules registry. The production pipeline consumes only approved rules and executes calculations deterministically.

The technical value lies in three pillars:

- **AI at rule creation, not at execution** — generative models accelerate the authoring of rule candidates, but the calculation path is 100% deterministic, versionable, and auditable
- **Contract enforcement via static analysis** — candidate rules are parsed with Python's `ast` module before any execution, preventing code outside the defined contract from reaching production
- **Full auditability per case** — every calculation records the rule used, the computed value, the status, and the decision fields, enabling per-case reconstruction and legal review

---

## Architecture

```mermaid
flowchart TD
    A[Pending Cases — PostgreSQL] --> B[Pipeline Orchestrator]
    B --> C[Field Normalizer — amounts / dates / jurisdiction]
    C --> D[Approved Rules Registry]
    D --> E{Compatible Rule Found?}
    E -- yes --> F[Deterministic Calculator]
    E -- no --> G[Flag as No Rule Available]
    F --> H[Result — value / status / audit fields]
    H --> I[SQLAlchemy — PostgreSQL Write]
    I --> J[Mark Case as Calculated]

    K[AI Rule Generator — OpenAI / Gemini] -.candidate rule.-> L[AST Static Validator]
    L -.valid contract.-> M[Reference Case Comparator]
    M -.passes benchmark.-> D
    L -.contract violation.-> N[Reject — do not promote]
```

### Architectural Blocks

- **Orchestration** — single-cycle or loop executor that fetches pending cases in configurable batch sizes, driving the normalization-select-calculate-persist flow
- **Rules registry** — approved rules are stored as versioned, jurisdiction-keyed callables; the registry selects the applicable rule based on normalized case fields
- **Deterministic calculator** — executes the selected rule using Python's `Decimal` for monetary precision, producing value, status, and audit observations
- **AI-assisted rule authoring** — AI generates candidate rule implementations; an AST validator checks that the candidate uses only allowed constructs before human review and promotion
- **Quality gate** — a reference comparator runs candidates against benchmark cases before they can be promoted to approved status

---

## Key Technical Challenges

### 1. Keeping AI out of the production calculation path
The core risk was having generative model output influence financial values directly. A model that "usually" returns correct calculations is not acceptable for legal cost computation.

**How I solved it:**
- AI generates rule *candidates* in a separate, offline workflow
- Candidates undergo AST validation and benchmark comparison before promotion
- Production pipeline reads only from the approved rules registry — no AI calls at runtime

### 2. Enforcing rule contracts with static analysis
Even if AI generates syntactically valid Python, it might use constructs outside the allowed contract — external calls, arbitrary imports, file I/O — creating security and reproducibility risks.

**How I solved it:**
- Rules must implement a specific function signature defined in the contract
- The AST validator parses the candidate and rejects any node type outside the allowed set (arithmetic, comparisons, conditionals, `Decimal`, approved field references)
- Contract violations are surfaced with the specific violation reason before any execution

### 3. Monetary precision in financial calculations
Float arithmetic is unsuitable for legal cost calculations where rounding errors accumulate and produce incorrect values.

**How I solved it:**
- All monetary fields are normalized to `Decimal` before calculation
- Rules receive and return `Decimal` values; conversion to float only happens for storage if required by the schema
- Decimal rounding mode is explicit per calculation context

### 4. Normalizing heterogeneous case fields across jurisdictions
Cases from different jurisdictions arrive with varying field formats — date representations, amount formats, jurisdiction name variants — that break rule selection if not standardized first.

**How I solved it:**
- A normalization step runs before rule selection, converting all fields to canonical types
- Jurisdiction codes are mapped to a standardized registry key
- Normalization failures are flagged separately from calculation failures for accurate diagnosis

---

## Tech Stack

| Layer | Technology | Why |
|---|---|---|
| Core language | Python 3.11+ | Strong typing, `Decimal` support, mature ecosystem |
| Rules validation | AST (stdlib) | Static analysis of candidate rules without execution risk |
| Database ORM | SQLAlchemy | Connection management, batch queries, and safe writes |
| Database | PostgreSQL | Transactional storage for cases, rules, and audit records |
| Data processing | pandas | Batch field normalization and case inspection |
| Monetary precision | Decimal (stdlib) | Exact arithmetic for legal financial values |
| AI rule authoring | OpenAI + Gemini | Multi-provider rule candidate generation |
| PDF parsing | PyMuPDF | Extract reference content for rule context when needed |
| Configuration | python-dotenv | Credential separation across environments |

---

## Architecture Decisions

**AI for rule generation, determinism for production** — this is the core architectural principle. AI accelerates the authoring of complex jurisdiction-specific rules but is never in the live calculation path.

**AST validation over sandboxed execution** — running untrusted code in a sandbox is complex to secure. Parsing the AST and validating the node tree is simpler, fully deterministic, and provides exact rejection reasons.

**Versioned rules over mutable functions** — rules are keyed by jurisdiction and effective period. A new rule version does not replace the old one; both coexist in the registry, enabling historical recalculation.

**Explicit status per case** — each calculated case receives a standardized status (e.g., `calculated`, `no_rule`, `normalization_failed`) that drives downstream operational workflows without ambiguity.

---

## Results

- **Zero AI-generated values in production** — all financial outputs come from deterministic, auditable rule executions
- **Versioned, reviewable rules** — every rule promoted to production has a clear audit trail from generation through validation to approval
- **Explainable results** — each calculation record includes the rule version, input fields used, and the status with observations, supporting legal review and audit
- **Safe evolution** — new jurisdiction rules can be added without touching the production calculator, with quality assurance enforced by the promotion gate

---

## What I'd Do Differently

1. **Formal rule specification language** — define rules in a DSL that compiles to Python, making authoring safer and removing the need for AST validation of arbitrary code
2. **Automated benchmark expansion** — currently benchmarks are manually maintained; a property-based testing approach would generate coverage automatically
3. **Web-based rule review UI** — the promotion workflow currently requires direct database access; a lightweight internal UI would allow non-engineers to review and approve rules
4. **Parallel case processing** — batch calculations are sequential; async execution would significantly reduce time for large backlogs
5. **Real-time rule drift detection** — alert when a new rule produces values that diverge significantly from historical averages for the same jurisdiction

---

## Running Locally

```bash
pip install -r requirements.txt
python src/pipeline.py
```

> Environment variables, database credentials, and integration details have been intentionally omitted for this public portfolio version.

---

## Author

**Marcelo Manara** — Software Engineer | AI Systems · Cloud · Python · AWS

[![LinkedIn](https://img.shields.io/badge/LinkedIn-marcelo--manara-0077B5?logo=linkedin&logoColor=white)](https://linkedin.com/in/marcelo-manara)
[![GitHub](https://img.shields.io/badge/GitHub-ManaraMarcelo-181717?logo=github&logoColor=white)](https://github.com/ManaraMarcelo)
[![Portfolio](https://img.shields.io/badge/Portfolio-portifolio--peach--beta.vercel.app-000000?logo=vercel&logoColor=white)](https://portifolio-peach-beta.vercel.app)
