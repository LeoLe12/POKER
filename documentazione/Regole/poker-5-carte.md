# Regolamento — Poker a 5 Carte (Five-Card Draw Internazionale)

## 1. Panoramica e obiettivo
Il **Five-Card Draw** (Poker a 5 carte internazionale) è la variante classica di poker a carte coperte. Ogni giocatore riceve **5 carte personali coperte**, senza carte comuni sul tavolo, e dispone di **un'unica fase di cambio (*Draw*)** per migliorare la propria mano.

L'obiettivo di ogni mano è vincere il **piatto** (*pot*) in uno dei due modi seguenti:
1. Presentando la **miglior mano da 5 carte** allo *Showdown*, secondo la gerarchia internazionale standard (**Full > Colore**).
2. Facendo fare **Fold** a tutti gli avversari durante il primo o il secondo giro di puntate.

---

## 2. Configurazione del tavolo

- **Mazzo**: **52 carte francesi standard** (dal `2` all'`A`, senza Jolly), mescolato prima di ogni mano.
- **Giocatori**: da **2** a **6** giocatori (massimo consigliato 6 per limitare l'esaurimento del mazzo durante il cambio carte).
- **Gerarchia delle mani**: gerarchia standard internazionale descritta in [Gerarchia standard delle mani](../README.md#gerarchia-standard-delle-mani-di-poker-5-carte) (Scala Reale > Scala Colore > Poker > **Full** > **Colore** > Scala > Tris > Doppia Coppia > Coppia > Carta Alta).
- **Struttura di puntata**: **No-Limit** (default dell'app; opzionalmente configurabile in *Pot-Limit* o *Fixed-Limit* in lobby).

---

## 3. Posizioni e puntate obbligatorie

A ogni mano il **Dealer Button (`BTN`)** ruota di una posizione in senso orario.

### Struttura a Bui (Default internazionale)
- **Tavolo con 3–6 giocatori**:
  - **Small Blind (`SB`)**: 1º giocatore a sinistra del `BTN`.
  - **Big Blind (`BB`)**: 2º giocatore a sinistra del `BTN`.
  - Nel **1º giro di puntate** (Pre-Draw) agisce per primo il giocatore a sinistra del `BB` (`UTG`).
  - Nella **fase di cambio (Draw)** e nel **2º giro di puntate** (Post-Draw) agisce per primo il primo giocatore attivo a sinistra del `BTN`.
- **Heads-Up (2 giocatori)**:
  - Il `BTN` paga lo `SB`, l'altro giocatore paga il `BB`.
  - **Pre-Draw**: parla per primo `BTN/SB`.
  - **Draw e Post-Draw**: agisce per primo il `BB`.

### Struttura alternativa ad Ante (Opzione configurabile)
- Tutti i giocatori versano una stessa **Ante** prima della distribuzione.
- Sia nel 1º giro di puntate (con apertura libera o, se abilitata l'opzione *Jacks or Better*, con almeno una Coppia di Jack) sia nel Draw e nel 2º giro agisce per primo il giocatore a sinistra del `BTN`.

---

## 4. Svolgimento di una mano (fasi)

### Fase 0 — Puntate forzate e distribuzione
1. Si raccolgono i bui (`SB` e `BB`) oppure le Ante.
2. Si distribuiscono **5 carte coperte** a ciascun giocatore attivo, una alla volta in senso orario a partire dal primo giocatore a sinistra del `BTN`.

### Fase 1 — Primo giro di puntate (Pre-Draw)
- I giocatori valutano la propria mano iniziale da 5 carte.
- L'azione parte da `UTG` (con bui) o dal primo giocatore a sinistra del `BTN` (con ante) e prosegue in senso orario.
- Sono disponibili le azioni standard: **Fold**, **Check** (se non ci sono puntate aperte o per il `BB` senza rilanci), **Bet**, **Call**, **Raise**, **All-in**.
- Se tutti i giocatori tranne uno fanno **Fold**, la mano termina immediatamente e l'unico rimasto vince il piatto senza mostrare le carte.

### Fase 2 — Cambio carte (Draw)
Se restano almeno 2 giocatori in corsa, si svolge la fase di cambio in senso orario a partire dal **primo giocatore attivo a sinistra del `BTN`**:
1. Ogni giocatore seleziona da **0 a 5 carte** da scartare coperte (*Stand Pat* = 0 carte scartate, mano servita).
2. Il numero di carte cambiate da ciascun giocatore è **pubblico e visibile al tavolo** (informazione fondamentale di gioco), mentre il valore delle carte scartate rimane **segreto**.
3. Ogni giocatore riceve dal mazzo tante nuove carte coperte quante ne ha scartate, riportando sempre la propria mano esattamente a **5 carte**.
4. I giocatori già **All-in** prima del Draw partecipano comunque regolarmente al cambio carte nel proprio turno.

#### Regola di esaurimento del mazzo durante il Draw
Con 5 o 6 giocatori e molti cambi, il mazzo residuo può esaurirsi prima del termine del Draw:
1. L'ultima carta del mazzo non viene distribuita direttamente se occorre rimescolare; oppure, in modalità digitale, quando il mazzo rimanente non basta a coprire la richiesta del giocatore corrente, si consegnano prima le carte rimaste nel mazzo (lasciando da parte l'ultima se si segue la convenzione live, oppure distribuendole tutte in digitale).
2. Si raccolgono tutte le **carte scartate in precedenza** (sia dei giocatori che hanno fatto Fold sia gli scarti dei giocatori che hanno già cambiato), **escludendo sempre le carte appena scartate dal giocatore corrente** (un giocatore non può mai ripescare una carta appena scartata nello stesso Draw).
3. Gli scarti raccolti vengono mescolati per formare un nuovo mazzo di pesca e completare il cambio.
4. Se nemmeno il rimescolamento bastasse (caso estremo teorico con 6 giocatori che cambiano 5 carte ciascuno: 30 carte in mano + 5 scartate dal giocatore corrente = 35, lasciando comunque 17 carte disponibili, quindi con max 6 giocatori il caso limite non è mai bloccante).

### Fase 3 — Secondo giro di puntate (Post-Draw)
- Si svolge un secondo e ultimo giro di puntate in senso orario a partire dal **primo giocatore attivo a sinistra del `BTN`**.
- Se tutti i giocatori attivi tranne al massimo uno sono già All-in, si passa direttamente allo Showdown.
- Se tutti tranne uno fanno **Fold**, la mano si conclude subito senza Showdown.

### Fase 4 — Showdown
- I giocatori ancora in gioco rivelano le proprie 5 carte.
- Vince la mano più alta secondo la [gerarchia standard a 5 carte](../README.md#gerarchia-standard-delle-mani-di-poker-5-carte).

---

## 5. Regole di puntata, All-in e Side Pot

Le regole di puntata No-Limit, rilancio minimo, chiusura del giro, gestione **All-in / Side Pot**, **Split Pot** e assegnazione delle **fiches dispari (*odd chips*)** seguono esattamente gli stessi principi definiti per il Texas Hold'em:
- **Puntata minima (Bet)**: `1 BB` (o All-in se stack inferiore).
- **Rilancio minimo (Raise)**: incremento almeno pari all'ultima puntata o rilancio completo nello stesso giro (`2 × BB` per il primo rilancio Pre-Draw).
- **All-in incompleto**: consentito, ma non riapre la possibilità di rilanciare a chi ha già agito.
- **Side Pot**: ogni giocatore All-in concorre solo al piatto a cui ha contribuito proporzionalmente.

### Note sulle modalità alternative di puntata (se configurate)
- **Pot-Limit**: il rilancio massimo consentito è pari alla dimensione corrente del piatto (incluso il proprio *Call*).
- **Fixed-Limit**: nel 1º giro (Pre-Draw) si punta la *Small Bet* (`= 1 BB`), nel 2º giro (Post-Draw) si punta la *Big Bet* (`= 2 BB`), con un massimo di 4 puntate per giro (1 Bet + 3 Raise, salvo Heads-Up).

---

## 6. Showdown e ordine di rivelazione

1. Se nel 2º giro (Post-Draw) c'è stata una puntata o un rilancio, mostra per primo l'**ultimo aggressore**, poi in senso orario.
2. Se nel 2º giro tutti hanno fatto **Check** (o si è arrivati allo Showdown in All-in), mostra per primo il **primo giocatore attivo a sinistra del `BTN`**, poi in senso orario.
3. I giocatori successivi possono mostrare o fare **Muck** se perdenti (obbligo di scoprire le carte in caso di All-in).
4. **Pareggi**: nel Five-Card Draw i semi non hanno gerarchia; se due mani hanno gli stessi 5 valori (es. entrambe Scala al Re, o stesso Colore con le stesse 5 carte di semi diversi), il piatto è diviso equamente (**Split Pot**).

---

## 7. Esempio di mano (4 giocatori, Bui 10 / 20)

1. **Setup**: Giocatore A (`BTN`), B (`SB` = 10), C (`BB` = 20), D (`UTG`). Tutti ricevono 5 carte coperte.
2. **Pre-Draw**:
   - D rilancia a `60`.
   - A fa **Fold**.
   - B fa **Call** (`+50`, totale `60`).
   - C fa **Call** (`+40`, totale `60`).
   - Piatto = `180`.
3. **Draw** (ordine: B → C → D):
   - B scarta **3 carte** (tiene una coppia) e ne riceve 3 nuove.
   - C dichiara **Stand Pat** (0 carte cambiate).
   - D scarta **1 carta** (tenta un colore o una scala) e ne riceve 1 nuova.
4. **Post-Draw** (ordine: B → C → D):
   - B fa **Check**.
   - C punta `100`.
   - D fa **Fold**.
   - B fa **Call** (`100`). Piatto = `380`.
5. **Showdown**:
   - Mostra per primo C (ultimo aggressore): `K♥ Q♥ 9♥ 6♥ 2♥` (**Colore al Re**).
   - Mostra B: `J♠ J♦ J♣ 4♠ 4♥` (**Full di Jack e 4**).
   - Secondo la gerarchia internazionale (**Full > Colore**), vince **Giocatore B** che incassa `380`.

---

## 8. Parametri configurabili nell'app

| Parametro | Valore Default | Opzioni alternative |
| :--- | :---: | :--- |
| Mazzo | 52 carte | — (standard internazionale) |
| Giocatori al tavolo | 2 – 6 | — |
| Puntate forzate | Small Blind / Big Blind | Ante (con opzione apertura libera o *Jacks or Better*) |
| Struttura puntate | No-Limit | Pot-Limit / Fixed-Limit |
| Numero massimo carte cambiabili | 5 | 3 (o 4 con Asso) come house rule opzionale |
| Modalità sessione | Cash Game | Torneo con aumento bui |
| Timer di turno | 30 secondi | Configurabile (Draw automatico = 0 carte in timeout) |
