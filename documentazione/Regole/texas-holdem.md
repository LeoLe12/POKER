# Regolamento — No-Limit Texas Hold'em

## 1. Panoramica e obiettivo
Il **No-Limit Texas Hold'em** è la variante di poker più diffusa al mondo. Ogni giocatore riceve **2 carte coperte** personali (*hole cards*) e condivide con il resto del tavolo fino a **5 carte comuni** (*community cards* o *board*) scoperte progressivamente in tre fasi (*Flop*, *Turn*, *River*).

L'obiettivo di ogni mano è vincere il **piatto** (*pot*) in uno dei due modi seguenti:
1. Formando la **miglior mano da 5 carte** allo *Showdown*, scegliendo liberamente la combinazione più forte tra le proprie 2 carte coperte e le 5 carte comuni (si possono usare 2 carte proprie + 3 del board, 1 carta propria + 4 del board, oppure tutte e 5 le carte del board — *"play the board"*).
2. Inducendo tutti gli altri avversari a fare **Fold** durante uno dei giri di puntate.

---

## 2. Configurazione e modalità di gioco

- **Mazzo**: 52 carte francesi standard (senza Jolly), mescolato prima di ogni mano.
- **Giocatori**: da **2** (*Heads-Up*) a **9** (o fino a **10** in tavoli *Full Ring*).
- **Struttura di puntata**: **No-Limit** — in qualsiasi momento del proprio turno un giocatore può puntare o rilanciare fino all'intero ammontare del proprio stack (*All-in*).

### Modalità supportate dall'app

#### A. Cash Game
- I bui (**Small Blind** e **Big Blind**) restano **fissi** per tutta la durata della sessione.
- I giocatori possono entrare con uno stack compreso tra il *min buy-in* e il *max buy-in* configurati (es. 40 BB – 100 BB).
- È consentito ricaricare lo stack (*rebuy / top-up*) tra una mano e l'altra fino al max buy-in e lasciare il tavolo in qualsiasi momento tra una mano e l'altra.

#### B. Torneo (Sit & Go / Multi-Table)
- Tutti i giocatori partono con lo **stesso stack iniziale** (es. 1.500 o 10.000 fiches).
- I bui (e, dai livelli intermedi, l'**Ante**) **aumentano periodicamente** secondo una struttura a livelli temporizzati (es. ogni 5–10 minuti) o a numero di mani (es. ogni 10 mani).
- Chi perde tutte le proprie fiches viene **eliminato** (salvo eventuali opzioni di *rebuy* configurate nei primi livelli).
- Vince l'ultimo giocatore rimasto con tutte le fiches in gioco.

---

## 3. Posizioni e puntate obbligatorie

A ogni mano un segnalino chiamato **Dealer Button (`BTN`)** identifica il mazziere nominale e ruota di una posizione in **senso orario** al termine della mano.

### Tavolo con 3 o più giocatori
- **Small Blind (`SB`)**: 1º giocatore a sinistra del `BTN`. Versa il Piccolo Buio (di norma metà del Big Blind).
- **Big Blind (`BB`)**: 2º giocatore a sinistra del `BTN`. Versa il Grande Buio.
- **Under the Gun (`UTG`)**: 3º giocatore a sinistra del `BTN`. È il **primo a parlare nel Pre-Flop**.

### Regola speciale Heads-Up (2 giocatori)
Quando restano solo **2 giocatori**:
- Il giocatore con il **Dealer Button (`BTN`)** versa lo **Small Blind (`SB`)**.
- L'altro giocatore versa il **Big Blind (`BB`)**.
- **Pre-Flop**: parla per primo il `BTN/SB`.
- **Post-Flop (Flop, Turn, River)**: parla per primo il `BB` (cioè il giocatore senza bottone).

### Ante (opzionale / modalità Torneo)
Se attiva l'Ante:
- **Ante classica**: ogni giocatore al tavolo versa l'importo dell'ante prima della distribuzione delle carte.
- **Big Blind Ante (BBA, standard moderno da torneo)**: il solo `BB` versa un'ante unica pari al valore di 1 `BB` (pagata dopo il Big Blind se il giocatore è corto di fiches).
- Le ante entrano direttamente nel piatto e **non contano** come parte della puntata da pareggiare nel giro Pre-Flop.

---

## 4. Svolgimento di una mano (fasi)

### Fase 0 — Raccolta bui e distribuzione
1. Si raccolgono eventuali Ante, lo Small Blind e il Big Blind.
2. Si distribuiscono **2 carte coperte** a ciascun giocatore attivo, una alla volta in senso orario a partire dallo Small Blind.

### Fase 1 — Pre-Flop (1º giro di puntate)
- Il primo ad agire è il giocatore immediatamente a sinistra del `BB` (`UTG`; nel 2-player è `BTN/SB`).
- La puntata corrente da pareggiare parte dal valore del `BB`.
- L'azione prosegue in senso orario. Il `BB` ha il diritto di parola (*option*) come ultimo giocatore se nessuno ha rilanciato (può fare *Check* o *Raise*).

### Fase 2 — Flop (2º giro di puntate)
- Se restano almeno 2 giocatori in mano, si brucia (*burn*) 1 carta coperta dal mazzo e si scoprono **3 carte comuni** al centro del tavolo.
- A partire dal Flop (e in tutte le fasi successive), il primo ad agire è il **primo giocatore attivo a sinistra del `BTN`**.

### Fase 3 — Turn (3º giro di puntate)
- Si brucia 1 carta e si scopre la **4ª carta comune**.
- Si svolge un nuovo giro di puntate a partire dal primo giocatore attivo a sinistra del `BTN`.

### Fase 4 — River (4º giro di puntate)
- Si brucia 1 carta e si scopre la **5ª e ultima carta comune**.
- Si svolge l'ultimo giro di puntate.

### Fase 5 — Showdown
- Se al termine del River restano **2 o più giocatori**, si procede allo Showdown per confrontare le mani.
- Se in **qualsiasi fase precedente** tutti i giocatori tranne uno fanno *Fold*, la mano termina immediatamente e l'unico giocatore rimasto vince l'intero piatto **senza obbligo di mostrare le carte**.
- Se tutti i giocatori attivi tranne al massimo uno sono **All-in**, non si svolgono ulteriori giri di puntate: tutti i giocatori in corsa scoprono le proprie carte coperte e vengono distribuite le restanti carte comuni fino al River prima di assegnare i piatti.

---

## 5. Azioni consentite e regole di puntata (No-Limit)

Durante il proprio turno, un giocatore può compiere una delle seguenti azioni:

| Azione | Quando è disponibile | Effetto |
| :--- | :--- | :--- |
| **Fold** | Sempre (in genere disincentivato se è possibile fare Check) | Abbandona la mano e rinuncia alle fiches già messe nel piatto. |
| **Check** | Solo se la puntata da pareggiare nel giro corrente è `0` (o per il `BB` nel Pre-Flop senza rilanci) | Passa il turno senza aggiungere fiches. |
| **Bet** | Solo se nessuno ha ancora puntato nel giro corrente (Post-Flop) | Apre le puntate. **Puntata minima = `1 BB`** (oppure All-in se lo stack è inferiore). |
| **Call** | Quando c'è una puntata/rilancio precedente da pareggiare | Pareggia la puntata massima del giro corrente (oppure All-in se lo stack è inferiore). |
| **Raise** | Quando esiste già una puntata nel giro corrente (incluso il `BB` nel Pre-Flop) | Aumenta la puntata corrente rispettando il **rilancio minimo**. |
| **All-in** | Sempre | Punta tutte le fiches rimanenti nel proprio stack. |

### Regola del rilancio minimo (Minimum Raise)
- Nel **Pre-Flop**, l'apertura minima (primo *Raise* sul `BB`) è pari a **`2 × BB`** (incremento minimo = `1 BB`).
- A ogni rilancio successivo nello stesso giro di puntate, l'**incremento minimo** deve essere almeno pari all'**ultimo incremento completo (Bet o Raise)** effettuato in quel giro.
  - *Esempio*: `BB = 20`. Giocatore A rilancia a `60` (incremento `+40`). Il rilancio minimo per Giocatore B è `60 + 40 = 100`.
- **Eccezione All-in incompleto**: un giocatore può sempre andare All-in con una cifra inferiore al rilancio minimo. Tuttavia, un All-in che **non raggiunge l'incremento di un rilancio completo** **non riapre l'azione** ai giocatori che avevano già agito in quel giro su una puntata precedente (possono solo fare *Call* o *Fold*, non *Raise*).

### Chiusura del giro di puntate
Un giro di puntate termina quando:
1. Tutti i giocatori non in *Fold* e non in *All-in* hanno agito almeno una volta nel giro **e** hanno messo nel piatto la stessa cifra; oppure
2. Rimane un solo giocatore non in *Fold*.

---

## 6. Gestione All-in e Side Pot (Piatti secondari)

Quando un giocatore va **All-in** con uno stack inferiore a quello degli avversari:
1. Il giocatore in All-in può vincere da ciascun avversario al massimo un importo pari alla propria puntata totale nella mano.
2. Si forma un **Main Pot (Piatto Principale)** a cui concorrono tutti i giocatori attivi (incluso chi è All-in).
3. Le fiches eccedenti messe dai giocatori con stack più grandi confluiscono in uno o più **Side Pot (Piatti Secondari)**, a cui concorrono **solo i giocatori che vi hanno contribuito** e non hanno fatto *Fold*.
4. In caso di più All-in con importi diversi, si creano tanti piatti quanti sono i livelli distinti di All-in, ordinati dal più basso al più alto.
5. Allo Showdown, ogni piatto viene assegnato indipendentemente alla mano migliore tra i soli giocatori eleggibili per quel piatto.

---

## 7. Showdown, ordine di rivelazione e Split Pot

### Valutazione della mano
Ogni giocatore rimasto costruisce automaticamente la **combinazione più alta da 5 carte** scegliendo tra le **7 carte disponibili** (2 proprie + 5 del board), secondo la [gerarchia standard delle mani](../README.md#gerarchia-standard-delle-mani-di-poker-5-carte).

### Ordine di rivelazione delle carte
1. Se c'è stata una puntata o un rilancio al **River**, mostra per primo l'**ultimo aggressore** (l'ultimo giocatore ad aver fatto *Bet* o *Raise* al River), poi si prosegue in senso orario.
2. Se al River tutti hanno fatto **Check** (o si è arrivati allo Showdown tramite All-in anticipato), mostra per primo il **primo giocatore attivo a sinistra del `BTN`**, poi in senso orario.
3. I giocatori successivi possono mostrare la mano oppure fare **Muck** (scartare copertamente senza mostrare) se la loro mano è perdente, tranne nei casi di All-in dove tutte le carte dei giocatori in gioco devono essere scoperte.

### Parità (Split Pot) e Fiches dispari (Odd Chips)
- Se due o più giocatori hanno esattamente la stessa mano migliore da 5 carte (inclusi i kicker), il piatto viene **diviso in parti uguali**.
- Se il piatto non è divisibile esattamente per il numero di vincitori (es. 1 fiche indivisibile di resto), la **fiche dispari (*odd chip*)** viene assegnata al vincitore seduto **più vicino a sinistra del `BTN`** in senso orario.

---

## 8. Casi limite e regole di tavolo

- **Eliminazione e Dead Button (Tornei)**: se il giocatore che avrebbe dovuto ricevere il `SB` o il `BTN` viene eliminato nella mano precedente, il bottone avanza in modo che nessun giocatore salti il pagamento del `BB` (regola *Dead Button* standard TDA: il `BB` avanza sempre di un posto in senso orario, mentre `BTN` o `SB` possono cadere su un posto vuoto).
- **Giocatore corto sui bui**: se un giocatore ha meno fiches del `SB` o del `BB` richiesti, entra automaticamente **All-in** con l'intero stack residuo; gli altri giocatori devono comunque chiamare l'importo nominale intero del `BB` per restare nella mano.
- **Disconnessione / Timeout (App)**: allo scadere del timer di turno, il sistema esegue automaticamente **Check** se possibile, altrimenti **Fold**.

---

## 9. Parametri configurabili nell'app

| Parametro | Default Cash Game | Default Torneo | Note |
| :--- | :---: | :---: | :--- |
| Numero posti al tavolo | 6 (o 9) | 6 (o 9) | Supporta da 2 a 10 |
| Stack iniziale | 100 BB | 1.500 – 10.000 fiches | Configurabile in lobby |
| Bui iniziali (SB / BB) | 1 / 2 (o 5 / 10) | 10 / 20 | Aumentano per livello nei tornei |
| Ante | Disattivata | Attiva dal livello 4 (BBA) | Classica o Big Blind Ante |
| Durata livelli (Torneo) | — | 5 min (o 10 mani) | Configurabile |
| Timer di turno | 30 secondi | 30 secondi | Con eventuale Time Bank |
