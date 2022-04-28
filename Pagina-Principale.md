Benvenuto nella wiki ufficiale di DioCode!
Qua saranno illustrate le varie funzioni presenti

_Questa documentazione è da considerarsi valida per la versione **0.3.2 ALPHA**_

## Funzioni
### Apertura e chiusura di un file
Per aprire e chiudere un file DioCode è necessario inserire due diverse parole
```
HEYDIO
 // codice //
MUORIUNPO
```
### Definire una variabile
Per definire una variabile in DioCode basterà usare questo schema
```
HEYDIO
  HO UN <nome della variabile> E SI CHIAMA <valore della variabile> COME DIO
MUORIUNPO
```
Quindi se volessimo definire la variabile `PADRE` e definirla come 'Mi piace la pizza' ci basterà fare
```
HEYDIO
  HO UN PADRE E SI CHIAMA Mi piace la pizza COME DIO
MUORIUNPO
```
### Commenti nel codice
Per inserire un commento basterà fare 
```
HEYDIO
  HO UN PADRE E SI CHIAMA PIO COME DIO   NOCOMMENT questo è un bellissimo commento non eseguito!
MUORIUNPO
```
### Come rendere visibili testi e variabili
DioCode usa due metodi diversi per rendere visibili testo e variabili, pertanto verranno suddivisi anche qui
#### Testo
Per mostrare del testo basterà fare
```
HEYDIO
  PREGA A VOCE Questo è un bellissimo testo completamente casuale lol PER IL SIGNORE
MUORIUNPO
```
#### Variabili
Per le variabili il metodo è più giocoso
```
HEYDIO
  HO UN DIO E SI CHIAMA boh COME DIO
  TIRA UN PO GIU DIO CHE NON ESISTE     NOCOMMENT in questo caso è TIRA UN PO GIU <nome della variabile> CHE NON ESISTE
MUORIUNPO
```
### Input tramite shell
Per ricavare input tramite shell andiamo a definire una variabile in modo diverso<br>
Viene definita "BELLA RAPINA" poichè ti ruba il testo lol
```
HEYDIO
  PREGA A VOCE Inserisci un nome di una persona: PER IL SIGNORE
  PADRE PIO     NOCOMMENT serve per andare a capo, simula \n\n
  HO UN PADRE E LO PRENDO DA UNA BELLA RAPINA    NOCOMMENT in questo caso serve solo definire il nome della variabile, in questo caso PADRE PIO
  PADRE PIO
  PREGA A VOCE Il nome che hai inserito è: PER IL SIGNORE   TIRA UN PO GIU PADRE CHE NON ESISTE
MAMUORI
```
### IF, ELSE e ELSEIF