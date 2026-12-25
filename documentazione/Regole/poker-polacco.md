# Regolamento — Poker Polacco (Versione di Dubito)

## 1. Panoramica e obiettivo
Il **Poker Polacco** è un gioco di bluff, probabilità e deduzione a informazione incompleta ispirato alla meccanica del *Dubito* (e del gioco di dadi *Perudo*), adattata alle combinazioni del poker.

A differenza del Texas Hold'em e del Five-Card Draw, nel Poker Polacco **non esistono fiches né puntate** e i giocatori non competono confrontando le proprie mani individuali. Invece, ogni giocatore dichiara a turno una combinazione di poker che ritiene realizzabile usando **tutte le carte attualmente in mano a tutti i giocatori del tavolo messe insieme**.

- **Obiettivo**: evitare di sbagliare le dichiarazioni e le chiamate di *"Dubito"* per rimanere con il minor numero di carte possibile ed essere l'**ultimo giocatore rimasto in partita**.
- **Eliminazione**: ogni volta che un giocatore perde una verifica riceve **+1 carta** a partire dal round successivo. Al raggiungimento del **limite di eliminazione** (default: **6 carte**, cioè si gioca fino a 5 carte in mano e la 6ª elimina il giocatore; configurabile fino a 7 o 8), il giocatore è eliminato.

---

## 2. Configurazione della partita

- **Mazzo**: **52 carte francesi standard** (dal `2` all'`A`, senza Jolly), rimescolato integralmente all'inizio di ogni round.
- **Giocatori**: da **2** a **8** giocatori (consigliato: **4 – 6 giocatori**).
- **Carte iniziali**: ogni giocatore inizia la partita con **1 carta coperta**.
- **Limite di eliminazione (default)**: **6 carte** (configurabile in lobby: `5`, `6`, `7` o `8`).
  - *Vincolo matematico del mazzo*: il numero massimo di carte distribuibili contemporaneamente è `52`. Con un limite di eliminazione `L`, ogni giocatore attivo può avere al massimo `L - 1` carte in mano, quindi l'app garantisce `N_giocatori × (L - 1) ≤ 52` (es. con `L = 7`, fino a 8 giocatori: `8 × 6 = 48 ≤ 52`).

---

## 3. Svolgimento di un round

### Fase 1 — Distribuzione
1. Tutte le 52 carte vengono raccolte e mescolate.
2. Ogni giocatore ancora in partita riceve segretamente il proprio numero attuale di carte (nel 1º round: `1` carta a testa).
3. Il numero di carte possedute da ciascun giocatore e il **totale delle carte in gioco al tavolo** sono sempre informazioni **pubbliche**.

### Fase 2 — Chi inizia il round
- **1º round**: il primo giocatore a parlare viene estratto casualmente.
- **Round successivi**: inizia il giocatore che ha **perso la verifica del round precedente** (colui che ha ricevuto la penalità `+1` carta). Se quel giocatore è stato eliminato, inizia il **primo giocatore attivo seduto alla sua sinistra** (in senso orario).

### Fase 3 — Turno di dichiarazione o "Dubito"
L'azione procede in **senso orario**:
- Il **primo giocatore del round** deve obbligatoriamente enunciare una **Dichiarazione** valida (non può chiamare *"Dubito"*).
- Ogni giocatore successivo sceglie una delle due azioni:
  1. **Rilanciare (Nuova Dichiarazione)**: annunciare una combinazione di poker **strettamente superiore** alla dichiarazione del giocatore precedente.
  2. **Dubito**: contestare la dichiarazione del giocatore immediatamente precedente, interrompendo il giro di dichiarazioni e avviando la verifica.

> **Dichiarazione massima**: se un giocatore dichiara la combinazione più alta possibile nella gerarchia attiva (es. *Scala Reale di Picche*, oppure *Poker d'Assi* nella modalità senza semi), il giocatore successivo è **obbligato a chiamare "Dubito"**.

### Fase 4 — Verifica ("Dubito") e Penalità
Quando un giocatore chiama **"Dubito"**:
1. **Tutti i giocatori scoprono le proprie carte** al centro del tavolo, formando un unico insieme (**pool globale** di tutte le carte distribuite in quel round).
2. Il sistema verifica se la **combinazione esatta dichiarata** dall'ultimo dichiarante è formabile selezionando carte distinte dal pool globale (indipendentemente da chi le possedeva).
3. **Regole di validità della verifica**:
   - La dichiarazione è **VERA** se nel pool sono presenti almeno le carte necessarie a comporre esattamente quanto annunciato.
   - La presenza di carte extra o di un punto superiore dello stesso tipo **non invalida** la dichiarazione (es. se viene dichiarata *"Coppia di 8"* e nel pool ci sono tre `8`, la dichiarazione è **VERA**).
   - L'ordine dei valori nel **Full** è vincolante: *"Full di K e 5"* richiede almeno tre `K` e due `5`; avere tre `5` e due `K` rende la dichiarazione **FALSA**.
   - Una **Doppia Coppia** richiede sempre due valori distinti (`r1 ≠ r2`); un Poker dello stesso valore non soddisfa una Doppia Coppia che richieda un secondo valore assente.
4. **Assegnazione della penalità**:
   - Se la dichiarazione è **VERA** → perde chi ha chiamato **"Dubito"** (`+1` carta dal round successivo).
   - Se la dichiarazione è **FALSA** → perde chi ha fatto la **dichiarazione** (`+1` carta dal round successivo).
5. Se il giocatore penalizzato raggiunge il **limite di eliminazione `L`**, viene eliminato immediatamente.
6. Se restano almeno 2 giocatori in gara, inizia un nuovo round. Se resta 1 solo giocatore, è proclamato **Vincitore**.

---

## 4. Gerarchia e formato delle dichiarazioni

Nel Poker Polacco ogni dichiarazione deve specificare esattamente i valori (e il seme, solo per le combinazioni basate sul seme) necessari a verificarla senza ambiguità. Non si dichiarano mai carte *kicker* spaiate.

### Gerarchia standard (Default — Mazzo 52 carte completo)
Dalla dichiarazione più bassa (**1**) alla più alta (**10**):

| Grado | Combinazione | Formato della dichiarazione | Requisito nel pool globale | Criterio di ordinamento a parità di grado |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **Carta Alta** | `Carta Alta [X]` (es. *Carta Alta K*) | Almeno 1 carta di valore `X` | `2 < 3 < ... < K < A` |
| **2** | **Coppia** | `Coppia di [X]` (es. *Coppia di 7*) | Almeno 2 carte di valore `X` | `2 < 3 < ... < K < A` |
| **3** | **Doppia Coppia** | `Doppia Coppia di [X] e [Y]` con `X > Y` | Almeno 2 carte di `X` e 2 carte di `Y` | Prima `X`, a parità `Y` (es. `9-4 < 9-5 < 10-2`) |
| **4** | **Tris** | `Tris di [X]` (es. *Tris di Q*) | Almeno 3 carte di valore `X` | `2 < 3 < ... < K < A` |
| **5** | **Scala** | `Scala al [X]` con `X ∈ {5..A}` (es. *Scala al 9* = `5-6-7-8-9`) | Almeno 1 carta per ciascuno dei 5 valori consecutivi (qualsiasi seme) | Valore della carta più alta (`5 < 6 < ... < A`) |
| **6** | **Colore** | `Colore di [Seme] al [X]` con `X ∈ {7..A}` | Almeno 5 carte di `[Seme]` di cui almeno una è `X` (e `X` è la carta alta dichiarata; almeno 4 altre carte di `[Seme]` più basse di `X`) | Prima `X`, a parità ordine semi `♣ < ♦ < ♥ < ♠` |
| **7** | **Full** | `Full di [X] e [Y]` con `X ≠ Y` | Almeno 3 carte di `X` e 2 carte di `Y` | Prima `X` (Tris), a parità `Y` (Coppia) (es. `7-A < 8-2`) |
| **8** | **Poker** | `Poker di [X]` (es. *Poker di 10*) | Tutte e 4 le carte di valore `X` | `2 < 3 < ... < K < A` |
| **9** | **Scala Colore** | `Scala Colore di [Seme] al [X]` con `X ∈ {5..K}` | Le 5 carte consecutive fino a `X` tutte dello stesso `[Seme]` | Prima `X`, a parità ordine semi `♣ < ♦ < ♥ < ♠` |
| **10** | **Scala Reale** | `Scala Reale di [Seme]` (`10-J-Q-K-A`) | `10, J, Q, K, A` tutte dello stesso `[Seme]` | Ordine semi `♣ < ♦ < ♥ < ♠` |

> **Nota sul Colore**: per mantenere la verifica trasparente e intuitiva, *"Colore di Picche al Re"* è vero se nel pool esistono il `K♠` e almeno altre 4 carte di Picche di valore inferiore al `K` (non importa se esistono anche `A♠`, poiché un `K♠` + 4 Picche inferiori formano comunque un Colore al Re). In alternativa, nelle opzioni dell'app è possibile abilitare il **Colore semplificato** (*"Colore di Picche"* = almeno 5 carte qualsiasi di Picche, ordinato solo per seme `♣ < ♦ < ♥ < ♠`), oppure disattivare del tutto il Colore (vedi varianti sotto).

### Preset alternativi configurabili in lobby
Poiché il Poker Polacco ha tradizioni locali diverse, l'app può offrire due preset molto diffusi:
1. **Modalità Classica Italiana (Senza Colore)**:
   - Il **Colore** viene rimosso dalla gerarchia (i semi si dichiarano solo per la Scala Colore / Scala Reale, oppure si arriva fino al Poker).
   - Opzione **Scala < Doppia Coppia**: in alcuni gruppi italiani la Scala precede la Doppia Coppia (`Carta Alta < Coppia < Scala < Doppia Coppia < Tris < Full < Poker < Scala Colore < Scala Reale`), perché con molte carte al tavolo è più facile trovare 5 carte consecutive qualsiasi che due coppie specifiche dichiarate.
2. **Modalità Senza Semi (Solo Valori)**:
   - Include soltanto: `Carta Alta < Coppia < Doppia Coppia < Tris < Scala < Full < Poker`.
   - Dichiarazione massima: `Poker d'Assi`.

---

## 5. Esempio completo di round (4 giocatori)

Supponiamo una partita a 4 giocatori (Anna, Bruno, Carla, Davide) con limite di eliminazione a **6 carte**.
Siamo al 4º round e la situazione delle carte in mano è:
- **Anna**: 2 carte (`K♠`, `5♦`)
- **Bruno**: 3 carte (`5♥`, `9♣`, `2♠`)
- **Carla**: 2 carte (`K♦`, `7♥`)
- **Davide**: 2 carte (`7♠`, `J♣`)
- **Totale carte sul tavolo**: `9` carte.

Inizia **Anna** (ha perso il round precedente):
1. **Anna** dichiara: **`Carta Alta K`** *(ha un `K` in mano, dichiarazione molto sicura per aprire e dare un segnale al tavolo)*.
2. **Bruno** dichiara: **`Coppia di 5`** *(ha un `5` e scommette che tra le altre 6 carte ce ne sia almeno un altro)*.
3. **Carla** dichiara: **`Doppia Coppia di K e 5`** *(ha un `K`, si fida che Anna abbia l'altro `K` e che Bruno abbia il `5`)*.
4. **Davide** dichiara: **`Doppia Coppia di K e 7`** *(ha un `7` e spera che ci sia un altro `7` al tavolo, rilanciando strettamente rispetto a `K e 5`)*.
5. **Anna** dichiara: **`Full di K e 5`** *(bluff aggressivo: ha `K` e `5`, spera in un terzo `K` oltre a quello intuito da Carla)*.
6. **Bruno** chiama: **`Dubito!`**

**Verifica sul pool globale (9 carte)**:
`K♠, K♦, J♣, 9♣, 7♥, 7♠, 5♦, 5♥, 2♠`
- Ci sono solo **due `K`** (non tre) e **due `5`**.
- Il **`Full di K e 5`** **NON esiste** (dichiarazione **FALSA**).
- **Esito**: **Anna** perde la verifica e nel round successivo giocherà con **3 carte**. Sarà ancora Anna ad aprire le dichiarazioni del round successivo.

---

## 6. Casi limite e regole dell'app

- **Dichiarazione impossibile dato il numero di carte al tavolo**: è comunque **consentito** dichiarare combinazioni che richiedono più carte di quelle presenti al tavolo (es. dichiarare un *Full* quando sul tavolo ci sono solo 4 carte totali). È un bluff estremo: se l'avversario non se ne accorge e rilancia, il gioco prosegue; se chiama *"Dubito"*, la dichiarazione risulta ovviamente falsa.
- **Timeout / Disconnessione**: allo scadere del timer del turno:
  - Se il giocatore è il **primo del round**, il sistema dichiara automaticamente **`Carta Alta 2`** (dichiarazione minima).
  - Se esiste già una dichiarazione precedente, il sistema esegue automaticamente **`Dubito`** (evitando di bloccare il tavolo).
- **Modalità Heads-Up (ultimi 2 giocatori)**: il gioco continua normalmente finché uno dei due raggiunge il limite `L`. Chi perde il round inizia sempre il round successivo.

---

## 7. Parametri configurabili nell'app

| Parametro | Valore Default | Opzioni configurabili |
| :--- | :---: | :--- |
| Mazzo | 52 carte | — (standard 52 carte) |
| Giocatori | 2 – 8 | — |
| Carte iniziali | 1 | 1 – 2 |
| Limite di eliminazione (`L`) | 6 carte (gioco fino a 5) | 5 / 6 / 7 / 8 carte |
| Preset gerarchia | Standard 52 carte (con Colore) | Classico Italiano (senza Colore) / Solo Valori |
| Posizione Scala | Dopo Tris (standard) | Prima di Doppia Coppia (variante italiana) |
| Regola Colore (se attivo) | Con carta alta (`Colore di [Seme] al [X]`) | Semplificato (`Colore di [Seme]`) |
| Timer di turno | 30 secondi | Configurabile in lobby |
