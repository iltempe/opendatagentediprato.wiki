Attualmente esistono due possibilità per avere accesso ai dataset del portale. 


## Accesso tramite Feed RSS

Si può restare aggiornati sui dataset pubblicati sul portale usando il feed http://iltempe.github.io/opendatagentediprato/feed.xml
che mostra gli ultimi 10 dataset pubblicati sul sito ed invia gli aggiornamenti su qualunque applicazione in grado di leggere la tecnologia feed RSS.

## Accesso tramite file JSON

Esiste una semplice API in lettura che consente di visualizzare tutti i dataset ed i loro metadati in formato JSON.

Nativamente JKAN consente di avere accesso ai dataeset tramite il link

http://iltempe.github.io/opendatagentediprato/data.json

Sono in sviluppo API per cui è presente un'altra interfaccia per cui è sufficiente usare il link http://iltempe.github.io/opendatagentediprato/datasets.json

Un elemento del JSON che si ottiene per ogni dataset è ad esempio strutturato come il seguente:

 ` {`
     `"title": "Biometeo",`
     `"organization": "Centro Interdipartimentale Di Bioclimatologia",`
     `"notes": "Biometeo di Prato rilasciate da UniversitÃ  di FIrenze fonte Centro Interpandimentale Di Bioclimatologia. Licenza CC BY 4.0. Aggiornati quotidianamente.",`
     `"category": ["Ambiente","Meteo"],`
     `"url": "/opendatagentediprato/datasets/biometeo/"`
  `}`
