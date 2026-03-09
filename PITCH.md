# Job ↔ Candidate Matching Algorithm
### Technical Pitch

---

## 1. The Problem

> **Recruiters waste 70% of screening time on irrelevant candidates.**
> **Candidates apply to jobs they are not qualified for.**

Standard platforms rely on keyword search alone — they miss meaning, context, and real fit.
And the data collection problem is just as bad: candidates fill out forms, recruiters copy-paste descriptions, and critical information gets lost.

---

## 2. The Two AI Agents

Two conversational agents power the **data collection layer** — replacing manual forms and CSV uploads entirely.

```
┌──────────────────────────────┐     ┌──────────────────────────────┐
│         MAX AI               │     │          MAY AI              │
│    Candidate Onboarding      │     │    Recruiter Job Posting      │
├──────────────────────────────┤     ├──────────────────────────────┤
│                              │     │                              │
│  "Hi! I'm Max. Let's build   │     │  "Hi! I'm May. Tell me about │
│   your profile together."    │     │   the role you're hiring for"│
│                              │     │                              │
│  Collects via conversation:  │     │  Collects via conversation:  │
│  · Skills & tech stack       │     │  · Job title & description   │
│  · Years of experience       │     │  · Required skills           │
│  · Current role & company    │     │  · Seniority & YoE needed    │
│  · Location & remote prefs   │     │  · Salary range              │
│  · Job seeking status        │     │  · Location / remote policy  │
│  · Salary expectations       │     │  · Employment type           │
│  · Open to relocation?       │     │                              │
│                              │     │  Publishes job → DB          │
│  Saves structured candidate  │     │  Triggers matching engine    │
│  profile → DB                │     │  Shows recruiter dashboard   │
└──────────────────────────────┘     └──────────────────────────────┘
         │                                       │
         ▼                                       ▼
   Candidate Store                          Job Store
         │                                       │
         └──────────────┬────────────────────────┘
                        │
               [ Matching Engine ]
                        │
              Ranked Scores 0.0 → 1.0
```

---

## 3. The Solution — Hybrid Matching

The engine combines **three intelligence layers** into one score:

```
┌──────────────────────────────────────────────────────────┐
│                                                          │
│  May AI → Job Profile  ──►  Matching Engine  ◄──  Max AI → Candidate  │
│                                                          │
│   [ Keyword Layer ]   Skills overlap (50+ tech terms)   │
│   [ Semantic Layer ]  Meaning & context via embeddings   │
│   [ Signals Layer ]   Location · Seniority · YoE        │
│                                                          │
│                    ▼                                     │
│             Ranked Match Score  0.0 → 1.0                │
│             + Explanation  (why this match)              │
└──────────────────────────────────────────────────────────┘
```

---

## 4. The 4 Scoring Factors

| # | Factor | Weight | What it measures |
|---|--------|--------|-----------------|
| 1 | **Semantic Similarity** | 40% | Deep meaning match between job description and candidate profile using AI embeddings |
| 2 | **Skill Overlap** | 35% | % of required job skills the candidate has (50+ technologies tracked with aliases) |
| 3 | **Location Fit** | 15% | Remote-first, then city → state → country proximity |
| 4 | **Seniority Match** | 10% | How close candidate level is to what the job requires |

### Score Formula

```
final_score = (0.40 × semantic)
            + (0.35 × keyword)
            + (0.15 × location)
            + (0.10 × seniority)
```

> Weights are **tunable** — adjustable per client or role type.

---

## 4. How Each Score Works

### 4.1 Semantic Score (AI Embeddings)

```
Job Description Text  ──► [ Embedding Model ] ──► Vector A (384 dims)
Candidate Profile     ──► [ Embedding Model ] ──► Vector B (384 dims)

                Semantic Score = cosine_similarity(A, B)
```

- Model: `all-MiniLM-L6-v2` — runs **fully local**, no API needed
- Captures: synonyms, context, domain knowledge
- Example: "distributed systems" matches "Apache Kafka, microservices"

---

### 4.2 Skill Score (Keyword Matching)

```
Job Required Skills:   [ python, react, postgresql, docker ]
Candidate Skills:      [ python, react, aws, docker, typescript ]

Matched  = { python, react, docker }       → 3
Missing  = { postgresql }                  → 1

Keyword Score = matched / total_required = 3/4 = 0.75
```

- 50+ tech skills tracked with **alias normalisation**
  - `k8s` = `kubernetes`, `JS` = `JavaScript`, `Postgres` = `PostgreSQL`
- Extracts skills from raw free text automatically

---

### 4.3 Location Score

```
Job is Remote?           ──► 1.0  (perfect)
Candidate open to relocate? ──► 0.8
Same City?               ──► 1.0
Same State/Region?       ──► 0.7
Same Country?            ──► 0.5
Different Country?       ──► 0.3
```

---

### 4.4 Seniority Score

```
Seniority Ladder:  intern → junior → mid → senior → staff → lead → principal

Job requires:  senior  (index 3)
Candidate is:  senior  (index 3)  →  diff = 0  →  1.0
Candidate is:  mid     (index 2)  →  diff = 1  →  0.7
Candidate is:  junior  (index 1)  →  diff = 2  →  0.4
```

---

## 5. Database Schema

```mermaid
erDiagram
    RECRUITER {
        string  recruiter_id   PK
        string  name
        string  company
        string  email
        timestamp created_at
    }

    JOB {
        string  job_id          PK
        string  recruiter_id    FK
        string  title
        string  organization
        string  description_text
        boolean is_remote
        string  city
        string  region
        string  country
        string  employment_type
        float   salary_min
        float   salary_max
        string  seniority
        int     yoe_min
        json    required_skills
        string  source          "may_ai or manual"
        vector  embedding       "384-dim float vector"
        timestamp posted_at
    }

    CANDIDATE {
        string  candidate_id    PK
        string  name
        string  headline
        string  location
        float   total_yoe
        string  seniority
        float   salary_expectation_min
        float   salary_expectation_max
        boolean is_actively_looking
        boolean is_remote_ready
        boolean open_to_relocation
        json    skills
        string  source          "max_ai or linkedin"
        vector  embedding       "384-dim float vector"
        timestamp onboarded_at
    }

    MATCH {
        string  match_id        PK
        string  job_id          FK
        string  candidate_id    FK
        float   final_score
        float   semantic_score
        float   keyword_score
        float   location_score
        float   seniority_score
        json    matched_skills
        json    missing_skills
        string  explanation
        timestamp created_at
    }

    RECRUITER ||--o{ JOB       : "posts"
    JOB       ||--o{ MATCH     : "ranked in"
    CANDIDATE ||--o{ MATCH     : "appears in"
```

> **Vector column** via `pgvector` — fast ANN queries at scale.  
> `source` field tracks whether data came from **Max AI**, **May AI**, or manual import.

---

## 6. Backend Architecture

```mermaid
flowchart TD
    subgraph CANDIDATE_SIDE[" Candidate Side "]
        A1([Candidate]) -->|chat| MAX[🤖 Max AI\nOnboarding Agent]
        MAX -->|structured profile| CP[Candidate Parser\n+ Feature Extractor]
    end

    subgraph RECRUITER_SIDE[" Recruiter Side "]
        B1([Recruiter]) -->|chat| MAY[🤖 May AI\nJob Posting Agent]
        MAY -->|structured job| JP[Job Parser\n+ Feature Extractor]
    end

    CP --> EMB[Embedding Service\nall-MiniLM-L6-v2]
    JP --> EMB

    EMB --> DB[(PostgreSQL\n+ pgvector)]

    DB --> ENGINE[Matching Engine\nKeyword + Semantic + Signals]

    ENGINE --> API[FastAPI]

    API --> R1[Recruiter Dashboard\nTop candidates per job]
    API --> R2[Candidate Feed\nTop jobs matched to me]
    API --> R3[Score + Explain\nAny pair]
```

---

## 7. API Design

### Agent Endpoints
| Endpoint | Agent | Purpose |
|---|---|---|
| `POST /agent/max/chat` | Max AI | Conversational candidate onboarding turn |
| `POST /agent/max/submit` | Max AI | Finalise & save candidate profile |
| `POST /agent/may/chat` | May AI | Conversational job posting turn |
| `POST /agent/may/submit` | May AI | Publish job & trigger matching |

### Matching Endpoints
| Endpoint | Who uses it | Returns |
|---|---|---|
| `GET /dashboard/recruiter/{recruiter_id}` | **May AI / Recruiter** | All posted jobs + top-5 candidates each |
| `GET /match/job/{job_id}?top=10` | Recruiter | Ranked candidates for one job |
| `GET /match/candidate/{id}?top=10` | Candidate | Ranked jobs for one candidate |
| `POST /score` | Internal | Score any job ↔ candidate pair |
| `GET /explain/{job_id}/{cand_id}` | Debug | Human-readable explanation |

### Recruiter Dashboard Response

```json
{
  "recruiter_id": "rec_001",
  "jobs": [
    {
      "job_id": "2042126856",
      "title": "Senior Software Engineer",
      "posted_at": "2026-03-04",
      "total_applicants": 0,
      "top_candidates": [
        {
          "name": "Shreyas Chaudhary",
          "final_score": 0.729,
          "matched_skills": ["python", "react", "typescript"],
          "missing_skills": [],
          "is_actively_looking": true,
          "explanation": "All required skills matched. Open to relocation."
        }
      ]
    }
  ]
}
```

---

## 8. Tech Stack

```
┌─────────────────────────────────────────────────────────────┐
│  Layer             Tool                    Why               │
├─────────────────────────────────────────────────────────────┤
│  AI Agents         LLM (GPT-4o / local)    Conversational    │
│  Agent Framework   LangChain / LlamaIndex  Tool use + memory │
│  Embeddings        sentence-transformers   Local, no API fee  │
│  Vector Store      PostgreSQL + pgvector   One DB for all     │
│  Keyword Match     Custom regex + sklearn  Lightweight        │
│  API               FastAPI                 Async, typed       │
│  Agent Memory      Redis                   Session context    │
│  Cache             Redis                   Top-N match cache  │
└─────────────────────────────────────────────────────────────┘
```

---

## 9. What Makes This Different

| Standard Search | Our Matching |
|---|---|
| Keyword-only | Keyword **+** Semantic |
| Boolean match | Graded score 0–1 |
| No explanation | Shows matched/missing skills |
| Single direction | Job→Candidates **and** Candidate→Jobs |
| Hard filters only | Soft scoring + hard filters |
| No learning | Weights tunable per client |

---

## 10. User Journeys

### Max AI — Candidate
```
Candidate opens app
  └─► Max AI says "Hi! I'm Max. Let's build your profile."
        └─► Asks: skills, experience, location, salary expectations
              └─► Saves structured profile → DB
                    └─► Matching engine runs automatically
                          └─► Candidate sees "Your top job matches"
```

### May AI — Recruiter
```
Recruiter opens app
  └─► May AI says "Hi! I'm May. What role are you hiring for?"
        └─► Asks: title, requirements, skills, salary, location
              └─► Publishes job → DB
                    └─► Matching engine runs on all candidates
                          └─► Recruiter Dashboard shows top matches
                                └─► Recruiter reviews, shortlists, contacts
```

---

## 11. Roadmap

```
Phase 1 — Matching Core (Done ✓)
  ✓ Skill extraction from free text (50+ tech aliases)
  ✓ Local embeddings  (sentence-transformers)
  ✓ Hybrid score fusion (keyword + semantic + location + seniority)
  ✓ Bi-directional matching (job→candidates, candidate→jobs)
  ✓ Score explanation (matched / missing skills)

Phase 2 — Agent Layer (Next)
  ○ Max AI — candidate onboarding chat agent
  ○ May AI — recruiter job posting chat agent
  ○ FastAPI REST layer + recruiter dashboard endpoint
  ○ pgvector integration for vector search at scale
  ○ Salary expectation matching

Phase 3 — Intelligence (Future)
  ○ Work authorisation / visa flag detection
  ○ Human-labelled matches → learned scoring weights
  ○ Fine-tuned domain embedding model
  ○ Explainability UI for recruiters
  ○ Real-time re-ranking when new candidates onboard
```

---

*Matching core built on 100 real jobs × 100 real LinkedIn profiles · Fully local · No external APIs required*
