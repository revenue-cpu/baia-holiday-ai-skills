---
name: baia-holiday-excel-standard
title: Baia Holiday Excel UX-UI & Data Standard
category: excel-rms
version: 1.0
owner: revenue-cpu
description: Crea, ristruttura e standardizza i file Excel operativi e RMS di Baia Holiday (listini, associazioni rate, log modifiche, log issue, min stay management,  database sistemazioni e reportistica). Usa questa skill ogni volta che l'utente chiede di creare un nuovo foglio Excel aziendale, pulire o allineare un export Protel/OTA/JV al File Master, o aggiornare i file dell'ecosistema 2027.
---

# Baia Holiday Excel UX-UI & Data Standard

Standard operativo per generare e modificare workbook `.xlsx` aziendali Baia Holiday pienamente allineati per grafica, struttura dei fogli, ontologia Protel e formule dinamiche.

## 1. Architettura Standard dei Fogli

1. **Tab 1 (`Regole_e_Legenda_<Dominio>`):** guida operativa con regole di compilazione, spiegazione delle formule chiave e legenda colori settori/stati. Non applicare `freeze_panes` su questo foglio.
2. **Tab 2+ (Fogli Operativi / Matrici / Registri):** colonne anagrafiche bloccate a sinistra (`Struttura`, `Settore`, `Codice Sistemazione`, `Tipologia Sistemazione`), `AutoFilter` sulla riga intestazioni, `DataValidation` su tutte le colonne categoriche e righe predisposte con formule.
3. **Ultimo Tab (`Riepilogo_<Dominio>`):** cruscotto dinamico basato su `COUNTIFS`, `SUMIFS` e `AVERAGEIFS` affiancato da grafici nativi `openpyxl.chart`. Evita le Tabelle Pivot nei file condivisi.
4. **Foglio Nascosto (`_Liste_Validazione`):** se gli elenchi dei menu a tendina superano i 255 caratteri, inseriscili in un foglio `hidden` dedicato anziché nel foglio guida.

## 2. Design System & UX-UI

- **Griglia e Bordi:** imposta `showGridLines = False` su tutti i fogli e applica bordi sottili bianchi (`#FFFFFF`) su tutte le celle tabellari.
- **Tipografia (`Calibri`):**
  - Titolo (`Riga 1`): `13.5 pt` Bold `#1E3A5F` (oppure `12 pt` Bold `#FFFFFF` su banner `#1E3A5F`).
  - Sottotitolo (`Riga 2`): `9.5 pt` Italic `#475569`.
  - Banner Sezione: `10.5 pt` Bold `#1E3A5F` su `#D7E3F0`.
  - Intestazioni Tabella: `9–9.5 pt` Bold `#FFFFFF` su `#1E3A5F` (primarie) e `#335C81` (secondarie/calcolate).
  - Dati: `9–9.5 pt` `#1E293B`, righe alternate `#F6F8FA` e `#EDF1F5`.
- **Palette Settori e Categorie (statica + Formattazione Condizionale su `$Settore`):**
  - `VILLAGGIO`: sfondo `#B4D9C3`, testo `#103322`
  - `RESORT`: sfondo `#DAEBE0`, testo `#1E293B`
  - `CAMPING`: sfondo `#B4D2E4`, testo `#1E293B`
  - `APPARTAMENTI`: sfondo `#EFE2CE`, testo `#1E293B`
  - `HOTEL`: sfondo `#E2DFEE`, testo `#1E293B`
  - `SUNLODGE`: sfondo `#F6DEC4`, testo `#4A2511`
  - `VXP`: sfondo `#D5ECE7`, testo `#16423C`
  - `SERVIZI`: sfondo `#DCE6F5`, testo `#1E3A5F`
  - `STAFF`: sfondo `#F7F0CE`, testo `#4A3F11`
  - `SISTEMA`: sfondo `#F2E0E6`, testo `#4A1D2F`
- **Badge Semantici & Formati Numerici:**
  - Positivo (`X`, `SI`, delta `> 0`): sfondo `#D4EDDA`, testo `#14532D`.
  - Negativo (`NO`, delta `< 0`): sfondo `#F9D6D5`, testo `#7F1D1D`.
  - Neutro (`-`): sfondo `#F4F6F9`, testo `#94A3B8`.
  - Prezzi: `#,##0.00` | Delta €: `+#,##0.00;-#,##0.00;0.00` | Percentuali: `0.0%` | Interi: `#,##0` | Date: `dd/mm/yyyy`.

## 3. Regole Dati e Ontologia Protel

- Usa sempre il termine **Sistemazione** (mai *unità*) abbinato al **Codice Sistemazione** Protel (`BLUC`, `BELT`, `PTC`, `PTB`, `PTA`, `SLRW`, `CSTD`, `CCPA`, ecc.).
- Mantieni allineate le 17 strutture ufficiali (`RomaCapitol`, `Cavallino`, `Isuledda`, `Gasparina`, `Marepineta`, `Poljana`, `SanNicola`, `PiccolaGardiola`, `RomanticaALago`, `Gardasee`, `Capodorso`, `LaTortuga`, `LagunaBlu`, `LaGallura`, `TheGreenParkHotel`, `TheGreenParkApartment`, `MarepinetaApartment`).
- Nei grafici a barre impilate usa Verde (`#2E7D52`) per le voci attive e Rosso (`#C0392B`) per quelle non attive.

## 4. Gotchas & Quality Gate

- **Evita la duplicazione delle intestazioni bloccate:** quando imposti `freeze_panes` (es. `E4` o `A2`), imposta sempre `ws.views.sheetView[0].selection` con `activeCell` uguale alla cella di sblocco (es. `E4` o `A2`), mai su `A1`.
- **Validazione finale:** prima di restituire il file, verifica via Python `zipfile.testzip()`, assenza di errori formula (`#REF!`, `#NAME?`, `#VALUE!`, `#N/A`, `#DIV/0!`) e coerenza delle `DataValidation`.[cite: 1, 2]
