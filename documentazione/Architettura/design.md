# Design — Identità Visiva e Idee per le Pagine

Questo documento raccoglie le linee guida UI/UX e i concept di layout delle principali schermate dell'app **POKER Multi-Variante**, pensati per **Flutter** con approccio *mobile-first* e adattamento naturale a tablet e desktop/web.

---

## 1. Identità visiva e stile

L'obiettivo è trasmettere l'atmosfera di un **tavolo da poker moderno ed elegante**, leggibile anche su schermi piccoli e privo di confusione visiva.

### Palette colori (Dark Theme di default)
| Ruolo | Colore suggerito | Uso |
| :--- | :--- | :--- |
| **Sfondo app** | `#0E1116` (Antracite notte) | Home, Lobby, Impostazioni |
| **Superficie card / pannelli** | `#161B22` (Grafite) | Card varianti, modali, bottom sheet |
| **Panno tavolo (Default)** | Gradiente `#14533C → #0B3023` (Verde smeraldo) | Centro del tavolo da gioco |
| **Panni alternativi** | Blu notte (`#16324F`) / Borgogna (`#4A1525`) | Personalizzazione tavolo per variante o tema |
| **Accento primario** | `#E5B85C` (Oro caldo) | Pulsanti principali, Dealer Button, vincitore |
| **Azione positiva / Call** | `#2ECC71` (Verde chiaro) | Call, Check, dichiarazione valida |
| **Azione aggressiva / Raise** | `#F39C12` (Ambra) | Raise, Bet, Rilancio dichiarazione |
| **Azione critica / Fold / Dubito** | `#E74C3C` (Rosso corallo) | Fold, pulsante **DUBITO**, timer in scadenza |
| **Testo primario / secondario** | `#F4F6F8` / `#9BA4B0` | Alta leggibilità su sfondo scuro |

### Tipografia e Carte
- **Font consigliati**: `Inter` o `Plus Jakarta Sans` per testi/UI; numeri tabulari (`FontFeature.tabularFigures()`) per stack, piatto, bui e timer così da evitare salti di layout quando cambiano le cifre.
- **Mazzo vettoriale pulito (SVG)**: simboli grandi e ad alto contrasto sui bordi per leggere le carte anche sovrapposte a ventaglio.
- **Opzione "Mazzo a 4 colori"** nelle impostazioni (molto apprezzata dai giocatori): Picche = nero/grigio scuro, Cuori = rosso, Quadri = blu, Fiori = verde.

---

## 2. Flusso di navigazione

```mermaid
flowchart LR
    HOME["Home"] --> LOBBY["Configura Partita / Lobby"]
    HOME --> JOIN["Entra con Codice Stanza"]
    HOME --> RULES["Rule Book In-App"]
    HOME --> PROFILE["Profilo & Impostazioni"]
    LOBBY --> TABLE["Tavolo di Gioco"]
    JOIN --> TABLE
    TABLE -->|"Menu (?)"| RULES
    TABLE -->|"Fine partita"| SUMMARY["Riepilogo & Rivincita"]
    SUMMARY --> TABLE
    SUMMARY --> HOME
```

---

## 3. Concept delle schermate principali

### A. Home Screen
Layout pulito, orientato alla scelta immediata della variante:
- **Header compatto**: avatar e nickname a sinistra; icone rapide **Rule Book (`?`)** e **Impostazioni** a destra.
- **Carosello / Griglia di 3 Card hero** (una per variante), ciascuna con icona dedicata, nome e breve tag:
  1. **Texas Hold'em** — *No-Limit • Cash & Torneo*
  2. **Poker a 5 Carte** — *Five-Card Draw • 52 carte*
  3. **Poker Polacco** — *Bluff & Dubito • Eliminazione*
- **Barra azioni rapide** sotto le card:
  - Pulsante primario: **`Gioca subito`** (avvia partita rapida vs Bot).
  - Pulsante secondario: **`Crea / Entra in Stanza`** (codice invito multiplayer).
  - Chip opzionale: **`Pass & Play`** (molto comoda per giocare a Poker Polacco sullo stesso telefono).

### B. Lobby / Configurazione Partita
Divisa in due sezioni chiare (con anteprima fissa del codice stanza se multiplayer):
- **Lista posti al tavolo** (slot circolari o lista card): mostra giocatori umani connessi, badge *Host*, pulsante `+ Aggiungi Bot` con selettore difficoltà (`Facile / Medio / Difficile`).
- **Impostazioni rapide della variante** (collassabili in un pannello *Regole*):
  - *Texas Hold'em*: Cash Game / Torneo, numero posti, stack iniziale, bui, Ante (BBA), timer.
  - *Five-Card Draw*: Bui o Ante, No-Limit / Pot-Limit / Fixed-Limit, max carte cambiabili.
  - *Poker Polacco*: limite di eliminazione (`5–8` carte), preset gerarchia (*Standard con Colore*, *Classico Italiano senza Colore*, *Solo Valori*), posizione *Scala*.
- **Footer fisso**: pulsante **`Inizia Partita`** (solo Host) + **`Condividi Codice`**.

---

### C. Tavolo di Gioco — Struttura condivisa
Su smartphone è consigliabile supportare **verticale (portrait)** per comodità a una mano sul Poker Polacco e **orizzontale (landscape) o verticale adattivo** sui tavoli con fiches.

Elementi comuni:
- **Barra superiore sottile**: pulsante Esci/Menu, badge variante + livello bui (o *Round / Carte in gioco* nel Poker Polacco), icona **Regole rapide**.
- **Tavolo ovale centrale** con avatar dei giocatori disposti ad arco lungo il bordo:
  - Ogni badge giocatore mostra: **Avatar**, **Nome**, **Stack / n° carte**, **Anello timer animato** sul giocatore di turno, **etichetta ultima azione** (*Call*, *Raise 120*, *Cambia 2*, *Coppia di 8*).
  - Icona **Dealer Button (`D`)** chiara vicino al giocatore corrispondente.
- **Area mano dell'utente (in basso)**: carte grandi ben leggibili, leggermente sovrapposte e sollevabili al tocco.
- **Barra azioni (bottom bar fissa)** che appare chiara e colorata solo quando è il proprio turno (con possibilità di *pre-azioni* come *Check/Fold* nei giochi a puntate).

---

### D. Specifiche UI — Tavolo Texas Hold'em
- **Centro tavolo**: 5 slot per il *Board* (Flop, Turn, River) + **Piatto totale** ben visibile e chip laterali per eventuali **Side Pot** (`Main`, `Side 1`, ...).
- **Badge mano corrente**: sotto le proprie 2 carte compare un piccolo tag discreto e leggibile (es. *"Doppia Coppia: A e 9"*), calcolato in tempo reale per aiutare i meno esperti.
- **Controlli di puntata**:
  - 3 pulsanti rapidi: **`Fold`**, **`Check / Call [importo]`**, **`Raise`**.
  - Toccando **`Raise`** si apre un selettore rapido con slider preciso + scorciatoie **`½ Pot`**, **`Pot`**, **`Min`**, **`All-in`**.
- **Showdown**: evidenziazione con bordo dorato delle **5 carte vincenti** tra le 7 disponibili (sia sul board sia in mano).

---

### E. Specifiche UI — Tavolo Poker a 5 Carte (Draw)
- **Centro tavolo**: piatto, eventuali Side Pot e un **indicatore di fase** chiaro (`Pre-Draw` → `Cambio Carte` → `Post-Draw` → `Showdown`).
- **Durante il cambio carte (Draw)**:
  - Toccando le proprie 5 carte queste si **sollevano** con un badge **`SCARTA`**.
  - Il pulsante principale si trasforma in **`Cambia X carte`** (o **`Servito (0)`** se nessuna è selezionata).
- **Feedback pubblico**: accanto agli avatar avversari compare un badge temporaneo (es. *"Ha cambiato 3"*, *"Servito"*) che resta visibile durante il giro Post-Draw — informazione essenziale per le decisioni.

---

### F. Specifiche UI — Tavolo Poker Polacco (Dubito)
Questa variante ha un'interfaccia dedicata perché il focus non è sul piatto, ma sulle **dichiarazioni crescenti** e sul **totale delle carte in gioco**:
- **Centro tavolo**:
  - Contatore ben visibile: **`11 carte in gioco`** (somma di tutte le carte coperte).
  - **Card "Ultima dichiarazione"** in primo piano con testo grande e icone carte (es. **`Full di K e 5`** — *dichiarato da Anna*).
  - **Cronologia compatta** (a scomparsa o espandibile con un tap) delle dichiarazioni precedenti del round, fondamentale per dedurre chi ha quali carte.
- **Indicatori giocatori**: al posto delle fiches, ogni giocatore mostra una **mini fila di carte coperte + barra eliminazione** (es. `3 / 6` con colore che vira dal verde → ambra → rosso vicino all'eliminazione).
- **Controlli di turno**:
  - **`DUBITO!`** (pulsante rosso ben distinto e sempre accessibile).
  - **`Rilancia dichiarazione`** → apre un **Bottom Sheet guidato** a due passi che mostra **solo dichiarazioni strettamente superiori** a quella precedente (zero rischio di errori di regolamento!):
    1. Seleziona la combinazione (es. *Doppia Coppia*, *Tris*, *Scala*, *Colore*, *Full*, ...).
    2. Seleziona i valori (ed eventuale seme) tramite pulsanti rapidi grandi; i valori non validi/inferiori risultano disabilitati automaticamente.
    3. Anteprima testuale + pulsante **`Conferma dichiarazione`**.
- **Animazione di verifica ("Dubito")**:
  - Effetto suspence breve (flip simultaneo di tutte le carte dei giocatori al centro del tavolo).
  - Le carte che formano la combinazione dichiarata vengono **evidenziate con bordo oro/verde**; se mancano, compare un banner chiaro **`FALSA — Anna pesca +1 carta`** (o **`VERA — Bruno pesca +1 carta`**).
- **Schermata Pass & Play** (se attiva): overlay scuro a tutto schermo con nome del prossimo giocatore e pulsante **`Sono io — Mostra carte`**.

---

### G. Rule Book In-App & Impostazioni
- **Rule Book**: pannello a schede (1 tab per variante + tab *Gerarchia mani*) che può renderizzare direttamente i file Markdown in [`documentazione/Regole/`](../README.md), così il regolamento in-app resta sempre sincronizzato con il repository.
- **Impostazioni**:
  - Tema tavolo (Verde smeraldo / Blu notte / Borgogna).
  - Mazzo standard / Mazzo a 4 colori.
  - Suoni, vibrazione (haptics) e velocità animazioni.
  - Lingua (Italiano / English).
  - Gestione account e statistiche.
