# Exercise 10
**Comunication plan**

## The plan

| Part | Audience: general readers / local journalism audience |
| :--- | :--- |
| **1. Audience** | Residents, visitors, and local readers in Lombardy (and the Province of Sondrio) with little or no statistical background. They read online or on a printed summary, scan headlines quickly, and need plain language and clear visual cues to grasp the story immediately. |
| **2. Message** | Winter ski tourism in the Province of Sondrio is heavily concentrated in Alta Valtellina (led by Livigno) and has surged well past pre pandemic levels since 2020/21. |
| **3. First seconds** | Each chart uses a declarative title that conveys the insight gained, rather than merely describing the data. Color is used to direct attention immediately: in the bar chart, only Livigno and Bormio are highlighted in blue, while the other municipalities remain dark gray; in the scatter plot, blue circles distinguish Alta Valtellina from the orange squares; and in the line chart, a dark teal line emphasizes the growth of Livigno in the post-pandemic period. |
| **4. Order** | **(1) Q1 Map (`q1-mappa.png`)** : show where winter stays are concentrated geographically across the province. **(2) Q1 Bar chart (`q1_barre_sondrio_after.png`)**: show the exact ranking and the scale of Livigno's lead. **(3) Q2 Scatter plot (`q2_scatter_sondrio-after.png`)**: explain how lift hourly capacity relates to overnight stays, contrasting Alta Valtellina with closer day-tripper resorts (Aprica, Madesimo). **(4) Q3 Line chart (`q3-after.png`)**: show how tourism changed over time (2019/20–2024/25), highlighting the 2020/21 COVID-19 drop and the strong rebound. |
| **5. Deeper layers** | **Footnotes & limits:** source and licence (Regione Lombardia, IODL 2.0), exclusion of day-trippers from overnight statistics, statistical confidentiality suppression by ISTAT for 6 municipalities (< 4 facilities), exclusion of Valdidentro in Q2 (missing `PORTATA_ORARIA`) and partial seasons (2018/19 and 2025/26) excluded in Q3. **Deeper still:** raw data, cleaning report, and reproducible code linked in the GitHub repository, plus full long descriptions under each chart in the PDF. |
| **6. Form** | A static PDF report |

## Checking my charts against the plan (step 3)

- **Colour and focus (aligned with part 3 & Exercise 11):** Highlighting only Livigno and Bormio in blue and setting the other municipalities to grey in the bar chart matches the headline message and resolves the contrast issue documented in Exercise 11.
- **Tool selection (aligned with part 4 & Exercise 7):** Earlier tests in RAWGraphs (Q2) and Flourish (Q3) were dropped because they offered less clarity for general readers (see Exercise 7).
