# Caso d’uso UC1: Gioca a Pac-Man

**Portata:** Applicazione Pac-man.

**Livello:** Obiettivo utente.

**Attore primario:** Giocatore.

* **Giocatore principale:** vuole giocare nel ruolo di Pac-Man.

* **Giocatori secondari:** vogliono giocare assieme contro il Giocatore Principale.

## Scenario principale di successo:

1. Il Giocatore principale avvia l’Applicazione e ospita la partita sul proprio computer, impostando il numero di Giocatori massimi e aspettando che i Giocatori secondari lo raggiungano.

2. I Giocatori secondari si riuniscono sulla tastiera del Giocatore principale.

3. La partita inizia e tutti i Giocatori giocano.

4. La partita finisce quando termina l’ultimo round.

5. Tutti i Giocatori visualizzano la tabella dei punteggi e il relativo vincitore.

(Consultare le [regole del gioco](https://github.com/IngSW-unipv/Progetto-C20/wiki/Regole-del-gioco#regole-del-gioco) e i termini: "round" , “ospitare una partita”, “unirsi a una partita” e “tabella dei punteggi” nel [glossario](https://github.com/IngSW-unipv/Progetto-C20/wiki/Glossario#glossario) per i dettagli)


## Estensioni:

Se il sistema dovesse fallire:

1. Il Giocatore principale riavvia l’Applicazione.

2. Seguire lo Scenario principale di successo.

## Requisiti speciali:

1 Tastiera con tastierini numerici inclusi.

-----

# Caso d’uso UC2 (formato informale)

**Pacman incontra un oggetto:** (nome)

**Scenario di successo principale:**
Pacman intercetta un oggetto. Il sistema aggiorna il punteggio e l'oggetto sparisce dal mappa.

**Scenari alternativi:**

1. Se l'oggetto era l'ultimo della mappa, pacman passa al livello successivo.

2. Se l'ogetto era una frutta, pacman può mangiare i fantasmini.

3. Se l'oggetto era un muro, pacman resta fermo finchè non riceve una nuova istruzione.

-----

# Caso d’uso UC3 (formato informale)

**Un fantasma intercetta pacman:** (nome)

**Scenario di successo principale:**
Un fantasma intercetta pacman. Pacman muore e passa il turno ad un altro giocatore.

**Scenari alternativi:**

1. Se era previsto un solo giocatore, il gioco finisce.

2. Se era il turno dell’ultimo giocatore, il gioco finisce.

3. Se il fantasma si poteva mangiare, si aggiorna il punteggio di pacman ed il fantasma sparice dal mappa.

-----

# UC1 use case: Play Pac-Man

** Range: ** Pac-man application.

** Level: ** User goal.

** Primary Actor: ** Player.

* ** Main Player: ** wants to play the role of Pac-Man.

* ** Side Players: ** They want to play together against the Main Player.

## Main Success Scenario:

1. The main player starts the application and hosts the game on their computer, setting the maximum number of players and waiting for the secondary players to join in.

2. Secondary Players gather on the Primary Player's keyboard.

3. The game begins and all Players play.

4. The game ends when the last round ends.

5. All Players see the score table and the relative winner.

(See the [game rules] (https://github.com/IngSW-unipv/Progetto-C20/wiki/Regole-del-gioco#regole-del-gioco) and the terms: "round", “host a game "," Join a game "and" score table "in the [glossary] (https://github.com/IngSW-unipv/Progetto-C20/wiki/Glossario#glossario) for details)


## Extensions:

If the system fails:

1. The main player restarts the application.

2. Follow the Main Success Scenario.

## Special Requirements:

1 Keyboard with numeric keypads included.

-----

# UC2 use case (informal format)

** Pacman encounters an object: ** (name)

** Main Success Scenario: **
Pacman intercepts an object. The system updates the score and the object disappears from the map.

** Alternative scenarios: **

1. If the object was the last one on the map, pacman goes to the next level.

2. If the object was a fruit, pacman can eat ghosts.

3. If the object was a wall, pacman remains stationary until it receives a new instruction.

-----

# UC3 use case (informal format)

** A ghost intercepts pacman: ** (name)

** Main Success Scenario: **
A ghost intercepts pacman. Pacman dies and passes the turn to another player.

** Alternative scenarios: **

1. If there was only one player, the game ends.

2. If it was the last player's turn, the game ends.

3. If the ghost could be eaten, the pacman score is updated and the ghost disappears from the map.