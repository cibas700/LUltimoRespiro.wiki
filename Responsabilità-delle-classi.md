In questa sezione vengono descritte le classi principali del progetto e il loro ruolo all'interno dell'applicazione.
L'obiettivo è mostrare come le responsabilità non siano concentrate in un'unica classe ma siano divise in più classi.

## App

La classe `App` rappresenta il punto di ingresso dell'applicazione. Si occupa di avviare tutta l'interfaccia grafica e creare la finestra principale del gioco.
Non contiene la logica di gioco ma solamente l'avvio dell'applicazione.


## RpgJavaFxFrame

E' la classe principale per l'interfaccia grafica. Coordina il passaggio tra le varie schermate di gioco come:

* Menu principale
* Mappa
* Combattimento.
* Schermata del mercante.

Rappresenta il punto di collegamento tra la grafica e la logica del gioco.


## StatoDellaPartita

Questa classe contiene tutte le informazioni relative alla partita corrente.
Mantiene lo stato del gioco e permette alle varie schermate di accedere agli stessi dati.
Contiene informazioni come:

* Personaggio corrente.
* Nemici.
* Luogo attuale.
* Avanzamento della partita.


## Personaggio

Rappresenta il giocatore, contiene tutte le informazioni principali relative al personaggio e delega alcune responsabilità ad altre classi specializzate.

Tra le informazioni principali è possibile trovare:

* Nome.
* Statistiche.
* Inventario.
* Arma Equipaggiata.


## StatistichePersonaggio

Questa classe gestisce tutti i valori numerici del personaggio come vita, forza livello e occhi di sangue. Questo per dividere la logica del personaggio dalle statistiche.


## Inventario

Gestisce tutti gli oggetti posseduti dal giocatore.
Le sue principali responsabilità sono:

* aggiungere oggetti.
* rimuovere oggetti.
* selezionare oggetti.
* gestire gli slot disponibili.
* controllare la presenza di oggetti.


## Arma 
Rappresenta una delle armi utilizzabili dal giocatore e contiene le informazioni come nome, descrizione, danno e bonus temporanei. Le armi vengono usate durante il combattimento per determinare il danno inflitto ai nemici.


## Nemico

Rappresenta un avversario del gioco.
Ogni nemico possiede un nome, vita, danno, livello e ricompensa. Queste informazioni vengono utilizzate durante il combattimento.


## Combattimento

Gestisce tutta la logica dello scontro tra personaggio e nemico. Si occupa di eseguire gli attacchi e applicare il danno e verifica la vittoria o la sconfitta e di assegnare le ricompense.


## BotNegoziante

Rappresenta il mercante presente nella mappa Santuario delle Ceneri.
Il mercante permette al giocatore di acquistare oggetti, consumabili e armi usando gli Occhi di Sangue ottenuti durante la partita.


## GsonSalvataggioPartita

Gestisce il salvataggio e il caricamento della partita, utilizza il formato JSON per memorizzare le informazioni necessarie a ripristinare una partita giocata precedentemente.



## CONSIDERAZIONI FINALI

Le responsabilità sono state distribuite tra più classi al fine di evitare classi eccessivamente grandi e difficili da mantenere.

Questa scelta rende il progetto più leggibile, più estendibile e più semplice da modificare in futuro, rispettando i principi della programmazione orientata agli oggetti e i principi SOLID.

