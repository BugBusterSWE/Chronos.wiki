Se volete fornire con il vostro plugin non solo moduli di varia utilità ma anche un'interfaccia grafica che gli usi, in questa sezione spiegheremo come farlo.

## Scrivere l'interfaccia
Esattamente come Chronos, l'interfaccia grafica dei vostri plugin potrà essere scritta con le tecnologie che amiamo tanto: **HTML5**, **CSS3**, **JavaScript**, tutto questo grazie alle potenti funzionalità offerte da [Electron](http://electron.atom.io/).

La [Struttura](https://github.com/BugBusterSWE/Chronos/wiki/Struttura-di-un-plugin) però deve essere estesa come segue:
```
plugin
|--modules
   |--module1
   |--module2
   ...
|--index.html
```

dove **index.html** contiene la definizione dell'interfaccia da visualizzare.
 
Ci sono alcune **restrizioni** che vanno tenute in considerazione:
* Deve essere immediatamente definita **solo** la struttura del `<body>` senza specificarne il tag.
```html
<!-- Esempio dimostrativo -->
<div id="titolo"> Titolo del mio plugin </div>
<div id="sottotitolo"> Sottotitolo del mio plugin </div>
```
* **Non** è possibile definire script nelle pagine .html, per poterli includere usare il tag `<script>`.
```javascript
// File app.js
function print() {
  document.getElementById("message").innerHTML = "Hello, world!";
}
```
```html
<!-- File index.html -->
<script src="app.js"></script>
<div id="content">
  <div id="message"></div>
  <button onclick="print()"></button>
</div>
```
* **Nell'attuale versione** non è ancora possibile inserire file `.css` propri in quanto impedirebbero il **look and feel** con il tema di base di Chronos e con gli altri plugin. E' stato deciso di utilizzare le regole di [Bootstrap](http://getbootstrap.com/), dove nella sezione [css](http://getbootstrap.com/css/) troverete tutti i dettagli.

## Consiglio
Per evitare di trovarvi inondati di file di script nella root del plugin vi consigliamo di raccoglierli tutti ed inserirli in una cartella **scripts** dove invocarli.

La struttura completa di un plugin diventerebbe:
```
plugin
|--modules
   |--module1
   |--module2
   ...
|--scripts
   |--script1.js
   |--script2.js
   ...
|--index.html
```

e gli includete dando:
```html
<script src="script/mio_script.js"></script>
```