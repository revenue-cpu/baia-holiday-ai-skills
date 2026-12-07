# CONTEXT.md — Continuità Operativa Baia Holiday AI-Ops & RMS

Riprendi esattamente da questo stato senza ripetere spiegazioni già consolidate.

## 1. Profilo & Ruolo Operativo
- **Azienda:** Baia Holiday (Hospitality / Camping Village & Resort).
- **Portafoglio (17 Strutture Ufficiali):** `RomaCapitol`, `Cavallino`, `Isuledda`, `Gasparina` *(Pilota MVP)*, `Marepineta`, `Poljana`, `SanNicola`, `PiccolaGardiola`, `RomanticaALago`, `Gardasee`, `Capodorso`, `LaTortuga`, `LagunaBlu`, `LaGallura`, `TheGreenParkHotel`, `TheGreenParkApartment`, `MarepinetaApartment`.
- **Ontologia Dominio (Protel PMS):** Usa sempre il termine **Sistemazione** (mai *unità*) e i codici ufficiali (`BLUC`, `BELT`, `PTC`, `PTB`, `PTA`, `SLRW`, `CSTD`, `CCPA`, ecc.).
- **Standard Excel:** Ogni output `.xlsx` deve rispettare `01-SKILLS/excel/0001-baia-holiday-excel-standard.md` (palette settori, font Calibri, niente griglia, audit formule automatico).

## 2. Ambiente Locale & Repository GitHub
- **Percorso Base Windows:** `C:\Users\Ravenue\LAVORO` (utente Windows: `Ravenue`).
- **Strumenti Attivi:** Windows PowerShell, Git (`2.56.1.2` configurato su `revenue-cpu`), Python. *(Claude Code in attesa di approvazione aziendale per licenza Claude Max).*
- **Struttura Cartelle:**
  1. `C:\Users\Ravenue\LAVORO\01-OPERATIONS` → Governance, `roadmap.md`, `roadmap-visual.html`, `context.md`.
  2. `C:\Users\Ravenue\LAVORO\02-BH-AI-WORKSPACE` → Collegato e sincronizzato con `https://github.com/revenue-cpu/baia-holiday-ai-skills.git` (SDK, Skills, Docs, Scripts determinstici; cartelle `05-INPUT-DATA`, `06-OUTPUT-DELIVERABLES`, `07-SANDBOX-LAB` in `.gitignore`).
  3. `C:\Users\Ravenue\LAVORO\03-PROGETTI\001-BH-RMS` → Monorepo SaaS `bh-rms` (destinazione GitHub privata: `https://github.com/revenue-cpu/bh-rms.git`).

## 3. Architettura `001-BH-RMS` (Decoupled 3-Tier SaaS Stack)
- **Frontend (`./frontend/`):** Next.js (App Router), TypeScript, Tailwind CSS, Shadcn/UI → Deploy su **Vercel**.
- **Backend & Workers (`./backend/`):** Python 3.12, FastAPI, Pydantic, OpenPyXL → Deploy su **Railway**.
- **Database & Auth (`./database/`):** PostgreSQL multi-struttura (`property_code`), Auth e RLS → Gestito su **Supabase** (useremo lo **Schema Visualizer** nativo di Supabase per il diagramma relazionale ER).
- **Servizio Condiviso:** `backend/app/modules/excel_exporter` per export `.xlsx` standard BH.
- **Modulo Attivo (`MOD-01` — Competitor Intelligence):** Rate shopping, mappatura tipologie competitor su **Codici Sistemazione Protel**, monitoraggio parity (Direct vs OTA), alert *Sold-Out* (compressione domanda ≥70%) e benchmark tariffari (spread vs mediana).

## 4. Stato Avanzamento & Prossimo Task Immediato
- **Fatto:** Setup completo `02-BH-AI-WORKSPACE` su GitHub; creata struttura cartelle, `README.md`, `CLAUDE.md` e `docs/bh-rms-blueprint.html` in `001-BH-RMS`; creata roadmap in `01-OPERATIONS`.
- **Da fare ora (Next Step):**
  1. Completare il push di `001-BH-RMS` su GitHub (`revenue-cpu/bh-rms`) e creare il progetto su **Supabase**.
  2. Analizzare il file pilota `03-PROGETTI\001-BH-RMS\docs\0001-example-competitors-gasparina.xlsx` (che ti allegherò) per progettare e generare lo script SQL `database/migrations/001_init_competitor_intel.sql` da caricare su Supabase per creare il database e visualizzare lo schema ER.