# Problemi incontrati e soluzioni

Durante lo sviluppo del progetto sono stati incontrati diversi problemi, soprattutto legati all'organizzazione del codice e all'integrazione tra la logica del gioco e l'interfaccia grafica.

## Separazione tra grafica e logica

Uno dei primi problemi è stato evitare di inserire tutta la logica direttamente nelle classi JavaFX.

All'inizio era più semplice scrivere tutto nello stesso punto, ma il codice diventava rapidamente difficile da leggere e da modificare.

La soluzione è stata quella di spostare la maggior parte della logica nei package del modello e lasciare alle classi grafiche principalmente il compito di mostrare informazioni e gestire gli input dell'utente.

## Gestione dello stato della partita

Un'altra difficoltà è stata mantenere correttamente lo stato della partita durante il passaggio tra le varie schermate.

Ad esempio, passando dalla mappa al combattimento o al mercante era necessario conservare tutte le informazioni del personaggio senza perderle.

Per risolvere questo problema è stata utilizzata la classe StatoDellaPartita che centralizza le informazioni principali del gioco.

## Gestione dell'inventario

La gestione dell'inventario ha richiesto diverse modifiche durante lo sviluppo.

In particolare è stato necessario distinguere tra oggetti utilizzabili, oggetti applicabili alle armi e armi equipaggiabili.

L'utilizzo di interfacce dedicate ha reso il sistema più ordinato e più semplice da estendere.

## Sistema di salvataggio

Anche il sistema di salvataggio ha richiesto attenzione.

Salvare direttamente tutti gli oggetti del gioco avrebbe reso il codice più complesso e difficile da mantenere.

Per questo motivo è stata utilizzata la libreria Gson e sono state salvate solamente le informazioni realmente necessarie per ricostruire una partita.

## Organizzazione generale del progetto

Con l'aumentare del numero di classi è diventato necessario organizzare meglio il progetto.

Per evitare di avere molte classi nello stesso package è stata adottata una suddivisione in sottopackage dedicati alle varie funzionalità, come combattimento, inventario, grafica, personaggio e persistenza.

## Considerazioni finali

Molti dei problemi incontrati durante lo sviluppo non erano legati alla scrittura del codice in sé, ma soprattutto all'organizzazione del progetto.

La ricerca di una struttura più ordinata ha portato a diverse modifiche e refactoring che hanno migliorato la leggibilità e la manutenibilità del software.