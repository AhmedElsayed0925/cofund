# CoFund — IMPLEMENTATION PLAN

**Version:** 1.0
**Status:** Aktiv
**Datum:** 2026-04-25

---

## Fas A.1 — Fundament (vecka 1–2)

| # | Uppgift | Prio | Status |
|---|---------|------|--------|
| A.1.1 | Skapa GitHub-repo med monorepo-struktur | P0 | ✅ |
| A.1.2 | Backend: FastAPI-projekt med config, CORS, health check | P0 | ⬜ |
| A.1.3 | Databas: Supabase-projekt, initial schema (users, organizations, memberships) | P0 | ⬜ |
| A.1.4 | Auth: Supabase Auth-integration, JWT-validering, auth provider abstraction | P0 | ⬜ |
| A.1.5 | Frontend: Vite + React + TypeScript + Tailwind, design tokens, grundlayout | P0 | ⬜ |
| A.1.6 | Deploy: Vercel (frontend) + Railway (backend) med miljövariabler | P0 | ⬜ |
| A.1.7 | Sentry: Error tracking i frontend + backend | P1 | ⬜ |
| A.1.8 | Skapa CoFund_minne.md i repo-roten | P0 | ✅ |

## Fas A.2 — RBAC och organisationer (vecka 3–4)

| # | Uppgift | Prio | Status |
|---|---------|------|--------|
| A.2.1 | RBAC-middleware i backend | P0 | ⬜ |
| A.2.2 | RLS-policies i Supabase | P0 | ⬜ |
| A.2.3 | Backend: Organisationsprofiler CRUD | P0 | ⬜ |
| A.2.4 | Backend: Medlemshantering | P1 | ⬜ |
| A.2.5 | Audit log middleware + tabell | P0 | ⬜ |
| A.2.6 | Frontend: Auth-flöde (register, login, session) | P0 | ⬜ |
| A.2.7 | Frontend: Organisationsprofil-sidor | P0 | ⬜ |
| A.2.8 | Frontend: Rollbaserad navigation | P0 | ⬜ |

## Fas A.3 — Ansökan och verifiering (vecka 5–7)

| # | Uppgift | Prio | Status |
|---|---------|------|--------|
| A.3.1 | Backend: Ansökningsmodul (sektionerad, autosave) | P0 | ⬜ |
| A.3.2 | Backend: Dokumentuppladdning (Supabase Storage) | P0 | ⬜ |
| A.3.3 | Backend: Verifieringsramverk (5 binära + 5 kvalitativa) | P0 | ⬜ |
| A.3.4 | Backend: Admin review (godkänn/komplettering/avslå) | P0 | ⬜ |
| A.3.5 | Backend: Statusflöde ansökan | P0 | ⬜ |
| A.3.6 | Backend: RLS-policies ansökan/dokument | P0 | ⬜ |
| A.3.7 | Frontend: Ansökningsformulär | P0 | ⬜ |
| A.3.8 | Frontend: Dokumentuppladdning-komponent | P0 | ⬜ |
| A.3.9 | Frontend: Admin review center | P0 | ⬜ |

## Fas A.4 — Case och intresse (vecka 7–9)

| # | Uppgift | Prio | Status |
|---|---------|------|--------|
| A.4.1 | Backend: Sponsorcase-modul | P0 | ⬜ |
| A.4.2 | Backend: Case-statusflöde | P0 | ⬜ |
| A.4.3 | Backend: Case-katalog endpoint med filtrering | P0 | ⬜ |
| A.4.4 | Backend: Case-detaljsida endpoint | P0 | ⬜ |
| A.4.5 | Backend: Sponsorintresse | P0 | ⬜ |
| A.4.6 | Backend: RLS-policies case/intresse | P0 | ⬜ |
| A.4.7 | Frontend: Case-katalog | P0 | ⬜ |
| A.4.8 | Frontend: Case-detaljsida | P0 | ⬜ |
| A.4.9 | Frontend: Intresseregistrering | P0 | ⬜ |
| A.4.10 | Frontend: SE case-hantering | P0 | ⬜ |

## Fas A.5 — Avtal och signering (vecka 9–12)

| # | Uppgift | Prio | Status |
|---|---------|------|--------|
| A.5.1 | Backend: Avtalsmall-system | P0 | ⬜ |
| A.5.2 | Backend: Avtalsgenerering | P0 | ⬜ |
| A.5.3 | Backend: Avtalsredigering + versionshistorik | P0 | ⬜ |
| A.5.4 | Backend: PDF-generering (WeasyPrint) | P0 | ⬜ |
| A.5.5 | Backend: Signeringsflöde | P0 | ⬜ |
| A.5.6 | Backend: Avtalsstatus | P0 | ⬜ |
| A.5.7 | Backend: Betalningsbekräftelse | P0 | ⬜ |
| A.5.8 | Backend: RLS-policies avtal/signering/betalning | P0 | ⬜ |
| A.5.9 | Frontend: Avtalshubb | P0 | ⬜ |
| A.5.10 | Frontend: Avtalsdetalj | P0 | ⬜ |
| A.5.11 | Frontend: Signeringsvy | P0 | ⬜ |
| A.5.12 | Frontend: Betalningsbekräftelse | P0 | ⬜ |

## Fas A.6 — GDPR och polish (vecka 12–13)

| # | Uppgift | Prio | Status |
|---|---------|------|--------|
| A.6.1 | Privacy policy-sida | P0 | ⬜ |
| A.6.2 | GDPR: Raderingsmöjlighet | P0 | ⬜ |
| A.6.3 | GDPR: Registerförteckning | P0 | ⬜ |
| A.6.4 | Frontend: Empty states | P1 | ⬜ |
| A.6.5 | Frontend: Skeleton loaders | P1 | ⬜ |
| A.6.6 | Frontend: Felhantering | P1 | ⬜ |
| A.6.7 | E2E-test: Core loop | P0 | ⬜ |
| A.6.8 | RBAC-test: Alla roller | P0 | ⬜ |
| A.6.9 | Betalningsbekräftelse-copy kontroll | P0 | ⬜ |

## Fas A.7 — Pilotförberedelse (vecka 14–16)

| # | Uppgift | Prio | Status |
|---|---------|------|--------|
| A.7.1 | Intern pilottest | P0 | ⬜ |
| A.7.2 | Seed data: 10–15 verifierade case | P0 | ⬜ |
| A.7.3 | Avtalsmall inlagd i systemet | P0 | ⬜ |
| A.7.4 | Staging-miljö | P1 | ⬜ |
| A.7.5 | Extern pilot: 3–5 sponsorer + 10–15 SE | P0 | ⬜ |
| A.7.6 | Buggfixar baserat på pilotfeedback | P0 | ⬜ |

## Blockerande beroenden

- Juridisk partner — avtalsmall (blockerar A.5.1)
- Supabase-konto (blockerar A.1.3)
- Vercel-konto (blockerar A.1.6)
- Railway-konto (blockerar A.1.6)
- Sentry-konto (blockerar A.1.7)
