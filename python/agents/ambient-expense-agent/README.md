# Ambient Expense Agent

An **ambient agent** that processes expense reports via Pub/Sub and
routes them through an **ADK 2.0 graph-based workflow** with
**human-in-the-loop (HITL) approval**:

- **Under $100** — auto-approved immediately (function node).
- **$100 or more** — sent to an LLM review agent that analyzes risk
  factors and emits a structured alert, then **paused for manager
  approval** via ADK 2.0's `RequestInput`.

A separate **approval UI** (frontend service) lets managers approve or
reject flagged expenses. The workflow resumes automatically after the
decision.

This sample demonstrates ADK 2.0's [graph-based workflows](https://adk.dev/workflows/)
with conditional routing, function nodes, mixed agent/function graphs,
and human-in-the-loop approval via `RequestInput`, deployed as two
Cloud Run services: a backend (ADK agent + Pub/Sub triggers) and a
frontend (approval UI, IAP-protected).

## Architecture

```
Browser (IAP)              Pub/Sub (OIDC)
    │                           │
    ▼                           ▼
┌──────────────────┐   ┌──────────────────────┐
│ Frontend (CR)    │   │ Backend (CR)          │
│ expense-approval │   │ ambient-expense-agent │
│ IAP-protected    │──►│ No IAP                │
│ Serves HTML      │   │ ADK agent + triggers  │
│ Queries ADK      │   │ /apps/.../sessions    │
│ session APIs     │   │ /run (resume HITL)    │
└──────────────────┘   └──────────┬────────────┘
                                  │
                  ┌───────────────┴───────────────┐
                  │     parse_expense_email       │
                  └───────────────┬───────────────┘
                                  │
                  ┌───────────────┴───────────────┐
                  │       route_by_amount         │
                  └──────┬───────────────┬────────┘
                         │               │
                < $100   │               │  >= $100
                         ▼               ▼
                ┌──────────────┐ ┌──────────────┐
                │ auto_approve  │ │ review_agent │
                │ (log + done)  │ │ (LLM + alert)│
                └──────────────┘ └──────┬───────┘
                                        │
                               ┌────────┴─────────┐
                               │ request_approval  │
                               │ (HITL — pauses    │
                               │  for manager)     │
                               └────────┬──────────┘
                                        │
                          ┌─────────────┴─────────────┐
                          │  Approval UI / POST /run  │
                          └─────────────┬─────────────┘
                                        │
                               ┌────────┴─────────┐
                               │ process_decision  │
                               │ (log outcome)     │
                               └───────────────────┘
```

## Getting Started

**Prerequisites:** **[Python 3.11+](https://www.python.org/downloads/)**, **[uv](https://github.com/astral-sh/uv)**

> **Note:** This sample uses ADK 2.0 (alpha). Install with
> `pip install google-adk --pre` or let `uv sync` handle it.

You have two options to get started. Choose the one that best fits your setup:

*   A. **[Google AI Studio (Recommended)](#a-google-ai-studio-recommended)**: The quickest way to get started using a **Google AI Studio API key**. This method involves cloning the sample repository.
*   B. **[Google Cloud Vertex AI](#b-google-cloud-vertex-ai)**: Choose this path if you want to use an existing **Google Cloud project** for authentication and deployment.

---

### A. Google AI Studio (Recommended)

You'll need a **[Google AI Studio API Key](https://aistudio.google.com/app/apikey)**.

#### Step 1: Clone Repository

Clone the repository and `cd` into the project directory.

```bash
git clone https://github.com/google/adk-samples.git
cd adk-samples/python/agents/ambient-expense-agent
```

#### Step 2: Set Environment Variables

Create a `.env` file in the `expense_agent/` directory with your API key
(see `expense_agent/.env.example` for reference):

```bash
echo "GOOGLE_API_KEY=YOUR_AI_STUDIO_API_KEY" >> expense_agent/.env
```

#### Step 3: Install & Run

Install the backend and start the server:

```bash
make install && make dev
```

In a separate terminal, install and start the frontend (approval UI):

```bash
make install-frontend && make dev-frontend
```

#### Step 4: Test

In a third terminal, test **auto-approval** (expense under $100):

```bash
curl -X POST http://localhost:8080/apps/expense_agent/trigger/pubsub \
  -H "Content-Type: application/json" \
  -d '{
    "message": {
      "data": "eyJhbW91bnQiOjQ1LjAwLCJzdWJtaXR0ZXIiOiJib2JAY29tcGFueS5jb20iLCJjYXRlZ29yeSI6Im1lYWxzIiwiZGVzY3JpcHRpb24iOiJUZWFtIGx1bmNoIiwiZGF0ZSI6IjIwMjYtMDQtMTIifQ==",
      "attributes": {"source": "web-portal"}
    },
    "subscription": "test-sub"
  }'
```

Then test **review + HITL approval** (expense >= $100):

```bash
curl -X POST http://localhost:8080/apps/expense_agent/trigger/pubsub \
  -H "Content-Type: application/json" \
  -d '{
    "message": {
      "data": "eyJhbW91bnQiOjI1MC4wMCwic3VibWl0dGVyIjoiYWxpY2VAY29tcGFueS5jb20iLCJjYXRlZ29yeSI6InRyYXZlbCIsImRlc2NyaXB0aW9uIjoiRmxpZ2h0IHRvIE5ZQyBmb3IgY2xpZW50IG1lZXRpbmciLCJkYXRlIjoiMjAyNi0wNC0xMCJ9",
      "attributes": {"source": "web-portal"}
    },
    "subscription": "test-sub"
  }'
```

#### Step 5: Approve or Reject (HITL)

For expenses >= $100, the workflow pauses and waits for human approval.
Open the approval UI at:

```
http://localhost:8081/approval
```

You'll see pending expenses with their amount, submitter, and category.
Click **Approve** or **Reject** — the workflow resumes and logs the
manager's decision.

---

### B. Google Cloud Vertex AI

<details>
<summary>Using the cloned repository with Vertex AI</summary>

If you've already cloned the repository (as in Option A) and want to use
Vertex AI instead of AI Studio, create a `.env` file with:

```bash
echo "GOOGLE_GENAI_USE_VERTEXAI=TRUE" >> expense_agent/.env
echo "GOOGLE_CLOUD_PROJECT=YOUR_PROJECT_ID" >> expense_agent/.env
echo "GOOGLE_CLOUD_LOCATION=us-central1" >> expense_agent/.env
```

Make sure you're authenticated with Google Cloud:

```bash
gcloud auth application-default login
```

Then run `make install && make dev` to start the backend.
</details>

## Cloud Deployment

Deploy both services and all infrastructure to Google Cloud with a single
command.

**Prerequisites:** **[Google Cloud SDK](https://cloud.google.com/sdk/docs/install)**, **[Terraform](https://www.terraform.io/)**

```bash
gcloud config set project YOUR_PROJECT_ID
make infra NOTIFICATION_EMAIL=finance@example.com
```

This single command:

1. Builds container images via Cloud Build (in parallel)
2. Deploys everything via Terraform: Cloud Run services, Pub/Sub,
   IAM, Cloud Scheduler, Cloud Monitoring, and IAP

| Resource | Purpose |
| --- | --- |
| `expense-reports` topic | Receives expense report messages |
| `expense-reports-dead-letter` topic | Catches messages that fail after 5 attempts |
| `expense-reports-push` subscription | Authenticated push to backend `/trigger/pubsub` |
| `expense-daily-summary` scheduler job | Daily cron at 8:00 AM UTC |
| `expense-agent-invoker` SA | Pub/Sub → backend invocation |
| `approval-ui-invoker` SA | Frontend → backend invocation |
| `expense-review-alerts` log metric | Counts expense review alerts from the agent |
| `High-Value Expense Review` alert policy | Emails finance when an expense >= $100 arrives |

> **Note:** IAP can take **5–10 minutes** to fully propagate after the
> initial deployment. If you see a `403 Forbidden` when opening the
> approval UI, wait a few minutes and refresh.

#### Test the Deployed Agent

Publish a test expense to the Pub/Sub topic:

```bash
make remote-test
```

This publishes a $250 travel expense. The agent will:

1. Route it to the **review agent** (>= $100)
2. Analyze risk factors and emit a **structured alert log**
3. Trigger a **Cloud Monitoring email** to `NOTIFICATION_EMAIL`
4. Pause the workflow for **human approval**

Open the approval UI (printed by `make infra`) and click **Approve**
or **Reject** to resume the workflow.

#### Cleanup

```bash
make clean NOTIFICATION_EMAIL=finance@example.com
```

## Agent Details

| Attribute | Description |
| :--- | :--- |
| **Interaction Type** | Ambient (event-driven) with HITL approval |
| **Complexity** | Intermediate |
| **Agent Type** | ADK 2.0 Graph-based Workflow |
| **Components** | Function nodes: `parse_expense_email`, `route_by_amount`, `auto_approve`, `request_approval` (HITL), `process_decision`; LLM agent: `review_agent`; Tool: `emit_expense_alert` |
| **Trigger Sources** | Pub/Sub push, Cloud Scheduler (cron) |
| **Services** | Backend (ADK agent, no IAP) + Frontend (approval UI, IAP) |
| **Infrastructure** | Terraform (Cloud Run, Pub/Sub, Cloud Scheduler, Cloud Monitoring, IAM) |

## How the Agent Works

**ADK 2.0 Graph-based Workflow:**

The agent is built as a `Workflow` with conditional routing — not a single LLM
agent making all decisions. The graph structure gives you deterministic control
over the approval logic (the $100 threshold is code, not a prompt) while still
using an LLM where judgment is needed (analyzing risk factors for high-value
expenses).

1. **`parse_expense_email`** — Function node that decodes the Pub/Sub payload
   and extracts structured expense data (amount, submitter, category, etc.).

2. **`route_by_amount`** — Function node that applies the $100 threshold and
   returns a routing event (`AUTO_APPROVE` or `NEEDS_REVIEW`).

3. **`auto_approve`** — Function node that logs the approval as a structured
   JSON entry. No LLM needed.

4. **`review_agent`** — LLM agent (Gemini 2.5 Flash) that analyzes high-value
   expenses for risk factors (unusual categories, vague descriptions, round
   amounts) and emits a structured alert log via the `emit_expense_alert` tool.

5. **`request_approval`** — Generator node that yields a `RequestInput`,
   pausing the workflow until a manager approves or rejects via the
   approval UI or `POST /run`.

6. **`process_decision`** — Function node that processes the manager's
   decision and logs the outcome.

**Why two services?**

- The backend must NOT have IAP — Pub/Sub uses OIDC tokens for authenticated
  push, and IAP would block those requests.
- The frontend SHOULD have IAP — only authorized managers should access the
  approval UI.
- The frontend queries the backend's built-in ADK session APIs to find
  pending approvals, and proxies approval decisions to `POST /run` with
  service-to-service authentication (ID tokens).

**Why a graph workflow?**

- The $100 threshold is a **business rule**, not a judgment call — it belongs in
  code, not in a prompt.
- Only expensive reports consume LLM tokens, keeping costs low.
- The routing logic is **testable and auditable** — you can verify the threshold
  without running the LLM.

## Customization

| What to change | How |
| --- | --- |
| **Approval threshold** | Change `review_threshold` in `expense_agent/config.py` |
| **LLM model** | Change `model` in `expense_agent/config.py` |
| **Expense schema** | Edit the `ExpenseData` Pydantic model |
| **Review logic** | Edit the `review_agent` instruction |
| **Approval UI** | Edit `frontend/static/approval.html` |
| **Downstream actions** | Add nodes for Slack, databases, or notification systems |
| **Multi-level routing** | Add more routes (e.g., `ESCALATE` for expenses > $1000) |
| **Schedule** | Edit `schedule` in `terraform/scheduler.tf` |
| **Notification channel** | Replace email with Slack, PagerDuty, or SMS in `terraform/monitoring.tf` ([docs](https://cloud.google.com/monitoring/support/notification-options)) |

## Technologies Used

| Component | Technology |
| --- | --- |
| **Agent framework** | [ADK 2.0](https://github.com/google/adk-python) (graph-based workflows) |
| **LLM** | [Gemini](https://ai.google.dev/) |
| **Backend** | [FastAPI](https://fastapi.tiangolo.com/) via ADK |
| **Frontend** | [FastAPI](https://fastapi.tiangolo.com/) + vanilla HTML/JS |
| **Triggers** | [Cloud Pub/Sub](https://cloud.google.com/pubsub), [Cloud Scheduler](https://cloud.google.com/scheduler) |
| **Auth** | [Identity-Aware Proxy](https://cloud.google.com/iap) (frontend), OIDC (Pub/Sub → backend) |
| **Alerting** | [Cloud Monitoring](https://cloud.google.com/monitoring) |
| **Deployment** | [Cloud Run](https://cloud.google.com/run) (two services) |
| **Infrastructure** | [Terraform](https://www.terraform.io/) |

## Troubleshooting

- For general ADK issues, see the [ADK documentation](https://adk.dev).
- For trigger endpoint details, see [Ambient Agents](https://adk.dev/runtime/ambient-agents/).
- For Cloud Run deployment, see [Deploy to Cloud Run](https://adk.dev/deploy/cloud-run/).

## Disclaimer

This agent sample is provided for illustrative purposes only. It serves as a basic example of an agent and a foundational starting point for individuals or teams to develop their own agents.

Users are solely responsible for any further development, testing, security hardening, and deployment of agents based on this sample. We recommend thorough review, testing, and the implementation of appropriate safeguards before using any derived agent in a live or critical system.
