# CONTEXT.md — Continuità Operativa Baia Holiday AI-Ops & RMS (Sessione 000002)

Riprendi esattamente da questo stato senza ripetere spiegazioni già consolidate.

## 1. Profilo & Dominio Operativo
- **Azienda:** Baia Holiday (Hospitality / Camping Village & Resort — architettura Multi-Property su 17 strutture ufficiali).
- **Pilota MVP:** `Gasparina` (`MOD-01` — Competitor Intelligence, scalabile su tutte le proprietà via `property_code`).
- **Ontologia Protel PMS:** Usa sempre il termine **Sistemazione** (mai *unità*) e i codici ufficiali (`PTC`, `PTB`, `PTA`, `PTAA`, `PTAAP`, `PTAAS`, `BPAN`, `BPRE`, `BWIN`, `BREXP`, `B4ALP`, `BNEX`, `BREVP`, `BELTP`, `CGSP1`, `SLKAT`, `SLBAB`, `SLSAB`).
- **Semantica Rate BH:** `BH-V-05` e `BH-V-08` includono l'Aria Condizionata (`includes_ac = TRUE`), ma escludono biancheria e servizi accessori completi inclusi invece in `BH-V-FULL`.
- **Standard Excel:** Ogni output `.xlsx` deve rispettare `01-SKILLS/excel/0001-baia-holiday-excel-standard.md` (palette settori, font Calibri, niente griglia, audit formule automatico).

## 2. Ambiente Locale & Repository GitHub
- **Percorso Base Windows:** `C:\Users\Ravenue\LAVORO` (utente Windows: `Ravenue`).
- **Strumenti Attivi:** Windows PowerShell, Git (`2.56.1.2` su `revenue-cpu`), Python 3.12. *(Claude Code in attesa di approvazione aziendale per licenza Claude Max).*
- **Cartelle Attive:**
  1. `C:\Users\Ravenue\LAVORO\01-OPERATIONS` → `ACTIVE-CONTEXT.md` e `CONTEXT-ARCHIVE\` (`01-GOVERNANCE-ROADMAP`, `02-BH-RMS-SAAS`, `03-AI-WORKSPACE-SKILLS`, `04-REVENUE-ANALYTICS-EXCEL`).
  2. `C:\Users\Ravenue\LAVORO\02-BH-AI-WORKSPACE` → Sincronizzato con `https://github.com/revenue-cpu/baia-holiday-ai-skills.git`.
  3. `C:\Users\Ravenue\LAVORO\03-PROGETTI\001-BH-RMS` → Monorepo SaaS `bh-rms` sincronizzato con `https://github.com/revenue-cpu/bh-rms.git` (ultimo commit: `eeee085`), contenente anche `roadmap.md` e `docs/roadmap-visual.html`.

## 3. Riepilogo Dettagliato Lavoro Svolto (Lunedì 07/12/2026)
1. **Allineamento Roadmap & Gantt:** Riallineata la roadmap al `README.md` del progetto (`MOD-01` → `MOD-05`) e aggiornata `roadmap-visual.html` (Dark Dev UI con vista Gantt stile Asana, KPI e toggle Light/Dark).
2. **Analisi Dati Reali 2027:** Ispezionati `0001-example-competitors-gasparina.xlsx`, `01_BH_Master_Listini_Rates_MinStay_2027.xlsx` e `04_BH_Database_Sistemazioni_Ordinamento_2027.xlsx` (rilevate 5.585 piazzole complessive nel gruppo, 18 sistemazioni prenotabili su `Gasparina`, logica vetrina `ENTRY_LEVEL` / `MID_RANGE` / `TOP_LEVEL`).
3. **Database PostgreSQL su Supabase (`BH-RMS`):**
   - Creato il progetto `BH-RMS` su Supabase.
   - Eseguito `database/migrations/001_init_competitor_intel.sql`: create 10 tabelle (`bh_properties`, `bh_rate_plans`, `bh_accommodations`, `pax_combinations`, `los_profiles`, `competitors`, `competitor_unit_mappings`, `rate_snapshots`, `competitor_daily_metrics`, `competitor_discovery_queue`), la vista analitica `v_mod01_benchmark_summary` (mediana mercato e alert compressione Sold-Out $\ge 70\%$) e le policy RLS.
   - Eseguito `database/seeds/001_seed_gasparina_mvp.sql`: caricate le 17 proprietà (raggio ibrido `40 km` Garda, `60 km` Sardegna), i rate plan (`BH-V-05`, `BH-V-08`, `BH-V-FULL`, `BH-C`, `BH-A`, `BH-R-FULL`), le 9 combinazioni PAX con età bambini ibride (`{5}`, `{5,10}`), i 3 profili LOS (`WEEKEND_2N`, `SHORT_3N`, `WEEKLY_7N`), le 18 sistemazioni ufficiali di `Gasparina` e gli 8 competitor locali con spese extra.
   - Pushato il diagramma ER Mermaid in `docs/er-diagram-mod01.mmd`.
4. **Scaffolding Backend Python (`commit eeee085`):** Creati e pushati su GitHub `backend/requirements.txt`, `backend/.env.example`, `backend/app/core/config.py`, `backend/app/core/ontology.py`, `backend/app/modules/competitor_intel/normalizer.py` e `backend/app/main.py` (non ancora studiati/testati in locale).

## 4. Prossimi Step Immediati (Mercoledì 09/12/2026)
1. **Review & Studio Scheletro Python:** Rivedere insieme i file creati in `03-PROGETTI\001-BH-RMS\backend\` (`config.py`, `ontology.py`, `normalizer.py`, `main.py`) per verificare che tutta la logica di dominio sia chiara e completa.
2. **Setup Ambiente Python & Connessione Supabase:** Creare `backend\.venv`, installare le dipendenze (`pip install -r requirements.txt`), creare `backend\.env` con `SUPABASE_URL` e `SUPABASE_SERVICE_ROLE_KEY`, e avviare `uvicorn app.main:app --reload` per testare `/health`.
3. **Importer Listini `Gasparina` 2027:** Implementare il parser del foglio `Gasparina` da `01_BH_Master_Listini_Rates_MinStay_2027.xlsx` per avere le tariffe di riferimento BH pronte per il calcolo dello spread competitor.