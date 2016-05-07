JKAN ha alcuni campi nei dataset, come il `titolo`, `organizzazione`, `manutentore`, etc. Tu puoi aggiungere i tuoi campi preferiti. Ecco come fare.

1. Crea un file nuovo in `_data/schemas/` denominato `<your_schema>.yml`, ad esempio. `chicago.yml`
2. Usando `_data/schemas/default.yml` come punto di partenza, aggiungi i campi alle sezioni `dataset_fields` e `resource_fields`
3. Cambia il riferimento allo `schema` in `_config.yml` con il nome del tuo nuovo schema (senza l'estensione `.yml`), es. `schema: chicago`

## Configurazione
| Proprietà | Descrizione |
| --- | --- |
| `field_name` | il nome del campo che vuoi inserire nel file che poi inserirai in `_datasets/` |
| `label` | l'etichetta che vuoi dare al campo che aggiungi |
| `placeholder` | un valore opzionale che puoi dare al placeholder, di default è la label |
| `form_template` | un path opzionale al template, che devi passare come un `field`, una stringa `field_name` e una stringa `value`. Guarda la directory `_includes/form/` come esempi. Il default è `form/text.html` |
| `display_template` | Path opzionale al template usato sulla pagina del dataset passato come un `field`, una stringa `field_name` e una stringa `value`. Guarda la directory `_includes/display/` come esempi. |
| `datajson` | Opzionale [data.json](https://project-open-data.cio.gov/v1.1/schema/) proprietà, scritta in dot notation (ex. `contactPoint.fn`) |
| `values` | Per i campi che usa il form template `form/dropdown.html`, una lista di valori |

Ogni proprietà addizionale sarà passata ai template form/display nell'oggetto field, in modo che i campi saranno di fatto estendibili.

## Campi personalizzabili
Il file di schema dovrebbe sempre includere i campi di sistema scritti sotto. Puoi settare la loro label, template...ma considera che il 'field_name' deve restare quello di JKAN perchè il portale funzioni.

**Campi del Dataset**
* title
* organization
* notes
* category

**Campi delle risorse**
* name
* url
* format