Qui saranno pubblicati i metodi e gli strumenti che puoi usare per gestire un portale come questo e per produrre dati aperti. (sezione da completare e dettagliare)

Personalmente ho scelto di archiviare molti dei dati che sono pubblicati sul portale su un mio repository Github che si chiama [opendataprato](https://github.com/iltempe/opendataprato) ma si può anche pensare di linkare direttamente i dati online dal sito nel quale si trovano. Archiviarli su Github consente di tenere traccia della storia dei dati, di aggregarli e di uniformarli in termini di formato se necessario.

Qui sotto un elenco degli strumenti utilizzati per la realizzazione di questo portale.

* Per creare repository in cui sviluppare o archiviare dati: Github
* Per creare un portale come questo : [JKAN](https://github.com/timwis/jkan) (grazie ad Andrea Borruso per la segnalazione). Questo strumento a suo volta si basa su [Jekyll](https://github.com/jekyll/jekyll) piattaforma per generazione di siti o blog statici.
* Per interrogazione dati da Openstreetmap : [Query-Overpass](https://github.com/perliedman/query-overpass)
* Per fare upload di dati su repository Github : https://medium.com/mai-piu-senza/pubblicare-e-aggiornare-file-su-github-tramite-curl-5253cb139b86#.q2rtvleg1 (grazie ad Andrea Borruso)

## Creare un repository su Github per archiviare dati
Usare Github è un buon metodo per archiviare dati specialmente se i dati che hai a disposizione non sono nel formato in cui li vuoi e devi trasformarli o anche solo se vuoi tenere traccia di come il dato varia nel tempo (Github è un sistema di gestione della configurazione software che permette di tenere traccia di come cambia nel tempo un file di testo). Per aprire un repository che contenga dati ti è sufficiente registrarti e tramite l'icona + in alto a destra usare il comando "New repository". Ti verranno chieste un po' di informazioni in particolare
* il nome del repository
* un descrizione
* il tipo di repository da impostare in questo caso su Public
* possibilità di inizializzare il repository con un file Readme che spieghi cosa si trova nel repository
* possibilità di aggiungere un file di licenza per l'uso del progetto.
Se vuoi vedere un esempio di repository che contiene dati guarda [opendataprato](https://github.com/iltempe/opendataprato)

## Archiviare periodicamente dati da Openstreetmap su Github
Per archiviare periodicamente dati da Openstreetmap su Github puoi seguire [questo tutorial](http://iltempe.github.io/blog/2016/04/11/estrarre-dati-da-openstreetmap-e-visualizzarli.html). In questo modo puoi creare dati dentro file geoJson che poi potrai rilasciare tramite il portale. In più se i dati sono archiviati su Github puoi anche visualizzarli direttamente nel tuo repository.

## Convertire dati geografici da un formato in GEOJSON
Se hai necessità di convertire dati georeferenziati nel formato GEOJSON che è visualizzabile su Github puoi far riferimento a [questo tutorial](http://iltempe.github.io/blog/2016/04/13/convertire-dati-georiferiti-senza-troppo-sforzo.html) che ti mostra come puoi convertire un file KML in GEOJSON ed archiviarlo su Github per visualizzarlo.
