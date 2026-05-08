# CoFund

Sveriges operativa sponsorplattform för verifierade sociala företag.

## Om projektet

CoFund är en tvåsidig B2B-plattform som verifierar sociala företag, strukturerar sponsringscase och möjliggör digital avtalssignering mellan sponsor och socialt företag. Betalning sker alltid direkt mellan parterna utanför CoFund.

## Tech stack

- Frontend: React + TypeScript + Tailwind CSS (Vite)
- Backend: Python FastAPI + SQLAlchemy 2.0 + Pydantic v2
- Databas: Supabase (PostgreSQL + RLS)
- Auth: Supabase Auth
- Hosting: Vercel (frontend) + Railway (backend)
- Monitoring: Sentry

## Mappstruktur
```
cofund/
├── frontend/          # React + TypeScript + Tailwind
├── backend/           # Python FastAPI
├── CoFund_minne.md    # Operativt sessionsminne
└── CoFund_IMPLEMENTATION_PLAN.md  # Fasplan och status
```
