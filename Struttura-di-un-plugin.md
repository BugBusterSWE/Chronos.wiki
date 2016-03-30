Un plugin di Chronos è semplicemente un **repository Github** con la seguente struttura:
```
plugin
|--modules
   |--module1
      |--index.js
   |--module2
      |--index.js
   ...
```

Questa struttura è **obbligatoria** in quanto in fase di esecuzione viene usata per permettere la corretta esecuzione del plugin.

La scelta di usare un repo è per separare lo sviluppo di Chronos con i suoi plugin.

 