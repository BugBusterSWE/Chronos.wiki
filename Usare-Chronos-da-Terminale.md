Una volta spostati nella **root di Chronos** per eseguirlo è sufficiente dare il comando:

`node src/chronos.js -t [CMD]`

Dove `CMD` può essere la rappresentazione del comando: **download**, **remove**, **run** ed **update**.

Ogni riferimento all'`url` del repo GitHub è da intendere l'indirizzo **ssh** o **https**.

#### Download `-d URL`
* `URL` - indirizzo del repo GitHub

Es. `node src/chronos.js -t -d git@github.com:korut94/pluginTest.git`


#### Remove `-r URL`
* `URL` - indirizzo del repo GitHub

Es. `node src/chronos.js -t -r git@github.com:korut94/pluginTest.git`

#### Run `-n URL -m MODULE -p ARGS`
* `URL` - indirizzo del repo GitHub
* `MODULE` - nome del modulo da eseguire presente nel plugin
* `ARGS` - lista argomenti da passare al modulo separati dal carattere `,`

Es. `node src/chronos.js -t -n git@github.com:korut94/pluginTest.git -m print -p "Hello ","world!"`

#### Update `-u URL`
* `URL` - indirizzo del repo GitHub

Es. `node src/chronos.js -t -u git@github.com:korut94/pluginTest.git`