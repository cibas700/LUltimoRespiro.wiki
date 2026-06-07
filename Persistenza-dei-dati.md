# Persistenza dei dati

## Introduzione

Una delle funzionalità principali del progetto è la possibilità di salvare e caricare una partita precedentemente giocata.
La persistenza dei dati permette al giocatore di interrompere una partita e riprendere successivamente senza perdere i propri progressi.


## FOrmato utilizzato

Per la memorizzazione dei dati è stato usato il formato JSON. 
La scelta del formato JSON è dovuta alla sua semplicità di lettura e alla facilità di utilizzo in java e alla possibilità di rappresentare strutture dati complesse in maniera chiara.

## Libreria utilizzata

Per la gestione della sterilizzazione e deserializzazione dei dati è stata utilizzata la libreria Gson di Google.
Questa libreria permette di convertire facilmente gli oggetti Java in formato JSON e viceversa.

Nel progetto la classe che si occupa della persistenza dei dati è la classe `GsonSalvataggioPartita`

