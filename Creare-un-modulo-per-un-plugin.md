In questa sezione mostreremo come si costruisce un modulo e la differenza con uno script dell'interfaccia.

## Il main di un modulo
Come si è potuto notare nella pagina [Struttura](https://github.com/BugBusterSWE/Chronos/wiki/Struttura-di-un-plugin) in ogni plugin è presente la cartella **modules** dove devono essere inseriti i moduli creati.

Per prima cosa date un nome al vostro modulo creando una **cartella** con il nome che volete dargli.

Ogni modulo deve avere al suo interno il file **index.js** dove viene definita la funzione **main** scrivendo:
```javascript
exports.main = function ( params ) {
   // Body of function
}
```

Eccellente! Avete creato un modulo che può essere usato sia da terminale sia da interfaccia grafica.

Faccio presente che potete usare la directory del modulo come normale spazio di lavoro. Perciò potete creare altri file **.js**, definire nuovi package e cosi via. Stesso discorso vale per **index.js**, l'importante è che sia esportato e definito l'attributo **main**.

## Avvertenze
Ogni modulo è da considerare come un programma a sestante in quanto sono viste come unità logiche distinte senza nessuna relazione con il plugin.

Inoltre, a differenza degli script per l'interfaccia, i moduli possono essere lanciati **senza** l'uso della GUI in modo da massimizzare il riuso del codice.
Queste ne consegue che i moduli sono **molto più versatili** ma **non possono** in alcun modo manipolare o riferirsi ad elementi della grafica.

Una buona pratica quindi è di pensare con **attenzione** cosa può essere un modulo, i parametri per interfacciarsi con l'utilizzatore ed usare le utility di [Node.js](https://nodejs.org/) **esclusivamente** nei moduli cosi da mantenere una struttura globale **client-server**.