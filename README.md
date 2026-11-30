# Coffee Shop Manager Agent

An AI-powered coffee shop operations assistant built with Google Agent Development Kit (ADK), FastAPI and Google Sheets.

## Overview

The Coffee Shop Manager Agent helps a coffee shop manager prepare for high-demand periods during a university graduation weekend. It analyses historical point-of-sale (POS) data alongside the current graduation schedule to identify expected product demand spikes and potential service bottlenecks.

The agent converts these findings into practical inventory and staffing recommendations. It can also add approved tasks to a Google Sheets TODO list, but spreadsheet changes require explicit user approval.

## Business Objective

Help the coffee shop manager make better operational decisions by:
- Identifying product demand patterns around graduation ceremonies.
- Estimating potential demand spikes using historical POS data.
- Predicting service bottlenecks using historical waiting times.
- Recommending inventory and staffing adjustments.
- Preparing actionable tasks for manager approval.

## Technology Stack

| Component | Technology |
|---|---|
| AI Agent Framework | Google Agent Development Kit (ADK) |
| Language Model | Gemini 3.1 Flash Lite (configurable) |
| Backend API | FastAPI |
| Spreadsheet Integration | Google Sheets API |
| Google API Authentication | Application Default Credentials |
| Execution Environment | Docker and Google Cloud Run |
| Runtime | Python 3.12 |

## Application Architecture

The application follows an agent-based architecture:

1. **User Interface:** A coffee-themed web interface allows the manager to interact with the agent.
2. **API Layer:** FastAPI exposes HTTP and WebSocket endpoints for chat interactions.
3. **Agent Layer:** Google ADK manages the agent, its instructions and tool interactions.
4. **Execution Layer:** A sandbox is used to execute Python and shell commands for data analysis.
5. **Data Layer:** Google Sheets provides historical POS data and stores approved operational tasks.

## Key Integrations

- Google Sheets API for reading POS records and managing operational task lists.
- Google Cloud authentication through Application Default Credentials.
- Gemini for interpreting the business context and generating recommendations.
- Google Cloud Run for application deployment.

## Business Workflow

The agent is designed to support coffee shop operations during a university graduation weekend.

### 1. Historical Data Analysis

- Reads historical point-of-sale data from the `POS-2025` worksheet tab.
- Analyses demand patterns for Cold Brew, Alternative Milk and Extra Espresso.
- Examines product demand in relation to graduation ceremony end times.
- Uses historical customer waiting times to identify potential service bottlenecks.

### 2. Demand and Bottleneck Assessment

- Maps historical demand patterns to the current graduation schedule.
- Identifies ceremony time slots where product demand may increase.
- Estimates potential waiting-time pressure using historical observations.
- Highlights the most important two or three ceremony-related findings.

### 3. Staffing Recommendations

The agent applies the following operational rules:

- If a predicted high-volume time slot has a waiting time above 10 minutes and fewer than two cashiers are working, it recommends adding another cashier.
- If two cashiers are already working and complex-product demand is expected to increase, it identifies a possible barista-capacity bottleneck and recommends a Support Barista.

### 4. Inventory and Task Planning

The agent prepares actionable inventory and staffing recommendations for the manager.

Before making spreadsheet changes, it explicitly asks:

> Would you like me to add these tasks to your 'TODO-2026' TODO list?

No task is written without explicit user approval.

### 5. Google Sheets Task Management

After approval, the agent:

- Checks whether the `TODO-2026` worksheet tab exists.
- Creates the tab if it is missing.
- Appends the approved tasks.
- Records each task with the following fields:

| Field | Description |
|---|---|
| Task | Recommended operational action |
| Category | Staffing or Inventory |
| Ceremony | Related graduation ceremony |
| Date_Added | Date the task is recorded |

## API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/` | GET | Serves the web chat interface |
| `/chat` | POST | Handles chat requests |
| `/ws` | WebSocket | Supports interactive chat communication |

## Deployment

The application was deployed to Google Cloud Run.

| Setting | Value |
|---|---|
| Cloud Project | `data-bigquery-507011` |
| Cloud Run Service | `track3-coffee-agent` |
| Region | `asia-south1` |
| Runtime | Python 3.12 |
| Container | Docker |

**Deployed application:**
https://track3-coffee-agent-312759205825.asia-south1.run.app

## Configuration

The application reads configuration through environment variables:

| Variable | Purpose |
|---|---|
| `SPREADSHEET_ID` | Google Spreadsheet identifier |
| `GEMINI_MODEL` | Gemini model selection |
| `PORT` | Application server port; defaults to 8080 |

Google Cloud credentials are obtained through Application Default Credentials. No credentials or API keys should be committed to this repository.

## Local Setup

### Prerequisites
- Python 3.12
- Google Cloud project with required APIs enabled
- Google Sheets access for the authenticated identity
- A Google Spreadsheet ID

### Installation
1. Clone this repository.
2. Navigate to the project directory.
3. Install dependencies using `pip install -r requirements.txt`.

### Environment Variables
- `SPREADSHEET_ID`: Google Spreadsheet identifier.
- `GEMINI_MODEL`: Gemini model selection.
- `PORT`: Application port (defaults to 8080).

Configure Google Cloud Application Default Credentials before running the application.

### Run Locally
Start the application using `uvicorn main:app --host 0.0.0.0 --port 8080`.
Open `http://localhost:8080` in your browser.

## Security Considerations and Limitations

- The agent supports shell-command execution and relies on sandbox isolation. This capability requires strict security controls before production use.
- The `/chat` and `/ws` routes do not visibly implement user authentication in the recovered source.
- Fixed user and session identifiers are used by the chat runner. Session isolation should be reviewed before multi-user deployment.
- Dependencies in the original requirements file are not version-pinned.
- The Google Sheets write workflow has not been independently validated end-to-end.
- The agent instructions require explicit user approval before spreadsheet modifications.

These observations describe the recovered source and should be addressed before production use.

## Repository Contents

- `main.py` — Agent logic, Google Sheets integration and FastAPI application.
- `requirements.txt` — Python dependencies.
- `Dockerfile` — Container build configuration.
- `.gitignore` — Excludes local and sensitive files.
