Abbiamo visto [come creare un modulo](https://github.com/BugBusterSWE/Chronos/wiki/Creare-un-modulo-per-un-plugin) e [come creare l'interfaccia](https://github.com/BugBusterSWE/Chronos/wiki/Creare-l'interfaccia-del-plugin) del nostro plugin. In questa sezione vedremmo come unire le due parti usando **SocketPlugin**.

## Usare il .run()
**SocketPlugin** è un modulo di Chronos per eseguire i moduli e catturare il risultato per i vostri scopi.
I parametri richiesti sono i seguenti:
* `nameModule` -
nome del modulo in formato **esteso** o **compatto