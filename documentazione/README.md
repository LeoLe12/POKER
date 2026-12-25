# Documentazione — App Poker Multi-Variante

Questa cartella raccoglie tutta la documentazione di progetto dell'applicazione **POKER Multi-Variante**, organizzata in due aree: il **Rule Book** ufficiale delle tre varianti (`Regole/`) e le specifiche tecniche e di design (`Architettura/`).

Ogni documento è strutturato sia come guida di riferimento per i giocatori e il team, sia come specifica chiara e priva di ambiguità per l'implementazione.

---

## Indice dei documenti

### 1. Regole (`./Regole/`)
1. [**No-Limit Texas Hold'em**](./Regole/texas-holdem.md) — Modalità Cash Game e Torneo (con aumento progressivo dei bui).
2. [**Poker a 5 Carte (Five-Card Draw)**](./Regole/poker-5-carte.md) — Variante internazionale con mazzo da 52 carte e gerarchia standard (Full > Colore).
3. [**Poker Polacco (Dubito)**](./Regole/poker-polacco.md) — Gioco di bluff e deduzione a eliminazione con mazzo da 52 carte, a partire da 1 carta a testa.

### 2. Architettura (`./Architettura/`)
1. [**Tecnologia**](./Architettura/tecnologia.md) — Stack tecnico consigliato (Flutter, Dart, pacchetto `poker_engine`, backend WebSocket, testing e CI/CD).
2. [**Architettura APP**](./Architettura/architettura-app.md) — Organizzazione monorepo, motore di gioco condiviso, multiplayer autorevole e IA dei bot.
3. [**Design**](./Architettura/design.md) — Identità visiva, palette colori, flusso di navigazione e concept UI/UX delle pagine e dei tavoli.

---

## Tabella comparativa delle varianti

| Caratteristica | No-Limit Texas Hold'em | Poker a 5 Carte (Five-Card Draw) | Poker Polacco (Dubito) |
| :--- | :--- | :--- | :--- |
| **Mazzo** | 52 carte francesi | 52 carte francesi | 52 carte francesi |
| **Giocatori consigliati** | 2 – 9 (max 10) | 2 – 6 | 2 – 8 (ottimale 4 – 6) |
| **Carte per giocatore** | 2 coperte + 5 comuni sul tavolo | 5 coperte (con 1 fase di cambio) | Variabile: si parte da 1 (+1 a ogni errore) |
| **Obiettivo** | Vincere il piatto con il miglior punto o facendo passare gli avversari | Vincere il piatto con il miglior punto o facendo passare gli avversari | Restare l'ultimo giocatore in partita senza raggiungere il limite di carte |
| **Puntate / Fiches** | Sì (No-Limit, Cash Game o Torneo) | Sì (No-Limit / Pot-Limit configurabile) | No (meccanica a dichiarazioni e "Dubito") |
| **Gerarchia punti** | Standard (Full > Colore) | Standard (Full > Colore) | Specifica per dichiarazioni (vedi regolamento dedicato) |
| **Meccanica chiave** | Carte comuni e gestione delle puntate | Cambio carte nascosto e lettura avversari | Dichiarazioni crescenti sull'insieme delle carte al tavolo e "Dubito" |

---

## Componenti condivisi

### Il mazzo standard da 52 carte
Tutte e tre le varianti utilizzano un mazzo francese standard da **52 carte** (senza Jolly), diviso in **4 semi** da **13 valori** ciascuno:

- **Semi**: Picche (`♠`), Cuori (`♥`), Quadri (`♦`), Fiori (`♣`).
  - Nel Texas Hold'em e nel Five-Card Draw i semi hanno **tutti lo stesso valore** (non esistono gerarchie tra semi per risolvere pareggi).
  - Nel Poker Polacco i semi contano solo se si includono combinazioni legate al seme (Colore / Scala Colore / Scala Reale).
- **Ordine dei valori** (dal più basso al più alto):
  `2 < 3 < 4 < 5 < 6 < 7 < 8 < 9 < 10 < J < Q < K < A`
  - L'**Asso (`A`)** è la carta più alta, ma può valere come `1` esclusivamente per formare la scala minima (`A-2-3-4-5`, detta *Wheel* o *Scala minima*).

---

## Gerarchia standard delle mani di poker (5 carte)

Questa classifica si applica integralmente al **Texas Hold'em** e al **Poker a 5 Carte (Five-Card Draw)**. Per il **Poker Polacco** consultare la sezione dedicata nel [rispettivo regolamento](./Regole/poker-polacco.md).

Dalla combinazione più forte (1) alla più debole (10):

| Grado | Nome (IT) | Nome (EN) | Descrizione | Esempio |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **Scala Reale** | Royal Flush | `10-J-Q-K-A` dello stesso seme | `A♠ K♠ Q♠ J♠ 10♠` |
| **2** | **Scala Colore** | Straight Flush | 5 carte consecutive dello stesso seme | `9♥ 8♥ 7♥ 6♥ 5♥` |
| **3** | **Poker** | Four of a Kind | 4 carte dello stesso valore + 1 kicker | `K♠ K♥ K♦ K♣ 7♠` |
| **4** | **Full** | Full House | 1 Tris + 1 Coppia | `Q♠ Q♥ Q♦ 8♣ 8♠` |
| **5** | **Colore** | Flush | 5 carte dello stesso seme non consecutive | `A♦ J♦ 9♦ 6♦ 2♦` |
| **6** | **Scala** | Straight | 5 carte consecutive di semi misti | `10♣ 9♦ 8♥ 7♠ 6♣` |
| **7** | **Tris** | Three of a Kind | 3 carte dello stesso valore + 2 kicker | `J♠ J♥ J♦ A♣ 4♠` |
| **8** | **Doppia Coppia** | Two Pair | 2 coppie di valori diversi + 1 kicker | `10♠ 10♦ 5♥ 5♣ K♠` |
| **9** | **Coppia** | One Pair | 2 carte dello stesso valore + 3 kicker | `9♠ 9♥ A♦ Q♣ 3♠` |
| **10** | **Carta Alta** | High Card | Nessuna combinazione valida | `A♣ K♦ 9♠ 6♥ 2♣` |

### Regole generali di spareggio (Tie-Breaker)
Quando due o più giocatori ottengono una combinazione dello stesso grado, si applicano nell'ordine questi criteri:
1. **Scala Reale**: sempre pareggio (Split Pot).
2. **Scala Colore / Scala**: vince la scala con la carta più alta (`A-2-3-4-5` ha carta alta `5`, quindi è la scala più bassa).
3. **Poker**: vince il poker di valore più alto; a parità (possibile nel Texas Hold'em se il poker è sul board), vince il **kicker** più alto.
4. **Full**: vince il **Tris** più alto; a parità di Tris, vince la **Coppia** più alta.
5. **Colore / Carta Alta**: si confrontano le 5 carte dalla più alta alla più bassa fino a trovare la prima differenza.
6. **Tris**: vince il Tris più alto; a parità, si confrontano i 2 kicker dal più alto al più basso.
7. **Doppia Coppia**: vince la coppia più alta; a parità, la seconda coppia; a parità, il kicker.
8. **Coppia**: vince la coppia più alta; a parità, si confrontano i 3 kicker dal più alto al più basso.
9. **Parità assoluta**: se tutte e 5 le carte hanno gli stessi valori, il piatto viene diviso equamente (**Split Pot**).

---

## Glossario rapido

- **All-in**: puntare tutte le fiches rimaste nel proprio stack.
- **Ante**: puntata obbligatoria iniziale versata da tutti i giocatori prima della distribuzione delle carte.
- **Bet (Puntata)**: prima messa volontaria di fiches nel piatto durante un giro di puntate.
- **Big Blind (BB / Grande Buio)**: puntata forzata versata dal secondo giocatore a sinistra del Dealer.
- **Board**: l'insieme delle carte comuni scoperte sul tavolo (Texas Hold'em).
- **Button / Dealer (`BTN`)**: segnalino che indica la posizione del mazziere teorico; ruota in senso orario a ogni mano.
- **Call (Vedere)**: pareggiare la puntata corrente per restare nella mano.
- **Check (Parola)**: passare l'azione al giocatore successivo senza puntare (consentito solo se nessuno ha ancora puntato nel giro corrente).
- **Fold (Lasciare / Passare)**: abbandonare la mano rinunciando al piatto.
- **Kicker**: carta spaiata che completa la mano da 5 carte e serve a risolvere i pareggi.
- **Piatto (Pot)**: totale delle fiches in palio nella mano corrente.
- **Raise (Rilancio)**: aumentare l'importo della puntata corrente.
- **Showdown**: fase finale in cui i giocatori rimasti scoprono le carte per determinare il vincitore.
- **Side Pot (Piatto secondario)**: piatto separato creato quando uno o più giocatori vanno all-in con stack inferiori rispetto agli altri.
- **Small Blind (SB / Piccolo Buio)**: puntata forzata versata dal primo giocatore a sinistra del Dealer (solitamente metà del Big Blind).
- **Stack**: quantità di fiches a disposizione di un giocatore al tavolo.
