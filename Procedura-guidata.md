# Procedura passo per passo per installare Chronos
### Download
Scaricare Chronos clonando il repository, per ssh o https dando:
* **HTTPS**: `git clone https://github.com/BugBusterSWE/Chronos.git` 
* **SSH**: `git clone git@github.com:BugBusterSWE/Chronos.git`

### Installazione
Completato il download passate alla cartella generata da git ( di default è `Chronos` ) dando:

`cd Chronos`

e subito dopo date:

`sudo ./setup.sh`
   
per avviare la procedura d'installazione. 

Se non è presente una versione di **Node.js** nel vostro computer e' sufficiente dare:

`sudo ./setup.sh -n`

per includerlo nell'installazione.

### Avvio
Ottimo! Ora se non sono stati rilevati errori durante l'ultima fase potete provare ad avviare Chronos dando:

`node src/chrons.js -g`

dalla directory di **root** di Chronos ( altrimenti non funziona ).