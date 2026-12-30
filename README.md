# Writathon Lead Management System

A CRM for running writing events (Writathons). It handles the full journey of a participant: registration by a parent, story submission, staff review, payment, and publication tracking.

Parents use a public portal with no account required. Staff and administrators use a protected dashboard to manage leads, submissions, reviews, emails, and events.

## How It Works

1. A parent fills out the interest form. A lead is created with a tracking ID such as `WR-2026-K7QX9M2P`.
2. A confirmation email is sent to the parent.
3. Reminder emails are scheduled for leads that have not submitted a story yet. Reminders stop once a story is submitted.
4. The parent uploads the story as a DOCX or PDF file.
5. Staff record a manual originality check and then mark the story as eligible or not eligible. Not-eligible stories require feedback for the parent.
6. Eligible parents receive a payment link. Payment is confirmed through a signed gateway webhook.
7. Paid stories move to the publication queue, where staff track readiness and the published URL.

Leads, submissions, payments, and publications update their status as they move through these steps.

## Main Features

### Public Portal

- Interest form for parents to register a child for a Writathon.
- Tracking page where a parent can check the status of a registration by tracking ID or access token.
- Story submission page accepting DOCX and PDF files up to 25 MB, with file type validation.
- Payment checkout page for eligible stories.
- No parent login is needed. Access is tied to the lead's tracking ID or access link.

### Staff Dashboard

- Overview of leads and workload for staff, and full statistics for admins.
- Lead list with search, filters, status updates, bulk actions, and ownership assignment.
- Lead detail view showing the submission, review, payment, publication, and communication history.
- Submission queue for downloading and reviewing stories.
- Originality check recording with notes, reference sources, and a pass or flagged result.
- Review decisions with parent feedback and internal notes.
- Publication tracking with notes, URLs, and status.
- Email templates with variable preview, plus a communication log with resend support.
- On-demand reminder job trigger. A background task also checks reminders hourly.
- Student directory with participation history.
- Writathon event management.
- Team management for admins, including creating and deactivating staff accounts.

## Tech Stack

**Frontend:** React 19, TypeScript, Vite, Tailwind CSS, TanStack Query, React Router, Axios

**Backend:** FastAPI, SQLAlchemy, Pydantic, SQLite by default, JWT authentication, PBKDF2-SHA256 password hashing

## Local Setup

### Requirements

- Python 3.11 or newer
- Node.js 18 or newer
- npm

### Backend

```bash
cd backend
python -m venv .venv
```

Activate the virtual environment:

```powershell
# Windows PowerShell
.venv\Scripts\Activate.ps1
```

```bash
# macOS / Linux
source .venv/bin/activate
```

Install dependencies and configure the environment:

```bash
pip install -r requirements.txt
cp .env.example .env
```

Edit `backend/.env` and set at least `SECRET_KEY`. To use the demo data, set `DEMO_MODE=true`. See `backend/.env.example` for all available settings.

Start the API:

```bash
uvicorn app.main:app --reload --port 8000
```

- API base URL: `http://localhost:8000/api/v1`
- Health check: `http://localhost:8000/health`
- Swagger docs: `http://localhost:8000/docs`

Database tables are created on startup. If you already have an old `writathon.db` from before the student records change, remove it once so the schema is recreated.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

The frontend runs at `http://localhost:5173`. It uses `http://localhost:8000/api/v1` by default. To change the API URL, create `frontend/.env` with:

```env
VITE_API_BASE_URL=http://localhost:8000/api/v1
```

## Demo Accounts

Available only when `DEMO_MODE=true` in `backend/.env`:

| Role | Email | Password |
| --- | --- | --- |
| Admin | `admin@writathon.com` | `admin123` |
| Staff reviewer | `reviewer@writathon.com` | `staff123` |

Parents do not log in. Use the public portal routes listed below.

## Routes

### Public Pages

- `/` or `/register` - interest form
- `/submit-story` - story submission
- `/status` - registration status tracker
- `/payment/:token` - payment checkout

### Staff and Admin Pages

- `/login` - staff login
- `/staff/dashboard` - staff dashboard
- `/admin/dashboard` - admin dashboard
- `/admin/leads` - all leads
- `/admin/leads/:id` - lead detail
- `/admin/submissions` - story submissions
- `/admin/students` - students and participation history
- `/admin/writathons` - Writathon events
- `/admin/templates` - email templates
- `/admin/communications` - email log
- `/admin/team` - team management (admin only)

Staff routes require a valid JWT with the `STAFF` or `ADMIN` role. Admin-only routes require `ADMIN`.

## Configuration

The backend reads `backend/.env`. Key variables:

| Variable | Purpose |
| --- | --- |
| `SECRET_KEY` | Required. Signs JWT tokens. |
| `DATABASE_URL` | SQLAlchemy database URL. Defaults to `sqlite:///./writathon.db`. |
| `FRONTEND_URL` | Used to build links in emails. |
| `CORS_ORIGINS` | Comma-separated list of allowed frontend origins. |
| `ADMIN_EMAIL` / `ADMIN_PASSWORD` | Creates the first admin account on startup if no admin exists. |
| `DEMO_MODE` | Seeds demo users and leads and enables mock checkout. Keep `false` in production. |
| `SMTP_HOST` and related SMTP values | Outgoing email settings. If `SMTP_HOST` is empty, emails are logged as `PENDING` instead of being sent. |
| `PAYMENT_WEBHOOK_SECRET` | Shared secret used to verify payment webhook signatures. |
| `RATE_LIMIT_PER_MINUTE` | Per-IP limit for login, registration, tracking lookups, and story uploads. |

## Project Structure

```text
lead-management-system/
├── backend/
│   ├── app/
│   │   ├── api/          # FastAPI route handlers
│   │   ├── core/         # Config, database, security, rate limiting
│   │   ├── models/       # SQLAlchemy models
│   │   ├── schemas/      # Pydantic schemas
│   │   └── services/     # Email, payments, storage, reminders
│   ├── alembic/          # Database migrations
│   ├── uploads/          # Uploaded story files
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── api/          # API client and types
│   │   ├── components/   # Shared UI components
│   │   ├── context/      # Authentication context
│   │   └── pages/        # Public and staff pages
│   └── package.json
└── netlify.toml
```

## Tests

Backend test scripts live in `backend/`:

```bash
cd backend
python test_security.py
python test_workflow.py
python test_integration.py
python test_edge_cases.py
```

## Deployment Notes

- Set a strong `SECRET_KEY` and a real `PAYMENT_WEBHOOK_SECRET`.
- Set `DEMO_MODE=false`.
- Set `CORS_ORIGINS` to your deployed frontend URL.
- Set `ADMIN_EMAIL` and `ADMIN_PASSWORD` to create the first admin account.
- Configure SMTP settings so emails are delivered.
- `netlify.toml` builds the frontend from `frontend/` and publishes `frontend/dist`.
