# 🤖 Agentic Financial Assistant

An AI-powered financial management and risk analysis system that combines **transaction management, AI analysis, risk & fraud detection, human approval, and audit tracking** into one integrated application.

The system follows an agentic workflow where financial activities are analyzed automatically and high-risk actions can be sent to a human reviewer before completion.

---

## 🚀 Project Overview

The **Agentic Financial Assistant** is a full-stack financial application designed to assist users in managing financial transactions and identifying potentially risky or fraudulent activities.

The application provides:

- 🔐 User Authentication
- 📊 Financial Dashboard
- 💰 Transaction Management
- 🎫 Support Ticket Management
- 🤖 AI Analysis
- 🛡️ Risk & Fraud Detection
- 👤 Human Approval Workflow
- 📋 Audit Trail
- 🔄 Agentic Decision Workflow

The main objective is to combine **automation + AI analysis + human oversight** for safer financial operations.

---

# 🏗️ System Architecture

```text
                    ┌─────────────────────┐
                    │       USER          │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │   React Frontend    │
                    │     Vite + CSS      │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │    FastAPI Backend  │
                    │      Python         │
                    └──────────┬──────────┘
                               │
              ┌────────────────┼────────────────┐
              │                │                │
              ▼                ▼                ▼
        ┌──────────┐     ┌───────────┐    ┌───────────┐
        │Transactions│    │ AI Agent  │    │ Risk/Fraud│
        └─────┬────┘     └─────┬─────┘    └─────┬─────┘
              │                │                │
              └────────────────┼────────────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │ Human Approval      │
                    │ Approve / Reject    │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │    Audit Trail      │
                    │ Complete History    │
                    └─────────────────────┘
     
Main Workflow

The application follows this workflow:               User
 ↓
Login
 ↓
Dashboard
 ↓
Transaction / Support Ticket
 ↓
AI Analysis
 ↓
Risk & Fraud Detection
 ↓
Human Approval
 ↓
Approve / Reject
 ↓
Audit Trail

Transaction workflow:

User enters transaction amount
              ↓
       Transaction Created
              ↓
        Risk Analysis
              ↓
       Risk Classification
        ┌─────┼─────┐
        ↓     ↓     ↓
       LOW  MEDIUM HIGH
                    ↓
             Human Approval
                    ↓
              Approve/Reject
                    ↓
                Audit Log

Features
🔐 Authentication

Users can log into the application using their registered credentials.

The authentication system provides access to the financial dashboard and application features.

📊 Dashboard

The dashboard provides an overview of financial activities.

It can display:

Financial statistics
Transactions
Risk information
Approval information
Audit information
Support activity
💰 Transaction Management

Users can create financial transactions by entering:

Transaction ID
Customer ID
Amount
Payment Method
Transaction Status
Failure Reason
Dispute Status

Example:

Transaction ID : TXN-3001
Customer ID    : CUST-101
Amount         : ₹150000
Payment Method : BANK_TRANSFER
Status         : SUCCESS
Dispute Status : NONE

The entered amount is sent to the backend and used during risk analysis.

🛡️ Risk & Fraud Detection

The application automatically analyzes transactions using rule-based risk analysis.

Risk indicators include:

Transaction Amount
Amount	Risk Score
Below ₹50,000	0
₹50,000 – ₹99,999	+20
₹1,00,000 or above	+40
Transaction Status

Failed or declined transactions increase the risk score.

FAILED
DECLINED

adds additional risk.

Dispute Status

Transactions with an active dispute increase the risk score.

Failure Reason

If a transaction contains a failure reason, additional risk points are added.

📈 Risk Classification

The calculated risk score is converted into a risk level.

Score >= 70
      ↓
    HIGH
      ↓
Human approval required
Score >= 30
      ↓
   MEDIUM
      ↓
Review recommended
Score < 30
      ↓
     LOW
      ↓
No immediate action required
👤 Human Approval

High-risk activities can be sent to a human approval queue.

The approval page provides:

Pending requests
Approved requests
Rejected requests
Transaction information
Amount
Risk level
Risk reason
Approve button
Reject button
Approval workflow
HIGH RISK
   ↓
Approval Request
   ↓
Human Reviewer
   ├── Approve
   └── Reject

Each decision is recorded with:

Reviewer note
Decision
Review timestamp
📋 Audit Trail

The Audit Trail maintains a history of important system activities.

Audit records can contain:

Action
Entity type
Entity ID
Decision
Reason
Human approval requirement
Creation timestamp

Example:

Action:
HUMAN_APPROVAL

Entity:
APPROVAL

Decision:
APPROVED

Reason:
Approved by human reviewer

Human Approval:
YES

This provides traceability for AI and human decisions.

🎫 Support Tickets

The system includes support ticket management.

Users can create and manage support requests.

Support tickets can enter the agentic workflow and be analyzed before appropriate actions are taken.

🤖 AI / Agentic Workflow

The system is designed around an agentic approach.

Different stages of the application perform specialized tasks.

Input
  ↓
Support / Transaction
  ↓
AI Analysis
  ↓
Risk Assessment
  ↓
Decision
  ↓
Human Approval if Required
  ↓
Audit

This provides a combination of:

Automation
AI-based reasoning
Risk analysis
Human-in-the-loop control
Auditability
🛠️ Technology Stack
Frontend
React
Vite
JavaScript
Axios
React Router
CSS
Backend
Python
FastAPI
Uvicorn
SQLAlchemy
Pydantic
Database
SQLAlchemy ORM
Relational database
Development Tools
Visual Studio Code
PowerShell
Git
GitHub

Project Structure:
AgenticFinancialAssistant/
│
├── backend/
│   │
│   ├── app/
│   │   │
│   │   ├── api/
│   │   │   ├── agent.py
│   │   │   ├── approvals.py
│   │   │   ├── audit.py
│   │   │   ├── auth.py
│   │   │   ├── dashboard.py
│   │   │   ├── expense.py
│   │   │   ├── income.py
│   │   │   ├── risky.py
│   │   │   ├── support.py
│   │   │   └── transactions.py
│   │   │
│   │   ├── database/
│   │   │
│   │   ├── models/
│   │   │   ├── approval.py
│   │   │   ├── audit_log.py
│   │   │   ├── expense.py
│   │   │   ├── income.py
│   │   │   ├── transaction.py
│   │   │   ├── support_ticket.py
│   │   │   └── user.py
│   │   │
│   │   └── schemas/
│   │
│   ├── main.py
│   ├── requirements.txt
│   └── venv/
│
├── frontend/
│   │
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   │   ├── Dashboard.jsx
│   │   │   ├── Transactions.jsx
│   │   │   ├── Analysis.jsx
│   │   │   ├── RiskFraud.jsx
│   │   │   ├── Approvals.jsx
│   │   │   ├── Audit.jsx
│   │   │   └── Tickets.jsx
│   │   │
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   ├── package.json
│   └── vite.config.js
│
├── database/
│
├── docs/
│
└── README.md

Installation
Prerequisites

Install the following:

Python 3.x
Node.js
npm
Git
Visual Studio Code
🐍 Backend Setup

Open PowerShell.

Go to the backend:

cd "AgenticFinancialAssistant\backend"

Create/activate the virtual environment:

.\venv\Scripts\Activate.ps1

Install dependencies:

pip install -r requirements.txt

Start FastAPI:

python -m uvicorn main:app --reload

Backend will run at:

http://127.0.0.1:8000

FastAPI Documentation

Once the backend is running, open:

http://127.0.0.1:8000/docs

FastAPI automatically provides interactive API documentation.

You can test API endpoints directly from the Swagger interface.

⚛️ Frontend Setup

Open another PowerShell window.

Go to:cd "AgenticFinancialAssistant\frontend"

Install dependencies: npm install

Start the frontend: npm run dev

The frontend will normally run at: http://localhost:5173

Frontend + Backend Connection

The frontend communicates with the FastAPI backend using Axios.

Local API: http://127.0.0.1:8000

API requests are made using endpoints such as:

GET  /transactions/
POST /transactions/

GET  /risk/analyze/{transaction_id}

GET  /approvals/
PUT  /approvals/{approval_id}/approve
PUT  /approvals/{approval_id}/reject

GET  /audit/
GET  /audit/{audit_id}

API requests are made using endpoints such as:

GET  /transactions/
POST /transactions/

GET  /risk/analyze/{transaction_id}

GET  /approvals/
PUT  /approvals/{approval_id}/approve
PUT  /approvals/{approval_id}/reject

GET  /audit/
GET  /audit/{audit_id}

Important API Endpoints
Authentication
Authentication endpoints

Authentication is handled through the auth.py API module.

Transactions
Create transaction
POST /transactions/

Example request:

{
  "transaction_id": "TXN-3001",
  "customer_id": "CUST-101",
  "amount": 150000,
  "payment_method": "BANK_TRANSFER",
  "status": "SUCCESS",
  "failure_reason": null,
  "dispute_status": "NONE"
}
Get all transactions
GET /transactions/
Get transaction
GET /transactions/{transaction_id}
🛡️ Risk API

Analyze a transaction:

GET /risk/analyze/{transaction_id}

Example:

GET /risk/analyze/TXN-3001

Example response:

{
  "transaction_id": "TXN-3001",
  "amount": 150000,
  "risk_score": 40,
  "risk_level": "MEDIUM",
  "reasons": [
    "Transaction amount is very high"
  ],
  "recommended_action": "Review recommended"
}

The final risk score can increase further if additional risk indicators exist.

👤 Approval APIs

Get all approvals:

GET /approvals/

Create an approval request:

POST /approvals/

Approve:

PUT /approvals/{approval_id}/approve

Reject:

PUT /approvals/{approval_id}/reject

Example approval decision:

{
  "reviewer_note": "Approved by human reviewer"
}
📋 Audit APIs

Get all audit records:

GET /audit/

Get a single audit record:

GET /audit/{audit_id}
🧪 Testing
Test backend
Invoke-RestMethod -Uri "http://127.0.0.1:8000/" -Method Get

Expected:

{
  "message": "Agentic Financial Assistant API",
  "status": "running"
}
Test API documentation

Open:

http://127.0.0.1:8000/docs
Test transaction creation

Example:

Invoke-RestMethod `
-Uri "http://127.0.0.1:8000/transactions/" `
-Method Post `
-ContentType "application/json" `
-Body '{
  "transaction_id":"TXN-3001",
  "customer_id":"CUST-101",
  "amount":150000,
  "payment_method":"BANK_TRANSFER",
  "status":"SUCCESS",
  "failure_reason":null,
  "dispute_status":"NONE"
}'
Test risk analysis
Invoke-RestMethod `
-Uri "http://127.0.0.1:8000/risk/analyze/TXN-3001" `
-Method Get
Test approvals

Get approvals:

Invoke-RestMethod `
-Uri "http://127.0.0.1:8000/approvals/" `
-Method Get
Test audit trail
Invoke-RestMethod `
-Uri "http://127.0.0.1:8000/audit/" `
-Method Get
🔐 Security

Do not commit sensitive information to GitHub.

Never upload:

.env
passwords
API keys
secret keys
database credentials
backend/venv/
frontend/node_modules/

Use environment variables for production credentials.

🌐 Deployment

The application can be deployed using separate services.

Recommended architecture:

GitHub
   │
   ├── Frontend
   │      ↓
   │    Vercel
   │
   └── Backend
          ↓
        Render

The React frontend can be deployed through Vercel.

The FastAPI backend can be deployed through Render or another Python-compatible hosting service.

After deployment, update the frontend API URL:

const API = "https://your-backend-url.com";

instead of:

const API = "http://127.0.0.1:8000";
📱 User Flow
1. Login

User enters credentials.

Login
 ↓
Dashboard
2. Create Transaction

User enters:

Transaction ID
Customer ID
Amount
Payment Method
Status
3. Risk Analysis

The system evaluates:

Amount
Transaction Status
Dispute Status
Failure Reason
4. Risk Classification
LOW
MEDIUM
HIGH
5. Human Approval

High-risk actions can be sent for human review.

Approve
or
Reject
6. Audit Trail

The system records the decision for traceability.

🧑‍💻 Example End-to-End Scenario

Suppose the user enters:

Transaction ID : TXN-3001
Customer ID    : CUST-101
Amount         : ₹150000
Payment Method : BANK_TRANSFER
Status         : SUCCESS

The system processes:

Transaction Created
        ↓
Risk Analysis
        ↓
Amount Risk Detected
        ↓
Risk Score Calculated
        ↓
Risk Level
        ↓
Human Approval if required
        ↓
Approve / Reject
        ↓
Audit Record

The complete process can be monitored through the application's pages.

🎯 Project Objectives

The project aims to:

Automate financial transaction processing.
Analyze financial risk.
Detect suspicious activities.
Provide AI-assisted decision making.
Introduce human approval for sensitive actions.
Maintain a complete audit trail.
Provide a centralized financial management interface.
Demonstrate an agentic AI workflow.
📌 Advantages
Automated risk assessment
Human-in-the-loop decision making
Centralized transaction management
Fraud/risk indicators
Approval workflow
Auditability
Full-stack architecture
REST API integration
Scalable architecture
🔮 Future Enhancements

Possible future improvements include:

Machine-learning-based fraud detection
Real-time fraud monitoring
Transaction anomaly detection
Credit-score integration
Advanced financial forecasting
Email/SMS alerts
Role-based access control
PostgreSQL production database
Docker deployment
Cloud deployment
Advanced AI agents
Real-time notifications
Financial recommendation engine
Explainable AI risk reports