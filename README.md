# BUZ Construction Group — Website Platform

A full-stack website platform for BUZ Construction Group Inc., combining a Next.js frontend with a FastAPI backend for website content and customer enquiry workflows.

## Application structure

```text
BuzConstructions/
├── backend/
│   ├── app/
│   │   ├── database/     # SQLAlchemy database setup
│   │   ├── models/       # Database models
│   │   ├── routes/       # API route modules
│   │   ├── schemas/      # Request and response schemas
│   │   └── utils/        # Authentication and email utilities
│   ├── main.py           # FastAPI application
│   └── requirements.txt
└── frontend/
    ├── app/              # Next.js App Router pages
    ├── components/       # Shared UI components
    └── package.json
```

## Frontend

The frontend uses Next.js 16, React 19, TypeScript, and Lucide icons. Its pages cover the company, services, residential and commercial work, design-build, project management, renovations, portfolio, service areas, blog, jobs, contact, FAQ, and administrative workflows.

### Run the frontend

```bash
cd frontend
npm install
npm run dev
```

The development server runs at [http://localhost:3000](http://localhost:3000).

## Backend

The FastAPI application exposes route groups for:
- Leads
- Contact enquiries
- Projects
- Testimonials
- Google reviews
- Team information
- Jobs
- Blog content
- Newsletter subscriptions
- Admin operations

### Run the backend

```bash
cd backend
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS / Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

API documentation is available at [http://localhost:8000/docs](http://localhost:8000/docs).

## Configuration

Configure the backend database and frontend origin using local environment variables. The backend reads `FRONTEND_URL` for CORS configuration and includes the production site origin in its allowed origins. Never commit real credentials or private environment files.

## Deployment

The frontend and backend are separate services and should be deployed with their respective build/start commands and environment configuration. Verify CORS, database connectivity, upload storage, and email settings in the target environment before release.

## Repository hygiene

Local environment files, SQLite databases, Python caches, virtual environments, uploaded files, and downloaded executables are excluded through the root `.gitignore`. Keep real credentials in deployment environment settings or an untracked local `.env` file. Use placeholder-only examples when documenting required variables.

The previously tracked environment file and local database have been removed from the current branch. If the environment file contained real credentials, revoke or rotate them; deleting a file from the latest commit does not invalidate credentials or erase older Git history.
