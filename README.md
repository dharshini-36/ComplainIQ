# ComplainIQ

**AI-powered customer complaint intelligence and resolution platform**

ComplainIQ helps companies manage customer complaints and use AI to find the common problems behind them. Instead of only resolving complaints one by one, it analyzes them together to show what customers are complaining about, how serious the problem is, how many customers are affected, and which problem should be fixed first.

## Objective

To transform customer complaints into actionable insights that help companies resolve issues faster and identify which problems should be fixed first.

## Features

### Customer
- Submit complaints through a web/PWA application (text and chat)
- Upload screenshots or documents
- Track complaint status
- Chat with support
- Give feedback (CSAT)

### Employee / Support
- Complaint dashboard
- AI category, sentiment, urgency and intent detection
- Automatic complaint assignment
- Similar and repeated complaint detection
- AI reply and resolution suggestions
- Escalation for serious or repeated complaints
- Customer history (Customer 360)

### Admin
- Complaint trend dashboard
- Complaint spike detection
- SLA monitoring and team performance
- Root-cause hints
- Business impact score and Fix-First Score
- AI-generated reports (Problem → Evidence → Action)
- Convert technical complaints into engineering tasks

## What makes it different

Most complaint systems focus on resolving individual tickets. ComplainIQ focuses on understanding complaints collectively and identifying the business problem behind them.

## Tech Stack

| Part | Technology |
|---|---|
| Frontend | React (TypeScript), PWA |
| Auth, Database, Storage | Firebase |
| Backend | Python FastAPI |
| AI/NLP | Gemini API |
| Hosting | Vercel (frontend), Render (backend) |

## Project Structure

```
ComplainIQ/
├── frontend/   # React PWA
├── backend/    # FastAPI backend
└── README.md
```

## Status

In development.