- **Phase:** Clean data
- **Date:** 10 Dec 2026
- **Tool/Model:** Gemini (Hydrogen)

---


# Question

Sto facendo analisi e pulizzia di dei dataset riguardanti i flussi turistici in relazione agli impianti di risalita nella provincia di sondrio. In particolare ho: `df_turism` (flussi turistici mensili, i dati dei comuni con meno di 4 strutture sono oscurati) e `df_skistr` (elenco degli impianti di risalita).

Ti allego le prime due righe per farti capire la struttura di entrambi:

| Anno | Mese | Provincia | Comune | Codice ISTAT | Tipo struttura | Arrivi | Presenze | Permanenza media | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| 2023 | Gennaio | BG | Bergamo | 16024 | Totale | 36.996 | 67.190 | 1,8 | 

| PROVINCIA | COMUNE | CODICE_ISTAT | TIPO_IMPIANTO | PORTATA_ORARIA | FUNZIONANTE | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| SONDRIO | BORMIO | 14009 | Cabinovia | 2400 | SI | 

Ho notato un paio di possibili intoppi, come i numeri formattati con il punto e la virgola, oppure la differenza tra maiuscole/minuscole nei nomi di comuni e province tra i due file. Mi puoi aiutare a capire come organizzare il lavoro di pulizia in python per un futuro merge?

# Answer

In apparenza sembrano già ordinati, ma proprio guardando le prime 5 righe che hai stampato ci sono già quattro trappole classiche che falserebbero tutti i calcoli se passassi subito all'analisi:

### 1. Cosa c'è davvero da controllare e pulire nei tuoi due file

* **Separatori numerici italiani (*Type and format / Conventions*):** nel file dei flussi turistici, `Arrivi` (`36.996`) e `Presenze` (`67.190`) usano il punto per le migliaia, mentre `Permanenza media` (`1,8`) usa la virgola per i decimali. Se `pandas` li legge come testo (`object`) o interpreta `36.996` come trentasei virgola novecentonovantasei, ogni somma sarà completamente sbagliata.

* **Rischio di doppio conteggio (*Structure*):** nella colonna `Tipo struttura` compare `"Totale"`. Se nel file ci sono anche le righe dettagliate (es. `"Alberghiero"` ed `"Extra-alberghiero"`), sommare i mesi senza filtrare prima `Tipo struttura == 'Totale'` raddoppierà tutti i pernottamenti.

* **Convenzioni diverse tra i due dataset (*Conventions / Spelling*):** per unire i due file dovrai far combaciare i comuni, ma nei flussi la provincia è sigla (`"BG"`, quindi `"SO"`) e il comune è scritto `"Bergamo"`, mentre negli impianti la provincia è `"SONDRIO"` e il comune è tutto maiuscolo (`"BORMIO"`). Fortunatamente entrambi hanno `Codice ISTAT` (`14009`, `14004`, ecc.), che è una chiave molto più sicura del nome testuale.

* **Perimetro Lombardia, impianti non funzionanti e dati oscurati (*NULL values*):**

  * Entrambi i CSV contengono tutta la Lombardia (vanno filtrati sulla Provincia di Sondrio).

  * Negli impianti c'è la colonna `FUNZIONANTE`: vanno verificati ed esclusi eventuali impianti dismessi, oltre a controllare se `PORTATA_ORARIA` ha valori mancanti (`NaN`).

  * Nei flussi mancano i comuni con meno di 4 strutture ricettive (`NULL` strutturali da documentare nei *Limits*).

### 2. Esegui questa cella di verifica prima di scrivere il Cleaning Plan

Fai girare questo controllo rapido nel notebook per vedere esattamente i tipi di dato (`dtypes`) e i valori unici delle colonne critiche:

```python
print("=== FLUSSI TURISTICI ===")
print(df_turism.dtypes)
print("Tipo struttura:", df_turism["Tipo struttura"].unique())
print("Anni:", sorted(df_turism["Anno"].unique()))
print("Mesi:", df_turism["Mese"].unique())

so_turism = df_turism[df_turism["Provincia"] == "SO"]
print("Righe Sondrio nei flussi:", len(so_turism))
print("Nulli in Sondrio (flussi):\n", so_turism.isnull().sum())

print("\n=== IMPIANTI RISALITA ===")
so_impianti = df_skistr[df_skistr["PROVINCIA"] == "SONDRIO"]
print(so_impianti[["COMUNE", "CODICE_ISTAT", "TIPO_IMPIANTO", "PORTATA_ORARIA", "FUNZIONANTE"]].dtypes)
print("Valori FUNZIONANTE:", so_impianti["FUNZIONANTE"].unique())
print("Righe Sondrio negli impianti:", len(so_impianti))
print("Nulli in Sondrio (impianti):\n", so_impianti[["COMUNE", "CODICE_ISTAT", "PORTATA_ORARIA", "FUNZIONANTE"]].isnull().sum())
```

# Question

Per convertire correttamente i separatori numerici italiani, mi conviene ricaricare il CSV passando i parametri corretti a read_csv() o è meglio sistemare le colonne dopo il caricamento? Poi, quando dovrò unire i due dataset, mi conviene mantenere tutte le righe per non perdere i comuni oscurati per privacy o fare un inner join?

# Answer

Ottime domande! Ecco come ti conviene procedere in entrambi i casi:

1. **Separatori numerici:** se il CSV è coerente su tutte le colonne, usare `thousands='.'` e `decimal=','` direttamente in `pd.read_csv()` è la strada più pulita e veloce. Verifica però sempre il risultato con `.dtypes` subito dopo il caricamento: se in qualche colonna compare testo imprevisto (es. `"-"` o `"n.d."`), pandas la lascerà come `object` e dovrai gestirla dopo con `.str.replace()` e `pd.to_numeric(..., errors='coerce')`.
2. **Tipo di join e gestione dei `NULL` strutturali:** dipende dall'obiettivo della tua analisi, ma per non perdere i comuni di Sondrio che hanno impianti di risalita ma sono oscurati nei flussi turistici (< 4 strutture), un **`left join` partendo da `df_skistr`** (o un `outer join` se vuoi tenere anche i comuni turistici senza impianti) è la scelta più sicura. **Non imputare i `NULL` con `0`**, perché significherebbe dichiarare falsamente che in quel comune non c'è stato alcun turista: lasciali come `NaN` e documentali esplicitamente nei *Limits* del progetto.
