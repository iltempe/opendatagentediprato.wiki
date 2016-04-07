JKAN ha alcuni campi nei dataset, come il `titolo`, `organizzazione`, `manutentore`, etc. Tu puoi aggiungere i tuoi campi preferiti. Ecco come fare.

1. Crea un file nuovo in `_data/schemas/` denominato `<your_schema>.yml`, ad esempio. `chicago.yml`
2. Usando `_data/schemas/default.yml` come punto di partenza, aggiungi i campi alle sezioni `dataset_fields` e `resource_fields`
3. Cambia il riferimento allo `schema` in `_config.yml` con il nome del tuo nuovo schema (senza l'estensione `.yml`), es. `schema: chicago`

## Configurazione
| Proprietà | Descrizione |
| --- | --- |
| `field_name` | The name of the field that gets put into the dataset file in the `_datasets/` directory |
| `label` | The human-readable label that is printed on the form |
| `placeholder` | An optional placeholder value. Defaults to the `label` |
| `form_template` | Optional path to a form template, which gets passed the `field` object, a `field_name` string and a `value` string. See `_includes/form/` directory for examples. Defaults to `form/text.html` |
| `display_template` | Optional path to template used on dataset display page, which gets passed the `field` object, a `field_name` string and a `value` string. See `_includes/display/` directory for examples. |
| `datajson` | Optional corresponding [data.json](https://project-open-data.cio.gov/v1.1/schema/) property, written in dot notation (ex. `contactPoint.fn`) |
| `values` | For fields that use the `form/dropdown.html` form template, a list of values |

Any additional properties will be passed to the form/display templates in the `field` object, so fields are pretty extensible.

## Campi personalizzabili
Your schema file should always include the below system fields. You can set their `label`, `form_template`, etc. to whatever you like, but keep their `field_name` as follows so JKAN's core functionality will still work.

**Campi del Dataset**
* `Titolo`
* `Organizzazione`
* `Note`
* `Categoria`

**Campi delle risorse**
* `nome`
* `url`
* `formato`