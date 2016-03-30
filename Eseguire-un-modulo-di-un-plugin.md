Abbiamo visto [come creare un modulo](https://github.com/BugBusterSWE/Chronos/wiki/Creare-un-modulo-per-un-plugin) e [come creare l'interfaccia](https://github.com/BugBusterSWE/Chronos/wiki/Creare-l'interfaccia-di-un-plugin) del nostro plugin. In questa sezione vedremmo come unire le due parti usando **SocketPlugin**.

## Usare il .run()
**SocketPlugin** è un modulo di Chronos per eseguire i moduli e catturare il risultato per i vostri scopi.
I parametri richiesti sono i seguenti:
* `nameModule` - nome del modulo
* `args` - array contenente i parametri da passare al modulo invocato
* `callback` - funzione da eseguire con il risultato del modulo

Esempio:
```javascript
// File my_plugin/modules/sum/index.js
exports.main = function ( a, b ) {
  return a + b;
}
```

```javascript
// File my_plugin/scripts/myscript.js
function stampaSomma() {
  const socket = require( "./socket_plugin" );
  socket.run( "sum", [ 3, 4 ], function ( res ) {
    console.log( res ) // 7
  });
}
```

Per invocare un modulo è stato sufficiente scrivere il proprio nome.

Ci sono dei casi in cui si desidera usare i moduli contenuti in **altri plugin**. In queste circostanze è necessario usare la sintassi **estesa** della forma `PLUGIN::MODULE` dove `PLUGIN` è l'indirizzo ssh o https del plugin e `MODULE` è il nome del modulo.

Stesse esempio di sopra ma con il modulo `sum` contenuto in un altro plugin:
```javascript
// File his_plugin/modules/sum/index.js
exports.main = function ( a, b ) {
  return a + b;
}
```

```javascript
// File my_plugin/scripts/myscript.js
function stampaSomma() {
  const socket = require( "./socket_plugin" );
  socket.run( 
    "https://github.com/his_organization/his_plugin::sum", 
    [ 3, 4 ], 
    function ( res ) {
      console.log( res ) // 7
  });
}
```

È possibile usare la sintassi estesa anche per riferirsi ai moduli del proprio plugin ma la **sconsigliamo** perchè porta una eccessiva verbosità.


