- Date : 14 Dec 2026
- Tool/Model : Gemini (Hydrogen)
- Fase : Analyze data

# Question

Mi manca l'ultima domanda relativa al progetto sui flussi turistici nei comuni sciistici della provincia di Sondrio. Ecco gli appunti che mi sono segnata per questa parte:

> **Q3**
> *How have winter tourist overnight stays in the ski municipalities of the Province of Sondrio changed between 2019 and 2025?*
> (Come sono cambiate le presenze turistiche invernali nei comuni sciistici della Provincia di Sondrio tra il 2019 e il 2025?)
>
> * Grafico a linee della serie storica delle stagioni invernali su Datawrapper o LibreOffice Calc ???

Come mi conviene strutturare l'analisi e gestire le stagioni invernali? I file csv puliti che ho sono flussi-sondrio-v3-clean e impianti-sondrio-v3-clean

## Assistente

Per risolvere la Q3 in modo coerente, ecco il piano operativo strutturato in tre passaggi.

### 1. Preparazione dei dati (nel notebook)
* **Filtra i 13 comuni sciistici e i mesi invernali:** parti da `flussi-sondrio-v3-clean.csv`, tieni solo i mesi della stagione invernale (Dicembre–Aprile) e filtra i `Codice ISTAT` dei 13 comuni con impianti attivi.
* **Attenzione a come raggruppi per anno (scelta metodologica importante):**
  * **Opzione A — Anno solare** (`Anno` 2019, 2020, 2021, 2022, 2023, 2024, 2025): sommi Gen–Apr + Dic dello stesso anno solare (es. nel 2020 hai Gen–Feb pre-COVID + Mar–Apr chiusi + Dic 2020 chiuso; nel 2021 hai Gen–Apr chiusi + Dic 2021 aperto). È la scelta più semplice e diretta perché usa la colonna `Anno` già pronta.
  * **Opzione B — Stagione sciistica a cavallo d'anno** (`2019/20` ... `2024/25`): associ Dicembre dell'anno $t$ a Gennaio–Aprile dell'anno $t+1$ (escludendo Gen–Apr 2019 e Dic 2025 incompleti). Isola perfettamente l'inverno 2020/21 quasi a zero, ma riduce la serie a 6 stagioni complete.
  * *(Consiglio: l'Opzione A per anno solare 2019–2025 è più pulita perché usa il 100% delle righe invernali senza scartare mesi).*
* **Decidi la granularità delle linee:** con 13 comuni, disegnare 13 linee separate creerebbe uno *spaghetti chart* illeggibile. Le due scelte più efficaci sono:
  * Totale complessivo dei 13 comuni sciistici (1 linea) oppure confronto tra i 3–4 poli principali (es. Livigno, Bormio, Valfurva, Valdidentro + il totale degli altri 9 comuni raggruppati in *Other ski municipalities*).

### 2. Costruzione del grafico a linee (Datawrapper o LibreOffice Calc)
Usare **Datawrapper** (o LibreOffice Calc) per questo grafico è un'ottima idea, ecco come impostare i parametri:

* **Asse X:** gli anni dal 2019 al 2025 (variabile temporale ordinata).
* **Asse Y:** le presenze invernali (`Presenze`, partendo da `0` per non esagerare visivamente il crollo del 2020–2021 e la successiva ripresa).
* **Annotazioni chiave:** aggiungi due brevi etichette direttamente sul grafico in corrispondenza del 2020–2021 (*COVID-19 lockdowns / ski lift closures*) e del 2022–2025 (*Post-pandemic recovery*), che spiegano subito l'andamento a "V" della curva.

### 3. Punti da evidenziare nella risposta scritta
* **Dinamica temporale:** descrivi il livello pre-pandemico (2019), il crollo verticale legato alle chiusure degli impianti nella stagione 2020–2021 e la traiettoria di recupero fino al 2025 (verificando se i livelli attuali hanno superato il 2019 e se la crescita è trainata soprattutto da Livigno).
* **Limiti specifici della Q3:** segnala che nei dati per anno solare `Anno` dicembre appartiene alla stagione sciistica successiva rispetto a gennaio–aprile, e che nel 2025 i dati potrebbero riflettere eventuali effetti anticipati o preparatori legati alle Olimpiadi Invernali Milano-Cortina 2026 (cantieri o flussi pre-olimpici in Alta Valtellina).

Vuoi partire aggregando nel notebook la tabella anno per anno (2019–2025) dei 13 comuni sciistici per vedere subito i numeri reali?

# Question

In realtà preferisco l'opzione B. Aiutami a generare il codice, mi sembra poi più intuitiva la risposta.

# Answer

Ottima scelta: ragionare per **stagione sciistica completa (`2019/20` – `2024/25`)** rende la lettura molto più intuitiva perché non spezza in due l'inverno e isola con precisione l'effetto delle chiusure pandemiche nella stagione 2020/21.

Ecco il codice Python completo per costruire l'etichetta della stagione sciistica, scartare i due spezzoni incompleti agli estremi (Gen–Apr 2019 e Dic 2025) e aggregare i dati dei 13 comuni sciistici pronti da esportare su Datawrapper o LibreOffice Calc:

```python
import pandas as pd

# 1. Carica i dataset puliti (v3)
flussi = pd.read_csv("data/cleaning/flussi-sondrio-v3-clean.csv")
impianti = pd.read_csv("data/cleaning/impianti-sondrio-v3-clean.csv")

# 2. Filtra i 13 comuni con almeno un impianto funzionante e i soli mesi invernali (Dic–Apr)
codici_sci = impianti["CODICE_ISTAT"].unique()
df_inv = flussi[
    (flussi["Codice ISTAT"].isin(codici_sci)) &
    (flussi["Stagione_invernale"] == True)
].copy()

# 3. Assegna a ogni riga la stagione sciistica:
#    - Dicembre dell'anno t -> stagione t / (t+1)  (es. Dic 2019 -> "2019/20")
#    - Gen–Apr dell'anno t  -> stagione (t-1) / t  (es. Gen 2020 -> "2019/20")
anno_inizio = df_inv["Anno"].where(df_inv["Mese"] == "Dicembre", df_inv["Anno"] - 1)
df_inv["Stagione"] = (
    anno_inizio.astype(str) + "/" + (anno_inizio + 1).astype(str).str[-2:]
)

# 4. Esclude gli spezzoni iniziali e finali incompleti ("2018/19" ha solo Gen–Apr 2019; "2025/26" ha solo Dic 2025)
stagioni_complete = ["2019/20", "2020/21", "2021/22", "2022/23", "2023/24", "2024/25"]
df_stagioni = df_inv[df_inv["Stagione"].isin(stagioni_complete)].copy()

# Controllo di sicurezza: verifica che ogni stagione abbia esattamente 5 mesi per comune (13 * 5 = 65 righe)
print("Righe per stagione (attese 65):")
print(df_stagioni.groupby("Stagione").size())

# 5. Tabella 1: Totale complessivo dei 13 comuni sciistici per stagione
q3_totale = (
    df_stagioni.groupby("Stagione", as_index=False)["Presenze"]
    .sum()
    .rename(columns={"Presenze": "Presenze_totali_sci"})
)
print("\n=== TOTALE 13 COMUNI SCIISTICI PER STAGIONE ===")
print(q3_totale.to_string(index=False))


# Esporta il CSV pronto per Datawrapper o LibreOffice Calc
q3_gruppi.to_csv("q3_stagioni_sciistiche.csv", index=False)
```

### Dettagli metodologici da tenere a mente (utili per la Sezione 7)
* **Logica del calcolo:** con `anno_inizio = df_inv["Anno"].where(df_inv["Mese"] == "Dicembre", df_inv["Anno"] - 1)`, il mese di dicembre resta ancorato all'anno corrente mentre gennaio, febbraio, marzo e aprile scalano all'anno precedente, ricomponendo i 5 mesi consecutivi di ogni singolo inverno (Dic–Apr).
* **Perché escludere `2018/19` e `2025/26`:** il dataset inizia a gennaio 2019 e termina a dicembre 2025, quindi quelle due stagioni ai bordi hanno rispettivamente 4 mesi e 1 mese invece di 5. Scartarle evita falsi crolli visivi all'inizio e alla fine della linea (e andrà dichiarato esplicitamente nei *Limits*).
* **Scelta del grafico:** `q3_stagioni_sciistiche.csv` ti offre già sia le tre serie separate (`Livigno`, `Bormio`, `Other 11 ski municipalities`) sia la possibilità di sommarle per mostrare l'andamento complessivo su Datawrapper o LibreOffice Calc.

Esegui il codice nel notebook e incolla qui le due tabelle stampate: così vediamo subito com'è andato il rimbalzo post-2020/21 e decidiamo insieme come impostare le linee su Datawrapper!

# Question

Non mi convince molto questa divisione, perché così Valfurva e Valdidentro sono escluse. Forse potrei fare Livigno, Alta Valtellina (esclusa Livigno) e le altre: che dici?

# Answer

Ottima intuizione: ha molto più senso così, per tre motivi concreti:

1. **Non perdi poli importanti dell'Alta Valtellina:** Valfurva (~106k presenze/anno) e Valdidentro (~94k presenze/anno) pesano molto di più di tanti comprensori fuori valle, e unirle a Bormio (~228k) e Valdisotto (~60k) restituisce il peso reale del comprensorio dell'Alta Valtellina intorno a Bormio (~488k presenze invernali medie).
2. **Coerenza totale con Q1 e Q2:** nella Q2 hai già usato la suddivisione amministrativa ufficiale `COMUNITA_MONTANA == 'ALTA VALTELLINA'` per distinguere i comprensori distanti orientati ai soggiorni su più giorni dalle altre comunità montane. Riprendere esattamente la stessa categorizzazione (isolando Livigno solo perché fa scala a sé) crea un filo conduttore solido in tutto il report.
3. **Tre curve ben bilanciate per Datawrapper:** invece di avere una riga molto bassa per Bormio schiacciata tra Livigno e il totale degli altri 11 comuni, ottieni tre linee comparabili tra loro:
   * **Livigno** (~1,08M di presenze medie a stagione)
   * **Rest of Alta Valtellina** (Bormio, Valfurva, Valdidentro, Valdisotto — insieme ~488k presenze medie a stagione)
   * **Other 8 ski municipalities** (Aprica, Madesimo, Chiesa in Valmalenco, Campodolcino, Teglio, Lanzada, Piuro, Gerola Alta — insieme ~168k presenze medie a stagione)

### Codice aggiornato per generare il CSV con i tre gruppi

```python
# Mappa ufficiale dei comuni dell'Alta Valtellina (o join con cm_map del file raw v1)
codici_alta_valtellina = [14009, 14037, 14071, 14072, 14073]  # Bormio, Livigno, Valdidentro, Valdisotto, Valfurva

def assegna_gruppo(row):
    if row["Codice ISTAT"] == 14037:
        return "Livigno"
    elif row["Codice ISTAT"] in codici_alta_valtellina:
        return "Rest of Alta Valtellina (4 municipalities)"
    else:
        return "Other mountain communities (8 municipalities)"

df_stagioni["Gruppo"] = df_stagioni.apply(assegna_gruppo, axis=1)

q3_gruppi = (
    df_stagioni.pivot_table(
        index="Stagione",
        columns="Gruppo",
        values="Presenze",
        aggfunc="sum"
    )[[
        "Livigno",
        "Rest of Alta Valtellina (4 municipalities)",
        "Other mountain communities (8 municipalities)"
    ]]
    .reset_index()
)

print(q3_gruppi.to_string(index=False))
q3_gruppi.to_csv("q3_stagioni_sciistiche.csv", index=False)
```

Fai girare questo blocco e vediamo subito i numeri delle 6 stagioni (`2019/20` – `2024/25`) per i tre gruppi prima di caricare il CSV su Datawrapper!
