# Context Archive — Sviluppo `05-BH-Min-Stay-2027` (Ecosistema Baia Holiday 2027)

**Data:** 07/12/2026  
**Dominio:** Revenue Management / Operations — Baia Holiday  
**File di riferimento in input:**
- `min_stay_2027.xlsx` (export Protel / Guezzt di partenza con matrici min stay e sotto-tabelle rate)
- `01_BH_Master_Listini_Rates_MinStay_2027.xlsx` (File Master 2027: 17 strutture ufficiali, anagrafica sistemazioni, 27 periodi stagionali)
- `02_BH_Associazioni_Rates_2027.xlsx` (matrice associazioni Rate × Sistemazioni × Struttura 2027)
- `0001-baia-holiday-excel-standard.md` (Standard UX-UI, palette settori, font Calibri, regole `DataValidation` e formule)

**Ultimo deliverable generato:** `05-BH-Min-Stay-2027-v4.xlsx`

---

## 1. Obiettivo del Lavoro
Creare il workbook operativo **`05-BH-Min-Stay-2027.xlsx`** allineato all'ecosistema 2027 Baia Holiday per gestire:
1. La panoramica matriciale dei **Minimum Stay** per tutte le **17 strutture ufficiali**, suddivise per **Settore**, **Codice Sistemazione** (ontologia Protel), **Tipologia Sistemazione** e **Periodi 2027**.
2. Il dettaglio verticale filtrabile per caricamento e verifica su **Protel** e **Guezzt** (GRM/CRM).
3. La normalizzazione delle tabelle inferiori dell'export in un registro relazionale (**Base Rate**, **Rate Derivata**, stato **Attiva / Chiusa**, allineamento **Guezzt**) incrociato con `02_BH_Associazioni_Rates_2027.xlsx`, predisponendo due colonne per successiva revisione con il Manager (**Supplemento** e **Tariffa di Gruppo**).

---

## 2. Evoluzione delle Versioni & Interventi Effettuati

### v1 (`05-BH-Min-Stay-2027.xlsx`)
- Impostazione architettura standard a 6 fogli:
  1. `Regole_e_Legenda_MinStay`
  2. `Matrice_MinStay_2027`
  3. `Dettaglio_Periodi_Sistemazioni`
  4. `Mappatura_BaseRate_Derivate`
  5. `Riepilogo_MinStay`
  6. `_Liste_Validazione` (foglio nascosto)

### v2 (`05-BH-Min-Stay-2027-v2.xlsx`)
- **Fix `DataValidation`:** sostituiti i riferimenti diretti cross-foglio con **Named Ranges** (`Lista_Strutture`, `Lista_Codici_Sist`, `Lista_Base_Rates`) e liste inline compatibili con Excel su tutte le colonne categoriche.
- **Fix colonne vuote su `Matrice_MinStay_2027`:** allineato l'AutoFilter e posizionata la colonna `Note Date / Eccezioni Struttura` direttamente adiacente all'ultimo periodo, eliminando le colonne vuote intermedie.
- **Formattazione uniforme:** rimossa la formattazione condizionale multicolore dai valori numerici della matrice; tutti i valori di Min Stay ora usano colore testo uniforme `#1E293B`.
- **Guida operativa ampliata:** arricchito il primo tab con la spiegazione pratica dell'uso di ciascun foglio.
- **Fix Cruscotto:** risolto il conteggio delle Rate Derivate Attive vs Chiuse in `Riepilogo_MinStay`.

### v3 (`05-BH-Min-Stay-2027-v3.xlsx`)
- **Allineamento completo ai 27 periodi del File Master 2027 (`P01`–`P27`):**
  - La scansione stagionale parte dall'apertura di **RomaCapitol (`08/03/2027`)**, prosegue con le aperture del **25/03/2027** e del **23/04/2027**, fino alla chiusura generale del **01/11/2027** (gestendo anche le chiusure anticipate al `11/10/2027` e `18/10/2027`).
  - I periodi antecedenti all'apertura della singola struttura sono marcati `CHIUSO` in matrice ed esclusi dal calcolo delle medie.
- **Gestione eccezione Gennaio (`RomaCapitol`):**
  - Chiarito che la finestra `08/01/2027 – 18/01/2027` (Min Stay `1` notte su `PTB`, `PTC`, `PTA`, ecc.) presente nell'export originale corrisponde a un'apertura straordinaria di due settimane per un evento non ricorrente.
  - Isolata in `Dettaglio_Periodi_Sistemazioni` con codice `P00-EVENTO` ed etichetta **`Evento Straordinario Gennaio (Non Ricorrente)`**, esclusa dal calcolo del Min Stay Medio stagionale nel cruscotto.

### v4 (`05-BH-Min-Stay-2027-v4.xlsx` — Versione Corrente)
- **Audit e riallineamento completo di `Mappatura_BaseRate_Derivate` con `02_BH_Associazioni_Rates_2027.xlsx`:**
  - Sostituiti i vecchi codici Protel dell'export (`BAIA-V`, `B-BAIA-V-PP05`, ecc.) e rimosse le rate dismesse/interne (`ACSI-GRUPPI`, `ADAC-NEW`, `PRESSHARENOC-*`, `WEBERROR`), allineando il registro ai **24 codici tariffari ufficiali 2027** (`BH-V`, `BH-V-05`, `BH-V-08`, `BH-V-HH`, `BH-V-FULL`, `BH-V-FULL-05`, `BH-V-FULL-08`, `BH-VFULLBEA`, `BH-VFULLBEA-05`, `BH-VFULLBEA-08`, `BH-R`, `BH-R-FULL`, `BH-R-FULL-05`, `BH-R-FULL-08`, `BH-C`, `BH-C-05`, `BH-C-08`, `BH-C-CONV`, `BH-A`, `BH-H`, `TO`, `TO-OTA`, `TO-GRUPPI`, `WALKIN`).
  - Corretto stato **Attiva / Chiusa** per struttura:
    - `BH-VFULLBEA` (`-05` / `-08`): attiva solo sulle **6 strutture** abilitate (`Cavallino`, `Isuledda`, `Poljana`, `Capodorso`, `LaTortuga`, `LagunaBlu`), chiusa sulle altre 11.
    - `BH-V` (`-05` / `-08`) su `RomanticaALago`: impostata su `Chiusa` (attiva solo `BH-V-FULL`).
    - `TO-GRUPPI`: attiva sulle **11 strutture** abilitate e chiusa sulle restanti 6 (`PiccolaGardiola`, `RomanticaALago`, `Gardasee`, `LaGallura`, `TheGreenParkApartment`, `MarepinetaApartment`).
    - `BH-V-HH`: impostata su `Chiusa` su tutte le strutture.
  - Valorizzata la colonna `Codici Sistemazione Target` con l'elenco puntuale dei codici associati (`X`) per ogni combinazione `Struttura × Rate`.
  - Aggiornati i totali nel tab `Riepilogo_MinStay` (**252 Rate Attive** e **156 Rate Chiuse** su 408 record totali `17 × 24`).

---

## 3. Regole & Convenzioni Consolidate
- **Ontologia Protel:** usare sempre il termine *Sistemazione* (mai *unità*) abbinato al *Codice Sistemazione* (`PTB`, `PTC`, `PTA`, `BLUC`, `BELT`, `SLRW`, `CSTD`, ecc.).
- **Terminologia Rate / CRM:**
  - *Tariffa base* (export) $\rightarrow$ **Base Rate**
  - *Testo* (export) $\rightarrow$ **Rate Derivata**
  - **Guezzt** $\rightarrow$ sistema GRM / CRM di riferimento.
- **Colonne in sospeso (da non sovrascrivere senza input utente):**
  - `Supplemento [REVISIONE MANAGER]` e `Tariffa di Gruppo [REVISIONE MANAGER]` nel foglio `Mappatura_BaseRate_Derivate` (attualmente impostate su `DA DEFINIRE (Rev. Manager)`).

---

## 4. Prossimi Passi (Per riprendere nella nuova chat)
1. **Revisione Manager su `Mappatura_BaseRate_Derivate`:** definire e popolare le regole per le colonne **Supplemento** e **Tariffa di Gruppo** una volta confrontate con il Manager.
2. **Verifica scostamenti Master vs Export:** analizzare le eventuali differenze puntuali segnalate nella colonna `Note Stagione / Eccezioni Struttura` di `Matrice_MinStay_2027` (es. *Cavallino* `29.05–11.06` a 3 notti su Master vs 2 notti su export) per allineare definitivamente Protel e Guezzt.
3. **Checklist operativa su `Dettaglio_Periodi_Sistemazioni`:** aggiornare la colonna `Allineamento Guezzt` man mano che i vincoli di soggiorno minimo vengono caricati/verificati sul GRM/CRM.