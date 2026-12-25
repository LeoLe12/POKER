# Architettura App — Organizzazione, Multiplayer e Bot

Questo documento descrive come è strutturata l'applicazione **POKER Multi-Variante**, come convivono le 3 diverse varianti senza duplicare codice e come vengono gestiti **multiplayer in tempo reale**, **sicurezza delle carte coperte** e **bot / IA**.

---

## 1. Visione architetturale ad alto livello

L'architettura separa nettamente **UI**, **stato/rete** e **logica di gioco pura**:

```mermaid
flowchart TB
    subgraph Client ["Client Flutter (apps/poker_app)"]
        UI["Presentation (Screens & Widgets)"]
        SM["State Management (Riverpod)"]
        REPO["GameSessionController (Astratto)"]
    end

    subgraph Engine ["Core Condiviso (packages/poker_engine)"]
        CORE["Modelli base: Card, Deck, Player, HandEvaluator"]
        TH["TexasHoldemEngine"]
        DRAW["FiveCardDrawEngine"]
        POL["PolishPokerEngine"]
        BOTS["Bot AI (Easy / Medium / Hard)"]
    end

    subgraph Modes ["Sorgenti Partita"]
        LOCAL["LocalSession (Offline vs Bot / Pass & Play)"]
        REMOTE["WebSocketSession (Online Multiplayer)"]
    end

    subgraph Server ["Server Autorevole (services/game_server)"]
        WS["WebSocket Rooms & Matchmaking"]
        AUTH["Auth / Profili / Classifiche"]
    end

    UI --> SM --> REPO
    REPO --> LOCAL
    REPO --> REMOTE
    LOCAL --> TH & DRAW & POL & BOTS
    REMOTE <-->|"Comandi / State Snapshot filtrati"| WS
    WS --> TH & DRAW & POL & BOTS
    WS --> AUTH
    TH & DRAW & POL --> CORE
```

**Principio chiave**: la UI parla sempre con la stessa interfaccia `GameSessionController`. Non gli importa se le azioni arrivano da una partita locale contro bot o da un server WebSocket remoto.

---

## 2. Struttura del repository (Monorepo Dart)

```text
POKER/
├── documentazione/
│   ├── README.md
│   ├── Regole/                  # Rule book ufficiali delle 3 varianti
│   └── Architettura/            # Tecnologia, Architettura APP, Design
├── packages/
│   └── poker_engine/            # Dart puro (nessuna dipendenza Flutter)
│       ├── lib/
│       │   ├── core/            # Card, Suit, Rank, Deck, RNG, PotCalculator, HandEvaluator
│       │   ├── variants/
│       │   │   ├── texas_holdem/
│       │   │   ├── five_card_draw/
│       │   │   └── polish_poker/
│       │   ├── bots/            # Interfaccia BotStrategy + implementazioni per variante
│       │   └── protocol/        # GameAction, GameEvent, PublicGameState (serializzabili)
│       └── test/
├── apps/
│   └── poker_app/               # Client Flutter (Android, iOS, Web)
│       └── lib/
│           ├── app/             # Router (go_router), Tema, Localizzazione
│           ├── core/            # Audio, Haptics, Storage, Network client
│           ├── features/
│           │   ├── home/
│           │   ├── lobby/       # Selezione variante, regole, crea/entra stanza
│           │   ├── game_table/  # Componenti condivisi del tavolo (carte, avatar, timer)
│           │   │   ├── texas_holdem/
│           │   │   ├── five_card_draw/
│           │   │   └── polish_poker/
│           │   ├── rules_viewer/# Consultazione rapida delle regole in-app
│           │   └── profile/     # Avatar, statistiche, impostazioni
│           └── main.dart
└── services/
    └── game_server/             # Server WebSocket autorevole in Dart (Fase 2)
        └── lib/
            ├── rooms/           # Gestione stanze, codici invito, timer turno
            ├── matchmaking/
            └── main.dart
```

---

## 3. Astrazione del motore di gioco (`poker_engine`)

Ogni variante implementa una macchina a stati deterministica basata su un contratto comune (`GameEngine<State, Action>`):

- **Input**: stato attuale + `Action` di un giocatore (es. `Fold`, `Raise(120)`, `Discard([0, 3])`, `Declare(FullHouse(K, 5))`, `Doubt`).
- **Validazione**: controlla se l'azione è legale (turno corretto, rilancio minimo, dichiarazione strettamente superiore, ecc.) e restituisce un errore tipizzato se invalida.
- **Output**: nuovo stato immutabile + lista di **`GameEvent`** (es. `CardDealt`, `ChipsMoved`, `PlayerEliminated`, `DeclarationMade`, `DoubtRevealed`), usati dalla UI per riprodurre animazioni e suoni in sequenza.
- **Proiezione della vista (`viewFor(playerId)`)**: genera uno snapshot contenente **solo** le informazioni pubbliche e le carte private del singolo giocatore, evitando leak delle mani avversarie.

### Componenti riutilizzati
- `Card`, `Deck`, `Rank`, `Suit` → condivisi da tutte e 3 le varianti.
- `HandEvaluator` (valutazione da 5 e da 7 carte + spareggi) → condiviso tra **Texas Hold'em** e **Five-Card Draw**.
- `BettingRoundEngine` + `SidePotCalculator` (puntate No-Limit, rilancio minimo, All-in incompleti, odd chips) → condivisi tra **Texas Hold'em** e **Five-Card Draw**.
- `PolishDeclaration` + `GlobalPoolVerifier` (ordinamento rigoroso delle dichiarazioni e verifica sul pool globale) → specifico del **Poker Polacco**.

---

## 4. Architettura Multiplayer

### Modello a Stanze (Rooms)
- Ogni partita online corrisponde a una **Stanza** identificata da un codice breve (es. `PK74X`) o da un deep link invitabile.
- L'host sceglie:
  - Variante (`Texas Hold'em`, `Five-Card Draw`, `Poker Polacco`).
  - Parametri regolamentari (bui/ante, Cash Game o Torneo, limite di eliminazione `L` e preset gerarchia per il Poker Polacco, timer di turno).
  - Riempimento opzionale dei posti vuoti con **Bot**.

### Flusso di comunicazione (WebSocket)
1. **Connessione**: il client si connette con un token sessione (guest o autenticato) e invia `JoinRoom`.
2. **Azione**: il giocatore invia una `GameAction` JSON. Il client **non aggiorna lo stato definitivo** finché non riceve conferma dal server (niente cheat lato client).
3. **Validazione e broadcast filtrato**: il server valida l'azione tramite `poker_engine`, aggiorna lo stato, emette gli eventi e invia a **ciascun client** la propria versione filtrata (`viewFor(playerId)`).
4. **Rivelazione (Showdown / Dubito)**: solo quando il server transita allo stato di verifica/showdown include le carte scoperte nel broadcast.

### Sicurezza, Timer e Riconnessione
- **Anti-cheat**: mazzo mescolato sul server con `Random.secure()`; le carte coperte avversarie non viaggiano mai sul network finché non devono essere scoperte.
- **Timer di turno autorevole**: gestito lato server. Alla scadenza applica automaticamente la regola prevista dal rule book:
  - Texas Hold'em / 5 Carte: `Check` se possibile, altrimenti `Fold` (e `0` carte cambiate nel Draw).
  - Poker Polacco: `Carta Alta 2` se è la prima mossa del round, altrimenti `Dubito`.
- **Riconnessione**: se un giocatore perde la connessione, conserva il posto per un periodo di grazia; al rientro riceve lo snapshot corrente sincronizzato. In assenza prolungata può subentrare temporaneamente il timeout automatico (o la sostituzione con un Bot se abilitata dall'host).

### Modalità Offline & Pass-and-Play
- **Offline vs Bot**: usa lo stesso `poker_engine` in locale sul dispositivo, senza server.
- **Pass-and-Play (opzionale, ideale per Poker Polacco dal vivo)**: un solo smartphone passato tra amici con schermata intermedia di copertura (*"Passa il telefono a Carla — Tocca per vedere le tue carte"*).

---

## 5. Architettura dei Bot (IA)

I bot implementano la stessa interfaccia `BotStrategy` e operano **esclusivamente sulla vista filtrata `viewFor(botId)`** (non "barano" guardando le carte degli avversari o il mazzo!).

Per dare una sensazione naturale, i bot introducono un piccolo ritardo randomico simulato (`600ms – 1800ms`) prima di agire.

### Livelli di difficoltà previsti
- **Facile**: scelte semplici, bassa frequenza di bluff, errori occasionali nella stima delle probabilità.
- **Medio**: valuta forza della mano, pot odds di base e probabilità realistiche.
- **Difficile**: range più stretti, bluff calibrati sulla posizione/situazione e lettura dello storico delle azioni del tavolo.

### Logica specifica per variante
1. **Texas Hold'em Bot**
   - Pre-Flop: tabelle di forza della coppia iniziale in base alla posizione e al numero di giocatori.
   - Post-Flop: valutazione della forza attuale + simulazione Monte Carlo leggera per stimare *equity* vs *pot odds*, decidendo tra Fold, Check, Call, Raise o bluff occasionale.
2. **Five-Card Draw Bot**
   - Pre-Draw: valutazione mano da 5 carte e progetti (4 a colore, 4 a scala bilaterale).
   - Draw: euristica chiara (es. tiene coppia e cambia 3, tiene doppia coppia e cambia 1, *stand pat* su scala/colore/full/poker, oppure bluff occasionale).
   - Post-Draw: aggiorna la stima considerando anche **quante carte hanno cambiato gli avversari** (informazione pubblica).
3. **Poker Polacco Bot**
   - Calcola la probabilità esatta o approssimata (ipergeometrica/Monte Carlo) che la dichiarazione precedente esista nel pool globale, combinando **le proprie carte certe**, il **numero di carte ignote al tavolo** e le **dichiarazioni precedenti** (con un peso di scetticismo per i possibili bluff avversari).
   - Se la probabilità stimata scende sotto una soglia dinamica → chiama **Dubito**.
   - Altrimenti sceglie una dichiarazione strettamente superiore plausibile (privilegiando valori già presenti nella propria mano) o occasionalmente un bluff mirato.

---

## 6. Persistenza dati (opzionale / Fase 2)

| Dato | Dove salvarlo | Scopo |
| :--- | :--- | :--- |
| Preferenze (audio, tema, carte 4 colori, animazioni) | Locale (`shared_preferences`) | Accesso immediato anche offline |
| Profilo utente / Login | Backend Auth (es. Supabase / Firebase Auth) | Identità stabile per multiplayer e classifiche |
| Statistiche & Storico mani | Locale (`drift`) + Sync cloud opzionale | Mani giocate, win rate, round vinti a Poker Polacco |
| Stato partita in corso | Memoria server (o Redis opzionale per scala) | Bassa latenza per aggiornamenti in tempo reale |

---

## 7. Roadmap di sviluppo consigliata

1. **Milestone 1 — `poker_engine` + Unit Test**: modelli base, valutatore mani, Texas Hold'em, Five-Card Draw e Poker Polacco testati al 100%.
2. **Milestone 2 — App Flutter Offline (MVP)**: Home, Lobby, Tavolo condiviso, partite contro Bot e modalità Pass-and-Play per il Poker Polacco.
3. **Milestone 3 — Multiplayer WebSocket**: `game_server` in Dart, stanze con codice invito, timer server-side, riconnessione e deployment Docker.
4. **Milestone 4 — Extra & Polish**: profili utente, statistiche, classifiche, suoni personalizzati, tornei Sit & Go e animazioni avanzate.
