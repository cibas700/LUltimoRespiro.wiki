# Interfaccia Grafica

## Introduzione

L'interfaccia grafica del progetto è stata sviluppata utilizzando JavaFX.

La parte grafica del progetto è organizzata all'interno del package `Grafica`.

Il package è suddiviso in diversi sottopackage, ognuno dedicato a specifiche funzionalità dell'applicazione. Questa scelta ha permesso di mantenere separata la logica della visualizzazione dalle altre componenti del gioco.

## Classe RpgJavaFxFrame

La classe principale dell'interfaccia grafica è `RpgJavaFxFrame`.

Questa classe coordina il funzionamento delle schermate e gestisce il passaggio tra le varie sezioni del gioco.

## Menu principale

Il menu principale rappresenta il primo punto di accesso al gioco.

Da questa schermata il giocatore può avviare una nuova partita oppure caricare una partita precedentemente salvata.

## Mappa di gioco

L'interfaccia grafica della mappa permette al giocatore di esplorare il mondo di gioco attraverso le due mappe presenti:

* Santuario delle Ceneri
* L'Eco del Dolore

La visualizzazione della mappa viene aggiornata dinamicamente durante il movimento del personaggio.

## Sistema di combattimento

Durante i combattimenti viene mostrata una schermata contenente:

* il personaggio (il cacciatore);
* il nemico;
* le barre della vita;
* le informazioni sul combattimento;
* i pulsanti per le azioni disponibili.

## Mercante

Nel Santuario delle Ceneri è presente un mercante con il quale è possibile acquistare oggetti e armi attraverso una specifica interfaccia grafica.

## HUD e Overlay

Durante il gioco sono presenti diversi elementi grafici che forniscono al giocatore informazioni importanti, come:

* la barra della vita del personaggio;
* l'arma equipaggiata;
* l'oggetto selezionato;
* il danno dell'arma;
* messaggi e notifiche di gioco.

## Gestione degli Input

L'interfaccia gestisce gli input provenienti dalla tastiera per consentire:

* il movimento del personaggio;
* l'interazione con il mondo di gioco;
* la navigazione tra le schermate.

La gestione degli input, come quella della grafica, è separata dalla logica del gioco per mantenere una migliore organizzazione del codice.