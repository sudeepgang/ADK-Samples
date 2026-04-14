# Ambient Expense Agent

An **ambient agent** that processes expense reports via Pub/Sub and
routes them through an **ADK 2.0 graph-based workflow** with
**human-in-the-loop (HITL) approval**:

- **Under $100** — auto-approved immediately (function node).
- **$100 or more** — sent to an LLM review agent that analyzes risk
  factors and emits a structured alert, then **paused for manager
  approval** via ADK 2.0's `RequestInput`.

<table>
  <thead>
    <tr>
      <th colspan="2">Key Features</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>🔄</td>
      <td><strong>ADK 2.0 Graph Workflow:</strong> Conditional routing with function nodes and LLM agents in the same graph — business rules stay in code, LLM handles judgment calls.</td>
    </tr>
    <tr>
      <td>📡</td>
      <td><strong>Ambient & Event-Driven:</strong> No user interaction to start — expenses arrive via <a href="https://cloud.google.com/pubsub">Pub/Sub</a> triggers and are processed automatically.</td>
    </tr>
    <tr>
      <td>✋</td>
      <td><strong>Human-in-the-Loop:</strong> High-value expenses pause the workflow with <code>RequestInput</code> until a manager approves or rejects via a dedicated approval UI.</td>
    </tr>
    <tr>
      <td>☁️</td>
      <td><strong>Production-Ready Deployment:</strong> One-command <a href="https://www.terraform.io/">Terraform</a> setup — two <a href="https://cloud.google.com/run">Cloud Run</a> services, Pub/Sub, Cloud Scheduler, Cloud Monitoring alerts, IAM, and <a href="https://cloud.google.com/iap">IAP</a>.</td>
    </tr>
  </tbody>
</table>

## Agent Details

| Attribute | Description |
| :--- | :--- |
| **Interaction Type** | Ambient (event-driven) with HITL approval |
| **Complexity** | Intermediate |
| **Agent Type** | ADK 2.0 Graph-based Workflow |
| **Trigger Sources** | Pub/Sub push, Cloud Scheduler (cron) |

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
                  │      parse_expense_email      │
                  └───────────────┬───────────────┘
                                  │
                  ┌───────────────┴───────────────────────┐
                  │           route_by_amount             │
                  └──────┬───────────────────────┬────────┘
                         │                       │
                  < $100 │                       │ >= $100
                         ▼                       ▼
                ┌──────────────┐     ┌──────────────────┐
                │ auto_approve │     │   review_agent   │
                │ (log + done) │     │  (LLM + alert)   │
                └──────────────┘     └──────────────────┘
                                               │
                                      ┌────────┴──────────┐
                                      │ request_approval  │
                                      │ (HITL — pauses    │
                                      │  for manager)     │
                                      └────────┬──────────┘
                                               │
                                  ┌────────────┴──────────────┐
                                  │  Approval UI / POST /run  │
                                  └────────────┬──────────────┘
                                               │
                                      ┌────────┴──────────┐
                                      │ process_decision  │
                                      │ (log outcome)     │
                                      └───────────────────┘
```

## How the Agent Works

The agent is a `Workflow` with conditional routing — the $100 threshold is code,
not a prompt, and only high-value expenses hit the LLM. See
`expense_agent/agent.py` for the full graph definition.

## Getting Started

**Prerequisites:** **[Python 3.11+](https://www.python.org/downloads/)**, **[uv](https://github.com/astral-sh/uv)**

> **Note:** This sample uses ADK 2.0 (alpha). Install with
> `pip install google-adk --pre` or let `uv sync` handle it.

#### Step 1: Clone Repository

```bash
git clone https://github.com/google/adk-samples.git
cd adk-samples/python/agents/ambient-expense-agent
```

#### Step 2: Set Environment Variables

Create a `.env` file in `expense_agent/` (see `expense_agent/.env.example`).

**Google AI Studio (recommended)** — get an **[API key](https://aistudio.google.com/app/apikey)**:

```bash
echo "GOOGLE_API_KEY=YOUR_AI_STUDIO_API_KEY" >> expense_agent/.env
```

<details>
<summary><strong>Using Vertex AI instead?</strong></summary>

```bash
echo "GOOGLE_GENAI_USE_VERTEXAI=TRUE" >> expense_agent/.env
echo "GOOGLE_CLOUD_PROJECT=YOUR_PROJECT_ID" >> expense_agent/.env
echo "GOOGLE_CLOUD_LOCATION=us-central1" >> expense_agent/.env
```

Make sure you're authenticated: `gcloud auth application-default login`
</details>

#### Step 3: Install & Run

```bash
make install && make dev
```

In a separate terminal, start the frontend (approval UI):

```bash
make install-frontend && make dev-frontend
```

#### Step 4: Test

Open the ADK playground to interact with the agent directly:

```bash
make playground
```

This starts the ADK web UI at `http://localhost:8501`.

To test the full Pub/Sub trigger flow, send an expense in a third terminal:

```bash
curl -s http://localhost:8080/apps/expense_agent/trigger/pubsub \
  -H "Content-Type: application/json" \
  -d "{\"message\":{\"data\":\"$(echo '{"amount":250,"submitter":"alice@company.com","category":"travel","description":"Flight to NYC","date":"2026-04-10"}' | base64)\",\"attributes\":{\"source\":\"test\"}},\"subscription\":\"test-sub\"}"
```

This $250 expense triggers review + HITL approval. Open the approval UI
at `http://localhost:8081/approval` to approve or reject it.

> **Tip:** Expenses under $100 are auto-approved — change `amount` to
> `45` to test that path.

## Cloud Deployment

Deploy both services and all infrastructure to Google Cloud with a single
command.

**Prerequisites:** **[Google Cloud SDK](https://cloud.google.com/sdk/docs/install)**, **[Terraform](https://www.terraform.io/)**

```bash
gcloud config set project YOUR_PROJECT_ID
make deploy NOTIFICATION_EMAIL=finance@example.com
```

This builds container images (in parallel) and deploys everything via
Terraform: two Cloud Run services, Pub/Sub (with dead-letter), Cloud
Scheduler (daily 8:00 UTC), Cloud Monitoring alerts, IAM, and IAP.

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

Open the approval UI (printed by `make deploy`) and click **Approve**
or **Reject** to resume the workflow.

#### Cleanup

```bash
make clean NOTIFICATION_EMAIL=finance@example.com
```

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

## Troubleshooting

- For general ADK issues, see the [ADK documentation](https://adk.dev).
- For trigger endpoint details, see [Ambient Agents](https://adk.dev/runtime/ambient-agents/).
- For Cloud Run deployment, see [Deploy to Cloud Run](https://adk.dev/deploy/cloud-run/).

## Disclaimer

This agent sample is provided for illustrative purposes only. It serves as a basic example of an agent and a foundational starting point for individuals or teams to develop their own agents.

Users are solely responsible for any further development, testing, security hardening, and deployment of agents based on this sample. We recommend thorough review, testing, and the implementation of appropriate safeguards before using any derived agent in a live or critical system.
