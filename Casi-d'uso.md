# Caso d’uso UC1: Gioca a Pac-Man

**Portata:** Applicazione Pac-man.

**Livello:** Obiettivo utente.

**Attore primario:** Giocatore Admin.

**Stakeholders e interessi:**

* **Giocatore Admin:** vuole ospitare la partita sul suo computer e giocare con i giocatori Ospiti.

* **Giocatore Ospiti:** vuole entrare nella partita del giocatore Admin e giocare con tutti i giocatori.

## Scenario principale di successo:

1. Il Giocatore Admin avvia l’Applicazione e ospita la partita sul proprio computer, impostando il numero di Giocatori massimi e aspettando che i Giocatori Ospiti si uniscano.

2. I Giocatori Ospiti si uniscono alla partita del Giocatore Admin.

3. La partita inizia e tutti i Giocatori giocano.

4. La partita finisce quando termina l’ultimo round.

5. Tutti i Giocatori visualizzano la tabella dei punteggi e il relativo vincitore.

(Consultare le [regole del gioco](https://github.com/IngSW-unipv/Progetto-C20/wiki/Regole-del-gioco#regole-del-gioco) e i termini: "round" , “ospitare una partita”, “unirsi a una partita” e “tabella dei punteggi” nel [glossario](https://github.com/IngSW-unipv/Progetto-C20/wiki/Glossario#glossario) per i dettagli)


## Estensioni:

Se il sistema dovesse fallire:

1. Il Giocatore Admin riavvia l’Applicazione.

2. Seguire lo Scenario principale di successo.

## Requisiti speciali:

Tutti i Giocatori hanno bisogno di una tastiera.


