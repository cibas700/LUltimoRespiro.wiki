# Architettura del progetto

## Struttura generale

Il progetto è organizzato cercando di separare la logica del gioco dalla parte grafica, seguendo i principi della programmazione orientata agli oggetti e una buona separazione delle responsabilità.

La struttura principale è divisa in macro-aree:

* `modello`, che contiene le classi legate alla logica del gioco e al funzionamento interno.
* `grafica`, che contiene le classi legate all'interfaccia JavaFX e alla visualizzazione.

Seguendo questa scelta progettuale il codice risulta più ordinato e più semplice da modificare, poiché la parte grafica non contiene direttamente la logica del gioco ma si appoggia alla logica già scritta precedentemente.


## Package principale

Il package principale del progetto è il seguente: it.unicam.cs.mpgc.rpg130684

All'interno sono presenti le classi di avvio e alcune classi di creazione iniziale.

# Package MODELLO

Il package modello continue tutta la parte logica del gioco ed è organizzato in sottocartelle contenenti tutte le info della logica del programma.
Al loro interno poi c'è anche un'ulteriore distinzione tra:
* Interfacce
* Classi
* Enum


## INVENTARIO

Il package INVENTARIO contiene le classi e le interfacce per gestire gli oggetti del personaggio. Sono presenti poi anche interfacce per distinguere gli oggetti utilizzabili da quelli applicabili.


## PERSONAGGIO

Il package PERSONAGGIO contiene le classi che rappresentano il giocatore con tutte le sue statistiche.

## COMBATTIMENTO

Il package COMBATTIMENTO contiene tutta la logica dello scontro tra personaggio e nemico.. E' stata fatta come in altri package la distinzione tra classi e interfacce al fine di permettere di modificare il modo con cui vengono calcolati i danni e ricompense senza riscrivere tutta la classe del combattimento per intero.


## NEMICO

Contiene la rappresentazione dei nemici del gioco.
Ogni nemico ha una sua statistica. Come negli altri package è presente la distinzione tra classi ed ENUM in questo caso.


## OGGETTI

Contiene gli oggetti generali del gioco come ad esempio le armi o anche gli oggetti consumabili o applicabili alle armi.
Sono presenti le distinzioni tra interfacce e classi all'interno del package Oggetti.


## NPC

Contiene le classi relative ai personaggi non giocanti ovvero il negoziante da cui acquistare oggetti o allo stesso tempo anche armi.

## PARTITA

Contiene tutte le classi legate allo stato della partita e del menu pausa.



# Package PERSISTENZA 

Contiene la classe relativa alla persistenza dei dati al fine di poter salvare e caricare partite precedenti.


# Package GRAFICA

Il package Grafica contiene la parte relativa all'interfaccia grafica di JavaFX divisa in più sottopackage per ogni tipo di azione o comando.

## AVVIO

Contiene le classi che avviano e coordinano il gioco. La classe principale è RpgJavaFXFrame che gestisce il passaggio tra le schermate principali del gioco.

## UI

Contiene le classi per costruire e aggiornare l'interfaccia grafica. Le classi nel package si occupano di catturare input da tastiera, far visualizzare menu, overlay e componenti grafici.

## MAPPA

Contiene le classi per gestire la mappa e il movimento, permettono di visualizzare la mappa e le aree in cui il giocatore può muoversi e anche tutte le varie transizione tra le zone.

## BATTAGLIA

Contiene le classi grafiche e di servizio relative al combattimento. Queste classi collegano la grafica alla logica del combattimento alla visualizzazione mediante JavaFX.

## AZIONI

Contiene le classi che raggruppano le azioni principali del gioco, queste classi separano le azioni del giocatore dalla costruzione dell'interfaccia grafica.

## STATO

Contiene lo stato corrente della partita e delle schermate. Queste classi permettono di sapere dove si trova il giocatore e quale schermata deve essere mostrata in un determinato momento.

## MERCANTE

Contiene la parte grafica e l'interfaccia del mercante, in questo pacchetto si sviluppa la parte grafica relativa al mercante e la possibilità di acquistare oggetti e armi usando la valuta ottenuta durante la partita.

## SALVATAGGIO

Contiene le classi che gestiscono il salvataggio della partita.
Il salvataggio della partita viene gestito tramite file JSON. Viene creato un file chiamato "salvataggio-partita.json" contenente tutte le informazioni della partita e caricabile per avviare una partita precedente.


## SPRITE

Classi contenente la gestione delle Sprite e le animazioni per ogni azione effettuata.


## AUDIO

Contiene la gestione della musica del gioco. 


## CONFIG

Contiene tutte le costanti principali usate dal gioco per le configurazioni.



# Considerazioni finali

La scelta architetturale principale del progetto è stata quella di mantenere separate la logica del gioco e la parte grafica.

Questo permette di modificare o estendere una delle due parti senza dover necessariamente intervenire sull'altra, rendendo il codice più leggibile, organizzato e facilmente manutenibile.




