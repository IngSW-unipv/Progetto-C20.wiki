# Caso d’uso UC1: Gioca a Pac-Man

**Portata:** Applicazione Pac-man.

**Livello:** Obiettivo utente.

**Attore primario:** Giocatore che hosta la partita.

**Stakeholders e interessi:**

* **Giocatore Admin:** vuole hostare la partita sul suo computer e giocare con i giocatori ospiti.

* **Giocatore Ospiti:** vuole entrare nella partita del giocatore admin e giocare con tutti i giocatori.

## Scenario principale di successo:

1. Il Giocatore Admin avvia l’Applicazione e hosta la partita sul proprio computer, impostando il numero di giocatori massimi e aspettando che i Giocatori Ospiti si uniscano.

2. I Giocatori Ospiti si uniscono alla partita del giocatore Admin.

3. La partita inizia e tutti i Giocatori giocano.

4. La partita finisce quando termina l’ultimo round.

5. Tutti i Giocatori visualizzano la tabella dei punteggi e il relativo vincitore.

(Consultare le _regole di dominio_ e i termini: "round" , “hostare una partita”, “unirsi a una partita” e “tabella dei punteggi” nel _glossario_ per i dettagli)


## Estensioni:

Se il sistema dovesse fallire:

1. Il Giocatore Admin riavvia l’Applicazione.

2. Seguire lo Scenario principale di successo.

## Requisiti speciali:

Tutti i Giocatori hanno bisogno di una tastiera.

