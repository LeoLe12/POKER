# Tecnologia — Stack Tecnico Consigliato

Questo documento definisce lo stack tecnologico consigliato per realizzare l'app **POKER Multi-Variante** (Texas Hold'em, Poker a 5 Carte e Poker Polacco), motivando le scelte in base a portabilità, prestazioni grafiche, semplicità di sviluppo e supporto al multiplayer in tempo reale.

---

## 1. Frontend / Client App: **Flutter (Dart)**

Come indicato nelle linee guida di progetto, **Flutter** è la scelta consigliata per il client.

### Perché Flutter
- **Cross-platform reale da un'unica codebase**: Android, iOS, Web (e opzionalmente Desktop Windows/macOS/Linux) con UI identica e reattiva.
- **Rendering a 60/120 fps**: ideale per animazioni fluide di carte (distribuzione, flip 3D, scarti), spostamento delle fiches verso il piatto e timer di turno.
- **Ecosistema maturo e tipizzazione forte**: Dart è semplice, sicuro (*null-safety*) e consente di condividere modelli dati e logica di gioco pura (evaluators, deck, rules) tra client e un eventuale server Dart.
- **Custom painting & layout adattivo**: `CustomPainter`, `LayoutBuilder` e animazioni implicite/esplicite permettono di disegnare facilmente tavoli ovali, fiches impilate e badge dei giocatori adattandosi sia a smartphone in verticale/orizzontale sia a tablet/web.

### Pacchetti Flutter consigliati

| Ambito | Pacchetto / Soluzione | Motivazione |
| :--- | :--- | :--- |
| **State Management** | `flutter_riverpod` (con `riverpod_annotation`) | Reattivo, testabile, ottima gestione di stream WebSocket e stato complesso delle partite senza boilerplate eccessivo. |
| **Navigazione** | `go_router` | Routing dichiarativo, supporto deep link (es. link invito stanza `#/room/ABC123`) e guard di navigazione. |
| **Modelli immutabili & JSON** | `freezed` + `json_serializable` | Eventi di gioco, azioni e snapshot di stato sicuri, immutabili e facilmente serializzabili tra client e server. |
| **Animazioni & Effetti** | Flutter `AnimationController` + `flutter_animate` | Animazioni di flip carta, deal, movimento fiches, pulse del timer e transizioni fluide senza dipendenze pesanti. |
| **Audio / Feedback aptico** | `audioplayers` + `HapticFeedback` | Suoni brevi (mescolata, distribuzione, chip, dubito, vittoria) e vibrazione leggera al proprio turno. |
| **Localizzazione (i18n)** | `flutter_localizations` + `intl` (`.arb`) | Supporto nativo Italiano (default) e predisposizione per l'Inglese. |
| **Persistenza locale** | `shared_preferences` (impostazioni) / `drift` (storico partite locale) | Salvataggio preferenze audio/tema, profilo offline e statistiche. |
| **Icone & Grafica carte** | `flutter_svg` | Carte vettoriali nitide a qualsiasi risoluzione e tema chiaro/scuro personalizzabile. |

---

## 2. Motore di Gioco (Core Logic)

La logica delle 3 varianti va isolata in un **pacchetto Dart puro** (`packages/poker_engine`), privo di qualsiasi dipendenza da Flutter o da rete.

- **Vantaggi**:
  - Testabilità totale tramite unit test veloci (`dart test`).
  - Riutilizzo identico sia in **modalità Offline contro Bot** (sul dispositivo) sia su un **eventuale backend Dart** o come validatore di azioni.
  - Garantisce coerenza assoluta rispetto ai regolamenti in [`documentazione/Regole/`](../README.md).
- **RNG crittograficamente sicuro**: per mescolare il mazzo in multiplayer usare `Random.secure()` lato server (mai sul client) per impedire manomissioni o previsioni delle carte.

---

## 3. Backend e Multiplayer in Tempo Reale

In un gioco di carte a informazione nascosta (dove ogni giocatore deve vedere **solo le proprie carte** e non quelle avversarie), il server deve essere **autorevole** (*authoritative server*): gestisce mazzo, turni, timer, validazione delle mosse e invio filtrato dello stato a ciascun client.

### Opzioni di backend consigliate

| Opzione | Stack | Pro | Contro | Quando sceglierla |
| :--- | :--- | :--- | :--- | :--- |
| **A. Server WebSocket dedicato (Dart)** *(Consigliata per coerenza)* | **Dart Shelf / Dart Frog** + `web_socket_channel` | Condivide al 100% `packages/poker_engine` e i modelli `freezed` con il client Flutter. Zero duplicazione della logica di gioco. | Meno servizi "pronti all'uso" rispetto a Firebase/Supabase (auth/DB vanno integrati). | Se si vuole un solo linguaggio (Dart) e pieno controllo sulle stanze in tempo reale. |
| **B. Server WebSocket Node.js / TypeScript** | **Colyseus** (o Fastify + Socket.IO) | Framework nato apposta per giochi multiplayer a stanze, riconnessione automatica, gestione lobby e scalabilità. | Richiede scrivere/portare `poker_engine` in TypeScript. | Se si preferisce un framework multiplayer pronto chiavi in mano. |
| **C. BaaS + Edge Functions** | **Supabase** (Auth, Postgres, Realtime) o **Firebase** | Autenticazione, classifiche, profili e salvataggio storico partite immediati. | La logica autorevole nascosta (carte coperte) non va messa nei soli client: servono comunque Cloud Functions / server dedicato. | Ottima in abbinamento a A o B per **Auth, profili, classifiche e statistiche**. |

### Architettura ibrida pragmatica
1. **MVP (Fase 1 — Offline + Pass & Play)**: solo Flutter + `packages/poker_engine` (nessun backend richiesto).
2. **Online (Fase 2 — Multiplayer)**: server WebSocket **Dart** (che importa `poker_engine`) containerizzato con Docker + **Supabase** o **Firebase Auth/Firestore** per login, amici, classifiche e cronologia mani.

---

## 4. Strumenti di sviluppo, test e qualità

- **SDK**: Flutter stable + Dart 3.x.
- **Linter**: `flutter_lints` / `very_good_analysis` per stile uniforme.
- **Testing**:
  - **Unit test** (`dart test`) per il 100% dei valutatori di mani, Side Pot, rilanci minimi, rimescolamento Draw e verifica del *Dubito*.
  - **Widget test** (`flutter_test`) per tavolo, controlli di puntata e selettore dichiarazioni del Poker Polacco.
  - **Integration test** per flussi end-to-end (creazione partita, hand completa, eliminazione).
- **CI/CD**: **GitHub Actions** per eseguire analisi statica, test automatici e build di anteprima a ogni Pull Request / push su `main`.
- **Versioning / Monorepo**: struttura a repository unico con `apps/poker_app` (Flutter), `packages/poker_engine` (Dart puro) e `services/game_server` (server multiplayer), gestita facilmente con **Dart Pub Workspaces** o **Melos**.
