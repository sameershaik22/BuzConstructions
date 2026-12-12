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

This repository currently contains generated Python cache files, a local database file, a downloaded executable, and an environment file. Review these before distributing or deploying the repository. Rotate any real credentials that may have been committed. This documentation change does not remove or alter those files.
