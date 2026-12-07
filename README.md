# Baia Holiday — AI Operations & Revenue Workspace (`02-BH-AI-WORKSPACE`)

Control Plane centralizzato per **Revenue Management**, **AI Engineering** e **Agentic Operations** di **Baia Holiday**.

Questo repository funge da **SDK operativo e Knowledge Layer**: contiene le competenze (Skills), l'ontologia di dominio (17 strutture e PMS Protel), gli strumenti deterministici (Python/SQL) e i workflow agentici utilizzati per governare l'operativitÀ quotidiana e lo sviluppo dei software aziendali (es. `BH-RMS`).

---

## 1. Principi Architetturali
1. **Separazione netta tra Code/Context e Data/State:** le directory da `01` a `04` sono versionate su GitHub; le directory da `05` a `07` (`INPUT`, `OUTPUT`, `SANDBOX`) sono strettamente locali ed escluse tramite `.gitignore`.
2. **Disaccoppiamento tra SDK e Prodotti Software:** le applicazioni di produzione (es. `001-BH-RMS`) risiedono in repository dedicati sotto `../03-PROGETTI/` per pipeline CI/CD indipendenti (Railway / Vercel).
3. **Esecuzione Deterministica:** gli agenti AI generano ed eseguono script Python validati in `03-TOOLS-SCRIPTS/`, applicando i Quality Gate prima di rilasciare qualsiasi deliverable.
4. **Portabilità Totale:** uso esclusivo di percorsi relativi (`pathlib.Path`) per garantire l'esecuzione identica su workstation locale, rete aziendale o cloud.

---

## 2. Topologia del Workspace
- `CLAUDE.md` - Costituzione operativa e regole globali per gli agenti AI
- `.claude/skills/` - Mirror sincronizzato delle skill per auto-discovery
- `01-SKILLS/` - [GIT] Libreria master delle competenze operative (Standard Excel, Pricing, QA)
- `02-DOCS/` - [GIT] Knowledge Base aziendale, ontologia 17 strutture/Protel e ADR
- `03-TOOLS-SCRIPTS/` - [GIT] Arsenale deterministico Python/SQL (parsers, validators, connectors)
- `04-PROMPTS-WORKFLOWS/` - [GIT] SOP ripetibili e orchestrazione sub-agenti
- `05-INPUT-DATA/` - [SOLO LOCALE] Dati grezzi in ingresso (export Protel, benchmark OTA)
- `06-OUTPUT-DELIVERABLES/` - [SOLO LOCALE] Output validati pronti per il business
- `07-SANDBOX-LAB/` - [SOLO LOCALE] Area test e sperimentazione

---

## 3. Perimetro Aziendale (17 Struture Ufficiali)
`RomaCapitol` µ `Cavallino` µ `Isuledda` · `Gasparina` · `Marepineta` µ `Poljana` · `SanNicola` · `PiccolaGardiola` · `RomanticaALAGo` µ `Gardasee` · `Capodorso` · `LaTortuga` · `LagunaBlu` · `LaGallura` · `TheGreenParkHotel` · `TheGreenParkApartment` · `MarepinetaApartment`
