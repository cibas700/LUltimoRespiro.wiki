# Interfacce e Astrazioni

Durante lo sviluppo del progetto sono state utilizzate diverse interfacce per separare il comportamento generale dalle implementazioni concrete.

L'utilizzo delle interfacce permette di rendere il codice più flessibile, più facilmente estendibile e meno dipendente da specifiche implementazioni.

In questo modo è possibile modificare o aggiungere nuove funzionalità senza dover riscrivere parti già esistenti del programma.

## Package Inventario

All'interno del package Inventario sono presenti alcune interfacce per distinguere diverse tipologie di oggetti (ad esempio oggetti applicabili e oggetti utilizzabili).

Questo permette di trattare oggetti differenti attraverso comportamenti comuni.

## Package Combattimento

Nel package Combattimento sono presenti diverse interfacce utilizzate per separare le regole del combattimento dalle loro implementazioni.

Grazie a questa scelta è possibile modificare il modo in cui vengono calcolati i danni o assegnate le ricompense senza dover modificare la logica principale del combattimento.

## Vantaggi dell'utilizzo delle interfacce

L'utilizzo delle interfacce permette di ottenere:

* maggiore modularità del codice;
* maggiore estendibilità del codice;
* maggiore facilità di manutenzione;
* maggiore riutilizzo del codice;
* minore accoppiamento tra le classi.

## Considerazioni finali

L'utilizzo delle interfacce ha contribuito a mantenere il progetto più organizzato e facilmente modificabile.

Questa scelta ha inoltre favorito l'applicazione dei principi della programmazione orientata agli oggetti e dei principi SOLID utilizzati durante lo sviluppo.