- Date : 15 Dec 2026
- Tool/Model : Gemini (Hydrogen)
- Fase : visualize
- Note: this conversation originally included screenshots of the Datawrapper chart, which are not embedded in this text export.

# Question

Ho caricato su Datawrapper un file (con le colonne Stagione, Livigno, Rest of Alta Valtellina (4 municipalities), Other mountain communities (8 municipalities)).
Così è giusto? Perché poi quando vado allo step successivo non mi compaiono le linee sul grafico.

# Answer

Sì, la tabella in Datawrapper è perfetta. Il motivo per cui non ti compaiono le linee nello step dipende quasi sicuramente da una di queste due impostazioni dentro Datawrapper:

1. **La colonna `Stagione` (colonna A) ha stringhe tipo `2019/20` (non date standard):**
   * Nel grafico *Lines*, Datawrapper cerca spesso una colonna di tipo *Date* sull'asse orizzontale; se la colonna A è riconosciuta come *Text* (`2019/20`), a volte non la seleziona automaticamente come asse X finché non la imposti tu.
   * **Come risolvere in *Visualize → Refine*:** vai nella sezione *Horizontal axis* e assicurati che sia selezionata la colonna `Stagione` come asse X (oppure cambia `2019/20` in `2020`, `2021`, `2022`, `2023`, `2024`, `2025` nella colonna A spiegando nel sottotitolo che ciascun anno indica la stagione sciistica conclusa in quell'anno, es. `2020` = `2019/20`).
2. **Verifica quali colonne sono selezionate per le linee (*Select columns*):**
   * Sempre in *3: Visualize → Refine* (in cima al pannello sinistro), controlla che tutte e tre le colonne numeriche (`Livigno`, `Rest of Alta Valtellina...`, `Other mountain communities...`) siano spuntate come serie da disegnare.

Prova prima a verificare *Horizontal axis → Stagione* in *Visualize*: se Datawrapper non disegna comunque le linee con lo slash `/`, sostituire `2019/20` con `2020...2025` risolve il problema all'istante.

# Question

Ho controllato le impostazion ima il grafico rimane vuoto.

# Answer

L'immagine mostra il motivo esatto per cui le linee non appaiono: in questo momento la scala dell'asse verticale (asse Y) è impostata con un massimo intorno a **`10`**, mentre i tuoi valori reali vanno da **`22.925`** a **`1.472.381`** (quindi le linee sono finite molto più in alto rispetto alla finestra del grafico!).

Per farle comparire subito in Datawrapper, vai nel pannello sinistro ***Visualize → Refine → Vertical axis*** e imposta:

* **Custom range (Min):** `0`
* **Custom range (Max):** lascialo vuoto (cancellando eventuale `10` scritto lì dentro) oppure imposta `1600000` (1,6 milioni).
* **Values format (vertical axis):** cambia da `1,000[.00]` a `1,000` (senza decimali).

Inoltre, già che sei lì, ricordati di sostituire il titolo segnaposto (*"The rise and fall of cigarette consumption..."*) e la fonte (*"National statistics, via Our World in Data"*) nella scheda ***Annotate***.

# Question

Risolto. Che ne pensi di questa prima bozza?

# Answer

Il grafico ora funziona davvero molto bene: le tre curve mostrano con immediatezza sia lo shock della stagione `2020/21` sia la crescita costante successiva, con le etichette dirette a destra ben leggibili e l'asse verticale che parte correttamente da zero.

### Due piccoli ritocchi visivi prima di esportarlo

* **Sistema il valore minimo del 2020/21:** al momento si legge solo il numero verde chiaro `22,925` sotto la linea in basso, mentre gli altri due punti minimi (`84,950` per Livigno e `70,178` per il resto dell'Alta Valtellina) non hanno l'etichetta visibile (probabilmente Datawrapper le nasconde per evitare sovrapposizioni). Puoi disattivare le etichette intermedie e lasciare solo i valori iniziali (`2019/20`) e finali (`2024/25`), aggiungendo invece un'annotazione testuale unica sul minimo del 2020/21 (es. `"2020/21: COVID-19 lift closures (-88% overall)"`).
* **Aggiorna la fonte nella tab *Annotate*:** sostituisci il segnaposto *National statistics, via Our World in Data* con `Regione Lombardia (dati.lombardia.it), IODL 2.0` e spunta *Hide "Get the data"* se non ti serve nel PDF.

### Proposte per Titolo e Sottotitolo (in inglese, coerenti con Q1 e Q2)

* **Opzione 1 — Diretta e focalizzata su crollo + crescita record (consigliata)**
  * **Title:** *After the 2020/21 lockdown drop, winter overnight stays surged well past pre-pandemic levels*
  * **Subtitle:** *Total winter overnight stays (Dec–Apr) across the 13 ski municipalities of the Province of Sondrio, by ski season (2019/20–2024/25)*
* **Opzione 2 — Mette in luce il ruolo trainante di Livigno**
  * **Title:** *Livigno led a strong post-pandemic rebound in winter overnight stays across Sondrio’s ski resorts*
  * **Subtitle:** *Cumulative winter overnight stays (Dec–Apr) by ski season in Livigno, the rest of Alta Valtellina, and other mountain communities*
* **Opzione 3 — Più sintetica e d'impatto**
  * **Title:** *Winter overnight stays rebounded sharply after 2020/21, driven by Alta Valtellina*
  * **Subtitle:** *Seasonal winter overnight stays (Dec–Apr) in the 13 ski municipalities of the Province of Sondrio, 2019/20 to 2024/25*

*(Nota per la Sezione 7: nei numeri si vede che rispetto al 2019/20 tutte e tre le aree hanno superato i livelli pre-COVID già dal 2022/23, con Livigno che cresce del **+67,9%** passando da `876.821` a `1.472.381` presenze, Rest of Alta Valtellina del **+54,4%** da `422.094` a `651.671`, e Other mountain communities del **+25,2%** da `164.673` a `206.166`.)*

# Question

Ho applicato il titolo, tolto le etichette sovrapposte al centro e aggiornato la fonte. Così va bene?


# Answer

Sì, così va benissimo: è pulito, ordinato, privo di numeri sovrapposti sul minimo del 2020/21 e racconta con chiarezza sia lo shock pandemico sia la forte crescita successiva trainata da Livigno.

Se vuoi renderlo davvero impeccabile prima di esportare il PNG definitivo per il PDF, ti segnalo solo due piccoli ritocchi facoltativi (richiedono 30 secondi nella tab *Annotate*):

1. **Aggiungi una breve annotazione testuale sul minimo del 2020/21:** al momento la caduta a "V" nel 2020/21 si vede benissimo, ma aggiungere una piccola etichetta di testo direttamente sopra o sotto la gola (es. `2020/21: COVID-19 lift closures`) rende il grafico 100% autoesplicativo anche per chi lo guarda senza leggere il testo.
2. **Distingui meglio le due tonalità di verde in basso:** *Rest of Alta Valtellina* (verde scuro) e *Other mountain communities* (verde acqua acceso) hanno una tonalità simile; se imposti l'arancione (`#d95f02`) su *Other mountain communities* — lo stesso colore usato nello scatter plot della Q2 — crei un filo conduttore cromatico immediato tra i grafici del report.


# Question

Ho aggiunto l'annotazione con la linea verticale rossa sul 2020/21, modificato la palette colori e lasciato solo i valori iniziali e finali sugli estremi. Meglio?


# Answer

Sì, molto meglio! Ora il grafico è chiarissimo e racconta tutta la storia a colpo d'occhio:

* L'annotazione **`COVID-19 lift closures`** con la linea rossa verticale spiega istantaneamente il crollo a "V" nella stagione `2020/21` senza dover aggiungere spiegazioni esterne.
* La gerarchia cromatica (**blu petrolio scuro** per *Livigno*, **azzurro medio** per *Rest of Alta Valtellina* e **verde acqua** per *Other mountain communities*) distingue nettamente le tre traiettorie e resta ben leggibile sia a schermo sia su carta.
* Le etichette dirette agli estremi (`2019/20` a sinistra e `2024/25` a destra) evitano qualsiasi affollamento al centro e permettono di calcolare subito lo scarto prima/dopo la pandemia.

Un unico micro-dettaglio prima dell'esportazione definitiva (se vuoi proprio la perfezione): nella scheda *Annotate* di Datawrapper puoi togliere il link *Get the data* dal footer (spuntando *Hide "Get the data"*) così nel PDF rimane solo la riga pulita `Source: Regione Lombardia, IODL 2.0 · Created with Datawrapper`.
