# Light Echoes 1.3 · tavolo di prova

**Per aprirla:** doppio clic su `Light Echoes 1.3.html`. È un unico file: non servono altri file né un server.

Modalità: contro l'automa, due giocatori sullo stesso schermo, oppure **online**.

## Partita online

Funziona come in Lorenzo: serve internet, non serve registrarsi. Entrambi i giocatori devono avere **lo stesso file** (stessa versione).

**Chi ospita** (gioca come Jade):
1. Preme **Play online** in alto, poi **Open a room**.
2. Manda all'altro il **codice di 5 lettere** che compare.
3. La partita parte appena l'altro entra.

**L'altro giocatore** (gioca come Amber): preme **Play online**, scrive il codice e preme **Join**.

- **Chi ospita fa girare la partita.** L'altro manda le sue mosse e riceve il tavolo aggiornato. Ognuno vede solo la propria mano e le proprie carte sul timer; quelle avversarie restano coperte.
- **Se l'ospite perde la connessione**, la partita lo aspetta: rientra con **Join** e lo stesso codice.
- **Se chi ospita chiude o ricarica la pagina**, usa **Play online → Reopen online game** e l'altro rientra da solo.
- Il pallino nella barra in alto è verde quando si è collegati.
- **Rete:** la connessione è diretta tra i browser (WebRTC). Il servizio gratuito PeerJS serve solo a farli incontrare con il codice. Su alcune reti molto chiuse, aziendali o scolastiche, può non riuscire.
- **Dentro Claude** (anteprima dell'app su claude.ai) l'online non funziona: usa il file aperto dal computer.

## Limiti noti

- Chi ospita potrebbe, aprendo gli strumenti per sviluppatori del browser, vedere la mano dell'altro: per un playtest tra amici va bene.
- Non c'è "annulla" e non c'è chat.
