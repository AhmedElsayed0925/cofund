# CoFund — Sessionsminne

**Senast uppdaterad:** 2026-04-25

---

## Vad projektet är

CoFund är en tvåsidig B2B-plattform som verifierar sociala företag, strukturerar sponsringscase och möjliggör digital avtalssignering mellan sponsor och socialt företag. Plattformen är en operativ sponsor- och avtalshubb — inte fintech, inte crowdfunding, inte betalförmedlare. Betalning sker alltid direkt mellan parterna utanför CoFund.

## Tech stack (låst)

- Frontend: React + TypeScript + Tailwind CSS (Vite)
- Backend: Python FastAPI + SQLAlchemy 2.0 + Pydantic v2
- Databas: Supabase (PostgreSQL + RLS)
- Auth: Supabase Auth (e-post/lösenord MVP-A, BankID fas 2)
- Hosting: Vercel (frontend) + Railway (backend)
- Fillagring: Supabase Storage
- E-post: Resend (MVP-B)
- PDF: WeasyPrint
- Monitoring: Sentry
- Domän: Hostinger → Vercel

## Nuvarande fas

Fas: A.1 — Fundament
Senast avslutat: A.1.2 — FastAPI-projekt med config, CORS, health check
Nästa uppgift: A.1.3 — Databas: Supabase-projekt, initial schema (users, organizations, memberships)

## Senaste låsta beslut

- MVP fasindelat: MVP-A (core loop) → MVP-B (meddelanden, rapporter, notifieringar)
- Ingen budgetregistrering i MVP — sponsorns budget är intern
- BankID och UC i fas 2, inte MVP
- En intäktsström i pilot: plattformsavgift vid signerat avtal
- Auth provider abstraction layer byggs i MVP-A för framtida BankID
- Signerings-abstraction: PDF-signering nu, BankID sen
- Verifieringsramverk: 5 binära + 5 kvalitativa kriterier
- Avtalsmall med juridisk partner = blockerande beroende för fas A.5
- GDPR på plats innan första användare

## Saker Claude Code INTE ska göra

- Bygga wallet, escrow, betalningsmotor eller utbetalningslogik
- Bygga budgetregistrering eller budgetreservering
- Använda BankID i MVP-A (fas 2)
- Använda UC/Bolagsdata i MVP (fas 2)
- Använda språk som antyder att CoFund hanterar pengar (wallet, saldo, utbetalning)
- Hårdkoda API-nycklar, lösenord eller secrets i kod
- Skapa databastabeller utan Alembic migration
- Använda any som typ i TypeScript
- Skriva hex-färger direkt i komponenter (använd design tokens)
- Bygga meddelandefunktion, rapportering eller e-postnotifieringar i MVP-A (MVP-B)
- Merga till main utan godkännande
