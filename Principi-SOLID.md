# Principi SOLID

Durante lo sviluppo del progetto si è cercato di seguire i principi i SOLID al fine di ottenere un codice più organizzato e facilmente estendibile.

## Single Responsibility Principle (SRP)

Il principio  di responsabilità singola afferma che una classe deve avere una sola responsabilità. 
Nel progetto questo principio è stato applicando cercando di distribuire le responsabilità tra più classi.
Questo principio evita la presenza di classi troppo grandi e difficili da mantenere

## Open Closed Principle (OCP)

Il principio Open Closed afferma che una classe dovrebbe essere aperta alle estensioni ma chiusa alle modifiche. 
Nel progetto questo principio è stato applicato attraverso l'uso di interfacce e classi specializzate nell'uso di determinate azioni.

## Liskov Substitution Principle (LSP)

Il principio di sostituzione di Loskv afferma che un oggetto derivato deve poter essere usato al posto del suo tipo base senza alterare il comportamento corretto del programma.
Nel progetto le implementazioni concetere possono essere usate attraverso le rispettive interfacce.

## Interface Segregation Principle (ISP)

Il principio di segregazione delle interfacce suggerisce di usare interfacce specifiche piuttosto che un'unica interfaccia molto grande.
Questo concetto è possibile vederlo molto bene all'interno del package Inventario poiché vi sono diverse interfacce in base all'oggetto.
In questo modo ogni classe implementa solamente i comportamenti realmente necessari.

## DEpendency Inversion Principle (DIP)

Il principio di inversione delle dipendenze suggerisce di dipendere da astrazioni piuttosto che da implementazioni concrete.
Nel progetto è possibile notare questo aspetto all'interno della logica del combattimento.
