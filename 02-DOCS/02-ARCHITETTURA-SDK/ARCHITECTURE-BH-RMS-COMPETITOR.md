# ARCHITECTURE.md — BH-RMS | Modulo 01: Competitor Intelligence (MVP)

## 1. Visione e Obiettivo dell'MVP
Il modulo **Competitor Intelligence** è il primo mattone applicativo dell'ecosistema **Baia Holiday RMS**.
- **Strategia di rollout:** Validazione end-to-end su **1 struttura pilota** (es. `Cavallino` o `RomaCapitol`) con un set ristretto di 3–5 competitor diretti, progettando fin dal giorno uno lo schema dati multi-struttura per scalare senza refactoring sulle restanti 16 strutture.
- **Modalità di fruizione:** Web App SaaS interna accessibile via browser dal team Revenue Management, con export Excel nativo conforme allo standard Baia Holiday.

## 2. Stack Tecnologico (SaaS Disaccoppiato a 3 Livelli)
- **Frontend (UI/UX):** Next.js (App Router) + TypeScript + Tailwind CSS + Shadcn/UI + Tremor/Recharts — *Deploy su Vercel* (`main` = Produzione, `dev` = Staging/Preview).
- **Backend API & Worker:** Python 3.12 + FastAPI + Pydantic + Playwright/HTTPX (raccolta tariffe) + OpenPyXL (export Excel) — *Deploy su Railway* (servizio persistente + cron job schedulati).
- **Database & Auth:** PostgreSQL gestito su Supabase (o Railway) con Row-Level Security (RLS) e autenticazione utenti aziendali.

## 3. Architettura Dati Multi-Struttura (PostgreSQL)
Lo schema relazionale è già predisposto per tutte le 17 strutture (`property_code` come chiave primaria/esterna ovunque):

1. `properties`: Anagrafica delle 17 strutture ufficiali Baia Holiday (`property_code`, `name`, `region`, `is_active_pilot`).
2. `room_categories`: Mappatura ontologica tra i **Codici Sistemazione Protel** (`BLUC`, `BELT`, `PTC`, `SLRW`, ecc.) e i cluster commerciali (es. *Mobile Home 2 Camere*, *Piazzola Standard*, *Lodge Tent*).
3. `competitors`: Anagrafica dei competitor associati a ciascuna struttura (`competitor_id`, `property_code`, `competitor_name`, `ota_url`, `booking_engine_url`, `weight_tier`).
4. `competitor_room_mapping`: Tabella di normalizzazione che associa la tipologia camera del competitor al `cluster` / `Codice Sistemazione` equivalente di Baia Holiday (fondamentale per confrontare "mele con mele").
5. `rate_snapshots`: Serie storica delle rilevazioni prezzi (`snapshot_date`, `checkin_date`, `los` [Length of Stay], `occupancy` [es. 2A+2B], `property_code`, `competitor_id`, `mapped_cluster`, `price_eur`, `board_type`, `cancellation_policy`, `availability_status`).
6. `bh_internal_rates`: Tariffe ufficiali Baia Holiday (importate da Protel o inserite via API) per calcolare in tempo reale il **Price Index (ARI / Rate Parity Delta %)**.

## 4. Pipeline Operativa del Modulo (End-to-End)
1. **Scheduler / Trigger Manuale:** Un job schedulato (es. ogni mattina alle 06:00) oppure un pulsante *"Aggiorna Tariffe Ora"* nella UI avvia il worker Python per la struttura pilota su finestre di check-in predefinite (es. +7, +14, +30, +60, +90 giorni, LOS 7 notti in alta stagione / 3 notti in bassa).
2. **Collection & Normalization Engine:** Il collector estrae prezzi, disponibilità e condizioni di cancellazione, normalizza le valute/tasse di soggiorno e salva uno snapshot immutabile su PostgreSQL.
3. **Analytics & Alerting:** Il backend calcola:
   - Posizionamento prezzo BH vs Media Competitor e vs Competitor Leader (`Delta €` e `Delta %`).
   - Rilevamento automatico di **Sold-Out Competitor** (segnale di compressione domanda -> opportunità di rialzo tariffa BH).
   - Rilevamento di **Price Drop anomali** dei competitor (> 10% in 24h).
4. **SaaS Dashboard & Excel Export:**
   - Vista calendario/matrice interattiva con badge semantici (Verde = BH competitivo, Rosso = BH fuori mercato, Grigio = Competitor Sold Out).
   - Pulsante **Esporta Report Excel** che richiama il motore `openpyxl` secondo la skill `baia-holiday-excel-standard` e scarica il file `.xlsx` già formattato.

## 5. Roadmap MVP (Fasi di Sviluppo)
- **Fase 1 (Setup & DB):** Inizializzazione repo `bh-rms`, schema PostgreSQL, seed della struttura pilota e dei 3–5 competitor.
- **Fase 2 (Collector & API):** Primo scraper/connettore funzionante + endpoint FastAPI (`/api/v1/competitors/rates`, `/api/v1/competitors/export-xlsx`).
- **Fase 3 (UI SaaS):** Dashboard Next.js con filtro struttura, selettore data check-in/LOS, tabella comparativa e grafico trend.
- **Fase 4 (Scale-up):** Attivazione progressiva delle altre 16 strutture attivando i relativi record in `properties` e `competitors`.