# AI Workforce Orchestrator — System Design Document

**Version:** 2.0  
**Date:** April 16, 2026  
**Status:** Living Document

---

## 1. Executive Summary

AI Workforce Orchestrator is a **multi-tenant, AI-driven project delivery platform** that transforms unstructured business requests into governed execution plans. It combines a 7-agent orchestration pipeline, checkpoint-based progress tracking, role-based access control, and client-facing delivery reporting into a single platform.

### Core Value Proposition

| Capability | Description |
|---|---|
| **AI-Assisted Intake** | Natural language project descriptions → structured execution plans via LLM |
| **Automated Staffing** | Skill-aware, bias-detected, fairness-scored employee assignment |
| **Checkpoint Execution** | Granular progress tracking with XP, levels, and performance metrics |
| **Client Transparency** | Business-facing dashboards with plan briefs, USP summaries, and delivery status |
| **Multi-Tenant Isolation** | Complete data separation across organizations via tenant-aware middleware |
| **Responsible AI Governance** | Confidence scoring, human-in-the-loop escalation, audit logging |

---

## 2. High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        FRONTEND (React + Vite)                      │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌───────────┐ ┌─────────┐ │
│  │  Login   │ │Dashboard │ │ Projects │ │ Employee  │ │  Multi  │ │
│  │  Page    │ │  View    │ │  CRUD    │ │   View    │ │ Agent   │ │
│  │          │ │          │ │          │ │           │ │Workbench│ │
│  └──────────┘ └──────────┘ └──────────┘ └───────────┘ └─────────┘ │
│              ┌──────────┐ ┌──────────┐ ┌───────────┐               │
│              │  Navbar  │ │Decisions │ │   Task    │               │
│              │          │ │  Panel   │ │  Detail   │               │
│              └──────────┘ └──────────┘ └───────────┘               │
└──────────────────────────────┬──────────────────────────────────────┘
                               │  HTTP / REST (JSON)
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    BACKEND (FastAPI / Python)                        │
│                                                                     │
│  ┌─── Middleware Layer ───────────────────────────────────────────┐ │
│  │  CORS │ Rate Limiter │ Tenant Middleware │ Request Logger      │ │
│  └───────────────────────────────────────────────────────────────┘ │
│                                                                     │
│  ┌─── API Routes ────────────────────────────────────────────────┐ │
│  │  /auth  │ /projects │ /tasks │ /employees │ /invites │ /agents│ │
│  │  /decisions │ /blockers │ /meetings │ /autopm │ /multi-agent  │ │
│  │  /task-assignments │ /task-progress │ /system                 │ │
│  └───────────────────────────────────────────────────────────────┘ │
│                                                                     │
│  ┌─── Service Layer ─────────────────────────────────────────────┐ │
│  │  AuthService │ ProjectService │ LLMService │ InviteService    │ │
│  │  AssignmentEngine │ DecisionService │ EventService            │ │
│  │  MonitoringService │ AutoPMService │ TaskService              │ │
│  │  MultiAgentOrchestrator │ AgentService                        │ │
│  └───────────────────────────────────────────────────────────────┘ │
│                                                                     │
│  ┌─── Data Layer ────────────────────────────────────────────────┐ │
│  │  SQLAlchemy ORM │ SQLite (dev) / Cloud SQL (prod)             │ │
│  │  Runtime Schema Migration │ Session Management                │ │
│  └───────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│              EXTERNAL SERVICES                                      │
│  ┌──────────────────┐  ┌──────────────────┐                        │
│  │  Google Gemini   │  │  Google Vertex AI │                        │
│  │  (LLM Service)   │  │  (ADK Backend)   │                        │
│  └──────────────────┘  └──────────────────┘                        │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 3. Backend Architecture

### 3.1 Dual Backend Strategy

The project maintains **two parallel backend tracks** with identical product behavior:

| Component | Purpose | AI Integration |
|---|---|---|
| `backend/` | Main production backend | Google Gemini via `LLMService` |
| `backend_adk/` | Google ADK / Vertex AI variant | ADK-native agent orchestration |

### 3.2 Module Structure

```
backend/app/
├── main.py                          # FastAPI app, lifespan, middleware stack
├── api/routes/                      # 14 route modules
│   ├── _auth.py                     # Login, register, JWT token flow
│   ├── _project.py                  # Project CRUD + AI planning
│   ├── _task.py                     # Task management
│   ├── _task_assignment.py          # Assign tasks to employees
│   ├── _task_progress.py            # Checkpoint progress updates
│   ├── _employee.py                 # Employee profile + metrics
│   ├── _invite.py                   # Team invite lifecycle
│   ├── _decision.py                 # Decision log queries
│   ├── _blocker.py                  # Blocker creation + resolution
│   ├── _meeting.py                  # Meeting scheduling
│   ├── _agent.py                    # Agent status endpoints
│   ├── _autopm.py                   # Autonomous PM actions
│   ├── _multi_agent.py              # Multi-agent workflow triggers
│   └── _system.py                   # System health + diagnostics
│
├── core/                            # Cross-cutting infrastructure
│   ├── _config.py                   # Environment settings (Pydantic)
│   ├── _deps.py                     # Dependency injection (DB session, auth)
│   ├── _security.py                 # JWT token utilities
│   ├── _logging.py                  # Structured logging configuration
│   ├── _rate_limit.py               # Rate limiting middleware
│   ├── _tenant_context.py           # Per-request tenant context
│   └── _tenant_middleware.py        # Tenant extraction from JWT
│
├── models/                          # 25 SQLAlchemy ORM models
│   ├── _user.py                     # User accounts
│   ├── _tenant.py                   # Tenant / organization
│   ├── _project.py                  # Project entity
│   ├── _task.py                     # Tasks + subtasks
│   ├── _task_dependency.py          # Task dependency graph edges
│   ├── _task_assignment.py          # Employee ↔ Task mapping
│   ├── _task_progress.py            # Checkpoint-level progress
│   ├── _checkpoint.py               # Checkpoint definitions
│   ├── _employee_profile.py         # Skills, duty hours, leave
│   ├── _employee_metrics.py         # XP, level, performance stats
│   ├── _performance_point.py        # Individual XP events
│   ├── _client_profile.py           # Client company + contact info
│   ├── _team.py                     # Project team membership
│   ├── _team_invite.py              # Email-based invite records
│   ├── _blocker.py                  # Blockers + resolution state
│   ├── _meeting.py                  # Meeting records
│   ├── _availability.py             # Employee availability windows
│   ├── _agent.py                    # Agent registry
│   ├── _agent_run.py                # Per-agent execution log
│   ├── _workflow_run.py             # Workflow execution envelope
│   ├── _decision_log.py             # Agent decision records
│   ├── _communication.py            # Generated communications
│   ├── _event_queue.py              # Async event processing
│   └── _audit_log.py                # Security audit trail
│
├── schemas/                         # Pydantic request/response schemas
├── services/                        # Business logic layer
│   ├── _auth_service.py             # Auth + tenant bootstrap
│   ├── _project_service.py          # Project lifecycle (119KB — largest)
│   ├── _llm_service.py              # LLM integration (56KB)
│   ├── _multi_agent_orchestrator.py # 7-agent pipeline (28KB)
│   ├── _autopm_service.py           # Autonomous PM logic
│   ├── _assignment_engine.py        # Skill-based task assignment
│   ├── _event_service.py            # Event queue processing
│   ├── _decision_service.py         # Decision log management
│   ├── _invite_service.py           # Invite creation + acceptance
│   ├── _monitoring_service.py       # Project health monitoring
│   ├── _task_service.py             # Task CRUD operations
│   ├── _agent_service.py            # Agent registry
│   └── _orchestrator.py             # Workflow dispatch
│
├── db/                              # Database configuration
│   ├── _database.py                 # Engine, session factory
│   └── _schema.py                   # Runtime schema migrations
│
└── utils/                           # Shared utilities
```

### 3.3 Middleware Stack (execution order)

```
Request → CORS → Rate Limiter → Tenant Middleware → Request Logger → Route Handler
```

1. **CORS** — Allows all origins (development); restrict in production.
2. **Rate Limiter** — Token-bucket per IP with configurable window.
3. **Tenant Middleware** — Extracts `tenant_id` from JWT; populates request context.
4. **Request Logger** — Logs method, path, status, and duration for every request.

---

## 4. Data Model

### 4.1 Entity-Relationship Diagram

```mermaid
erDiagram
    TENANT ||--o{ USER : "owns"
    TENANT ||--o{ PROJECT : "owns"
    USER ||--o{ EMPLOYEE_PROFILE : "has"
    USER ||--o{ CLIENT_PROFILE : "has"
    USER ||--o{ EMPLOYEE_METRICS : "has"

    PROJECT ||--o{ TASK : "contains"
    PROJECT ||--o{ TEAM : "has"
    PROJECT ||--o{ BLOCKER : "has"
    PROJECT ||--o{ MEETING : "has"
    PROJECT ||--o{ WORKFLOW_RUN : "triggers"

    TASK ||--o{ TASK_DEPENDENCY : "depends_on"
    TASK ||--o{ TASK_ASSIGNMENT : "assigned_via"
    TASK ||--o{ TASK_PROGRESS : "tracked_by"
    TASK ||--o{ CHECKPOINT : "contains"

    TEAM ||--o{ TEAM_INVITE : "sends"

    WORKFLOW_RUN ||--o{ AGENT_RUN : "executes"
    AGENT_RUN ||--o{ DECISION_LOG : "produces"
    AGENT_RUN ||--o{ COMMUNICATION : "generates"

    EMPLOYEE_PROFILE ||--o{ AVAILABILITY : "has"
    EMPLOYEE_PROFILE ||--o{ PERFORMANCE_POINT : "earns"

    AUDIT_LOG }o--|| USER : "recorded_for"
    EVENT_QUEUE }o--|| PROJECT : "references"
```

### 4.2 Core Tables

| Table | Purpose | Key Fields |
|---|---|---|
| `users` | Account credentials + role | `id`, `email`, `role` (admin/employee/client), `tenant_id` |
| `tenants` | Organization isolation | `id`, `name`, `created_at` |
| `projects` | Project lifecycle | `id`, `title`, `status`, `budget`, `priority`, `deadline`, `tenant_id` |
| `tasks` | Deliverable units | `id`, `project_id`, `title`, `status`, `estimated_hours`, `skills` |
| `task_assignments` | Employee ↔ Task link | `employee_id`, `task_id`, `status`, `assigned_at` |
| `task_progress` | Checkpoint completion | `task_id`, `checkpoint_id`, `completed`, `completed_at` |
| `checkpoints` | Granular milestones | `id`, `task_id`, `title`, `order`, `is_completed` |
| `employee_profiles` | Skills + capacity | `user_id`, `skills`, `duty_hours`, `on_leave`, `current_load` |
| `employee_metrics` | Performance tracking | `user_id`, `xp`, `level`, `efficiency`, `reliability` |
| `team_invites` | Invite lifecycle | `project_id`, `email`, `status` (pending/accepted/declined) |
| `workflow_runs` | Orchestrator execution | `id`, `project_id`, `workflow_type`, `status`, `started_at` |
| `agent_runs` | Per-agent execution | `workflow_run_id`, `agent_name`, `input`, `output`, `confidence` |
| `decision_logs` | Agent decision audit | `agent_run_id`, `decision_type`, `reasoning`, `confidence` |
| `audit_logs` | Security & action trail | `user_id`, `action`, `resource`, `timestamp` |

---

## 5. Multi-Agent Orchestration System

### 5.1 Intake Workflow (New Project)

Seven agents execute **sequentially**, each consuming the output of the previous agent:

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   1. INTAKE  │────▶│ 2. PLANNING  │────▶│ 3. STAFFING  │
│   Agent      │     │   Agent      │     │   Agent      │
│              │     │              │     │              │
│ • Parse NL   │     │ • Break into │     │ • Skill match│
│ • Classify   │     │   tasks      │     │ • Bias detect│
│   data       │     │ • Ethics     │     │ • Fairness   │
│ • Confidence │     │   checks     │     │   scoring    │
└──────────────┘     └──────────────┘     └──────┬───────┘
                                                  │
                                                  ▼
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ 7.ESCALATION │◀────│6.COMMUNICATE │◀────│ 5. EXECUTION │
│   Agent      │     │   Agent      │     │ COORDINATOR  │
│              │     │              │     │              │
│ • Aggregate  │     │ • Privacy    │     │ • Autonomy   │
│ • Human-in-  │     │   filtering  │     │   levels     │
│   the-loop   │     │ • Role-aware │     │ • Guardrails │
│ • Final call │     │   messaging  │     │ • Monitoring │
└──────────────┘     └──────────────┘     └──────┬───────┘
                                                  │
                                          ┌───────┴───────┐
                                          │  4. RISK      │
                                          │   Agent       │
                                          │               │
                                          │ • Security    │
                                          │ • Quantum     │
                                          │ • Compliance  │
                                          │ • Carbon      │
                                          └───────────────┘
```

### 5.2 Live Monitoring Loop (Active Projects)

Runs periodically against live project state:

```
┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│  1. PROJECT      │────▶│  2. DELIVERY     │────▶│  3. REBALANCE    │
│  OBSERVER        │     │  REVIEW          │     │  AGENT           │
│                  │     │                  │     │                  │
│ • Read DB state  │     │ • Assess delays  │     │ • Reassignment   │
│ • Detect delays  │     │ • Blocker check  │     │ • Load leveling  │
│ • Check blockers │     │ • Health scoring │     │ • Staffing fixes  │
└──────────────────┘     └──────────────────┘     └────────┬─────────┘
                                                           │
                   ┌──────────────────┐     ┌──────────────┴─────────┐
                   │  5. LOOP         │◀────│  4. LOOP               │
                   │  ESCALATION      │     │  COMMUNICATION         │
                   │                  │     │                        │
                   │ • Continue vs    │     │ • Follow-up updates    │
                   │   stop decision  │     │ • Status notifications │
                   └──────────────────┘     └────────────────────────┘
```

### 5.3 Persisted Artifacts

Every workflow execution writes:

- **`workflow_runs`** — Envelope record with status, timestamps, and project reference
- **`agent_runs`** — Per-agent input/output snapshots with confidence scores
- **`decision_logs`** — Explainable reasoning for each key decision
- **`communications`** — Generated messages for admin, employee, and client roles
- **`audit_logs`** — Immutable trail of all actions taken

### 5.4 Agent Confidence & Autonomy Matrix

```
┌─────────────────────────────────────────────────────┐
│           AUTONOMY DECISION MATRIX                  │
├──────────────────┬──────────────────────────────────┤
│  Condition       │  Decision                        │
├──────────────────┼──────────────────────────────────┤
│  Confidence ≥0.9 │  AUTONOMOUS                      │
│  + Low Risk      │  (AI assigns automatically)      │
├──────────────────┼──────────────────────────────────┤
│  Confidence 0.7– │  HUMAN_REVIEW                    │
│  0.9 + Med Risk  │  (AI suggests, human approves)   │
├──────────────────┼──────────────────────────────────┤
│  Confidence <0.7 │  ESCALATE                        │
│  OR High Risk    │  (Human decides with AI options)  │
├──────────────────┼──────────────────────────────────┤
│  Confidential    │  ALWAYS HUMAN_REVIEW             │
│  OR Quantum-Vuln │  (Safety override)               │
└──────────────────┴──────────────────────────────────┘
```

---

## 6. Frontend Architecture

### 6.1 Technology Stack

| Layer | Technology |
|---|---|
| Framework | React 18 |
| Build Tool | Vite |
| Styling | Vanilla CSS with CSS custom properties |
| Theming | Light/Dark mode via `.theme-light` / `.theme-dark` classes |
| Deployment | Nginx (Docker container for Cloud Run) |

### 6.2 Component Hierarchy

```
App.jsx
├── LoginPage (unauthenticated)
│   └── PasswordField
│
├── Navbar
│   ├── Navigation links (role-aware)
│   ├── Theme toggle (Light/Dark)
│   └── Logout button
│
├── Dashboard.jsx            # Role-based KPI overview
├── Projects.jsx             # Project CRUD + AI planning trigger
├── EmployeeView.jsx         # Employee profile, tasks, invites, metrics
├── TaskDetail.jsx           # Single task deep-dive
├── Decisions.jsx            # Decision log viewer
└── MultiAgentWorkbench.jsx  # Admin-only agent workflow console
```

### 6.3 Role-Based View Matrix

| View | Admin | Employee | Client |
|---|:---:|:---:|:---:|
| Dashboard | ✅ Full KPIs | ✅ Personal KPIs | ✅ Delivery status |
| Projects | ✅ CRUD + Plan | ❌ | ✅ Read-only |
| Employee View | ✅ Roster | ✅ Self-service | ❌ |
| Task Detail | ✅ All tasks | ✅ Assigned only | ❌ |
| Decisions | ✅ | ❌ | ❌ |
| Multi-Agent Workbench | ✅ | ❌ | ❌ |

### 6.4 State Management

- **Authentication**: `localStorage` for JWT token and user object
- **Theme**: `localStorage` for light/dark preference
- **Navigation**: In-memory state via `useState` (SPA routing)
- **API Communication**: `fetch()` with Bearer token from `localStorage`

---

## 7. API Design

### 7.1 Route Groups

| Prefix | Module | Description |
|---|---|---|
| `/auth` | `_auth.py` | Login, register, JWT issuance |
| `/projects` | `_project.py` | Project CRUD, AI plan generation |
| `/tasks` | `_task.py` | Task queries and updates |
| `/task-assignments` | `_task_assignment.py` | Assign employees to tasks |
| `/task-progress` | `_task_progress.py` | Checkpoint completion, XP updates |
| `/employees` | `_employee.py` | Profile, metrics, skills management |
| `/invites` | `_invite.py` | Team invite create/accept/decline |
| `/decisions` | `_decision.py` | Decision log queries |
| `/blockers` | `_blocker.py` | Blocker lifecycle |
| `/meetings` | `_meeting.py` | Meeting scheduling |
| `/agents` | `_agent.py` | Agent registry |
| `/autopm` | `_autopm.py` | Autonomous PM operations |
| `/multi-agent` | `_multi_agent.py` | Orchestrator workflow triggers |
| `/system` | `_system.py` | Health, diagnostics, tenant info |

### 7.2 Authentication Flow

```
┌────────┐      POST /auth/register       ┌──────────┐
│ Client │ ──────────────────────────────▶ │  Backend │
│        │      { email, password,         │          │
│        │        full_name, role }        │          │
│        │                                 │          │
│        │      POST /auth/login           │          │
│        │ ──────────────────────────────▶ │          │
│        │      { email, password }        │          │
│        │                                 │          │
│        │ ◀────────────────────────────── │          │
│        │      { access_token,            │          │
│        │        user: { id, role, ... }} │          │
│        │                                 │          │
│        │      GET /projects              │          │
│        │      Authorization: Bearer <t>  │          │
│        │ ──────────────────────────────▶ │          │
│        │                                 │ Extract  │
│        │                                 │ tenant_id│
│        │                                 │ from JWT │
└────────┘                                 └──────────┘
```

---

## 8. Security Architecture

### 8.1 Authentication & Authorization

| Layer | Mechanism |
|---|---|
| **Identity** | JWT with expiry + signature validation |
| **Multi-Tenancy** | `tenant_id` extracted from JWT; enforced on every query |
| **RBAC** | Backend-enforced role checks: `admin`, `employee`, `client` |
| **Input Validation** | Pydantic schemas for all request payloads |

### 8.2 Data Protection

| Protection | Implementation |
|---|---|
| **Tenant Isolation** | All queries filtered by `tenant_id` from request context |
| **Duplicate Prevention** | Active project name uniqueness per tenant |
| **Email Normalization** | Case-insensitive email handling for invites |
| **Rate Limiting** | Token-bucket middleware (configurable requests/window) |
| **Transaction Safety** | DB transactions for invite acceptance, project deletion |
| **Audit Trail** | Immutable `audit_logs` table for sensitive operations |

### 8.3 Responsible AI Guardrails

| Guardrail | Description |
|---|---|
| **Data Classification** | Automatic sensitivity tier: Public → Internal → Confidential → Secret |
| **Zero-Knowledge Processing** | AI sees metadata only for confidential data |
| **Bias Detection** | Demographic parity checks during staffing (threshold: 0.80) |
| **Fairness Scoring** | Overall team composition fairness metric |
| **Confidence Reporting** | Every agent outputs a 0.0–1.0 confidence score |
| **Human-in-the-Loop** | Escalation agent forces human review for high-risk decisions |
| **Explainable Reasoning** | Decision logs capture why each choice was made |

---

## 9. Key Service Flows

### 9.1 Project Creation Flow

```
Admin submits project
        │
        ▼
  Validate payload (Pydantic)
        │
        ▼
  Check tenant ownership + duplicates
        │
        ▼
  Resolve or create client profile
        │
        ▼
  LLMService.parse_intake()
  ┌─────────────────────────────┐
  │ • Extract features          │
  │ • Generate role clusters    │
  │ • Build recommended team    │
  │ • Create tasks + subtasks   │
  │ • Produce execution guidance│
  └─────────────────────────────┘
        │
        ▼
  Persist project, tasks, metadata
        │
        ▼
  Return plan brief + USP summary
```

### 9.2 Invite → Team Formation Flow

```
Admin invites employee@email.com
        │
        ├── User exists? ──▶ Invite appears in their dashboard
        │
        └── User doesn't exist? ──▶ Invite stored as pending
                                          │
                                    User registers with
                                    employee@email.com
                                          │
                                          ▼
                                    Pending invites auto-linked
                                          │
                                    Employee accepts invite
                                          │
                                          ▼
                                    Added to team + assigned
                                    role-aligned tasks
```

### 9.3 Checkpoint Completion Flow

```
Employee completes checkpoint
        │
        ▼
  Update task_progress record
        │
        ▼
  Recalculate task completion %
        │
        ▼
  Recalculate project completion %
        │
        ▼
  Award XP + update employee metrics
        │
        ▼
  Generate notifications
        │
        ├── Task 100%? ──▶ Mark task complete, free assignment slot
        │
        └── Project 100%? ──▶ Archive project
                                ├── Release employee capacity
                                ├── Generate final report
                                └── Move to history
```

---

## 10. Sustainability Features

### 10.1 Carbon-Aware Computing

| Feature | Impact |
|---|---|
| **Carbon-Aware Scheduling** | Delays AI processing to low-carbon energy windows (~40% reduction) |
| **Efficient Model Selection** | Uses smaller LLMs when task complexity is low |
| **Batch Processing** | Groups similar requests to reduce compute overhead |
| **Carbon Footprint Tracking** | Per-task and per-project CO₂ estimates |

### 10.2 Team Sustainability

| Feature | Impact |
|---|---|
| **Workload Balancing** | Prevents employee burnout via capacity monitoring |
| **Burnout Risk Detection** | Monitoring loop flags overloaded employees |
| **Rebalancing Agent** | Suggests task redistribution when load is uneven |

---

## 11. Deployment Architecture

### 11.1 Production Topology

```
┌───────────────────────────────────────────────────┐
│                  Google Cloud Run                  │
│                                                    │
│  ┌────────────────┐    ┌────────────────────────┐ │
│  │   Frontend      │    │   Backend (FastAPI)     │ │
│  │   (Nginx +      │    │   + Uvicorn             │ │
│  │    React build)  │───▶│                        │ │
│  │                  │    │                        │ │
│  └────────────────┘    └────────────┬───────────┘ │
│                                      │             │
│  ┌────────────────────────────────┐  │             │
│  │   Backend ADK                  │  │             │
│  │   (Vertex AI variant)          │  │             │
│  └────────────────────────────────┘  │             │
└──────────────────────────────────────┼─────────────┘
                                       │
                              ┌────────┴────────┐
                              │  Cloud SQL       │
                              │  (PostgreSQL)    │
                              └─────────────────┘
```

### 11.2 Containerization

| Component | Dockerfile | Base Image |
|---|---|---|
| Frontend | `frontend/Dockerfile` | Node (build) → Nginx (serve) |
| Backend | `backend_adk/Dockerfile` | Python 3.11+ |

### 11.3 Configuration

- Environment variables managed via `.env` files (see `.env.example`)
- Cloud Run env configured via `cloud_run_env.yaml`
- Deployment scripts: `deploy_cloud_run.sh`, `deploy_cloud_run_frontend.sh`

---

## 12. Development Setup

### 12.1 Prerequisites

| Dependency | Version |
|---|---|
| Python | 3.11+ |
| Node.js | 18+ |
| npm | 9+ |

### 12.2 Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate        # or venv\Scripts\activate on Windows
pip install -r requirements.txt
bash run.sh                     # Starts Uvicorn on port 8000
```

### 12.3 Frontend

```bash
cd frontend
npm install
npm run dev                     # Starts Vite dev server on port 5173
```

### 12.4 Seed Data

```bash
cd backend
python seed_test_data.py        # Populates SQLite with test tenants, users, projects
```

---

## 13. Design Decisions & Trade-offs

### 13.1 Key Decisions

| Decision | Rationale |
|---|---|
| **SQLite for development** | Zero-config local setup; Cloud SQL for production |
| **Dual backends** | Maintain ADK compatibility without disrupting main backend |
| **Sequential agent pipeline** | Simpler reasoning; each agent builds on prior output |
| **localStorage for auth** | Simple SPA pattern; acceptable for current auth model |
| **Vanilla CSS over Tailwind** | Full control over design tokens; no framework lock-in |
| **Runtime schema migration** | Additive column support without Alembic for rapid iteration |
| **Single-file components** | Dashboard.jsx (43KB) houses significant logic; trade-off for cohesion |

### 13.2 Known Trade-offs

| Area | Current State | Future Consideration |
|---|---|---|
| **State Management** | `useState` only | Consider Zustand/Redux for complex state |
| **Routing** | Manual page switching | React Router for URL-based navigation |
| **Testing** | Seed data scripts | Unit tests, integration tests, E2E |
| **Migrations** | Runtime additive | Alembic for production schema management |
| **Auth Storage** | localStorage | HttpOnly cookies for XSS protection |
| **CORS** | Allow all origins | Restrict to known domains in production |

---

## 14. Monitoring & Observability

### 14.1 Logging Surfaces

| Surface | What It Covers |
|---|---|
| HTTP middleware | Request method, path, status code, duration |
| Project lifecycle | Creation, planning, completion, archival |
| Invite lifecycle | Creation, acceptance, rejection, auto-linking |
| Workflow execution | Agent start/stop, confidence, decisions |
| Security events | Auth failures, tenant mismatches, rate limits |

### 14.2 Debugging Tools

| Tool | Access |
|---|---|
| OpenAPI/Swagger | `https://<backend-host>/docs` |
| Workflow records | `workflow_runs` + `agent_runs` tables |
| Decision audit | `decision_logs` table |
| Project status panels | Frontend Dashboard component |
| Event queue | `event_queue` table for async processing |

---

## 15. Glossary

| Term | Definition |
|---|---|
| **Tenant** | An organization; all data is scoped to a tenant |
| **Checkpoint** | A granular milestone within a task |
| **XP** | Experience points earned by employees for checkpoint completion |
| **Role Cluster** | A group of skills needed for a portion of the project |
| **Intake** | The process of converting a business request into a structured plan |
| **Guardrail** | An automated constraint that limits agent autonomy |
| **Escalation** | The decision to pause autonomous execution and require human review |
| **Zero-Knowledge** | AI processing pattern where the model only sees metadata, not raw data |
| **ADK** | Google Agent Development Kit — an alternative backend orchestration path |

---

*This document is auto-generated from the codebase and should be updated as the architecture evolves.*
