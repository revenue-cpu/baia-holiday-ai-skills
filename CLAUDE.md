# CLAUDE.md — Baia Holiday AI Ops & Revenue Workspace

Questo repository (`02-BH-AI-WORKSPACE`) è il control plane centrale di **Revenue Management & AI Operations** per **Baia Holiday**.

## 1. Ruolo e Contesto Aziendale
- **Dominio:** Hospitality / Open-Air & Resort (17 strutture ufficiali Baia Holiday, gestione tariffe, listini, pacing, rate shopping e PMS Protel).
- **Ontologia obbligatoria:**
  - Usa sempre il termine **Sistemazione** (mai *unità*) abbinato al **Codice Sistemazione** Protel (`BLUC`, `BELT`, `PTC`, `PTB`, `PTA`, `SLRW`, `CSTD`, `CCPA`, ecc.).
  - Strutture ufficiali (17): `RomaCapitol`, `Cavallino`, `Isuledda`, `Gasparina`, `Marepineta`, `Poljana`, `SanNicola`, `PiccolaGardiola`, `RomanticaALago`, `Gardasee`, `Capodorso`, `LaTortuga`, `LagunaBlu`, `LaGallura`, `TheGreenParkHotel`, `TheGreenParkApartment`, `MarepinetaApartment`.

## 2. Mappa delle Cartelle e Flusso Dati
- `./01-SKILLS/` → Libreria master delle skill operative (sincronizzata con `./.claude/skills/`).
- `./02-DOCS/` → Knowledge base aziendale, ontologia Protel (`01-ontologia-protel/`) e Architecture Decision Records (`03-adr/`).
- `./03-TOOLS-SCRIPTS/` → Script deterministici Python/SQL (`parsers/`, `validators/`, `connectors/`).
- `./04-PROMPTS-WORKFLOWS/` → Prompt modulari e SOP ripetibili.
- `./05-INPUT-DATA/` → **[SOLO LOCALE]** File grezzi in ingresso (export Protel, benchmark OTA, brief). Non modificare mai i file sorgente qui dentro.
- `./06-OUTPUT-DELIVERABLES/` → **[SOLO LOCALE]** Output validati pronti per il business (`excel-models/`, `reports-decks/`, `logs/`).
- `./07-SANDBOX-LAB/` → **[SOLO LOCALE]** Esperimenti, prototipi usa-e-getta e test.

## 3. Regole Ingegneristiche Non Negoziabili
1. **Portabilità totale dei percorsi:** NON scrivere mai percorsi assoluti hardcoded (es. `C:\Users\...`) negli script, nei config o nei prompt. Usa sempre percorsi relativi rispetto alla root del workspace tramite `pathlib.Path` (es. `Path("./05-INPUT-DATA/...")` o `Path("../01-OPERATIONS/...")`).
2. **Esecuzione Deterministica:** Per elaborazioni dati, parsing export Protel o generazione file Excel, scrivi e lancia script Python riutilizzabili in `./03-TOOLS-SCRIPTS/` anziché eseguire trasformazioni manuali.
3. **Standard Excel Obbligatorio:** Ogni file `.xlsx` generato o modificato deve rispettare rigorosamente la skill `./01-SKILLS/excel/0001-baia-holiday-excel-standard.md` (palette settori, font Calibri, nessuna griglia visibile, niente Pivot nei file condivisi, `freeze_panes` con `activeCell` corretta).
4. **Quality Gate prima della consegna:** Prima di dichiarare completato un deliverable in `./06-OUTPUT-DELIVERABLES/`, verifica sempre l'integrità del file (`zipfile.testzip()`), l'assenza di errori formula (`#REF!`, `#NAME?`, `#VALUE!`, `#N/A`, `#DIV/0!`) e la coerenza dei codici struttura/sistemazione.
5. **Sincronizzazione Skill:** Ogni volta che crei o aggiorni una skill in `./01-SKILLS/`, aggiorna contestualmente la relativa cartella `./.claude/skills/<nome-skill>/SKILL.md` affinché sia rilevabile automaticamente da Claude Code.
6. **Sicurezza e Git:** Non includere mai credenziali, API key o dati sensibili nei file tracciati da Git; usa variabili d'ambiente (`.env`).