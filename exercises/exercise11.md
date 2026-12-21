# Exercise 11

## Chart 1

### 1. The chart
* File: [q1_barre_sondrio.png](charts/q1_barre_sondrio.png)
* Title: *Livigno dominates winter stays, nearly five times ahead of Bormio*
* Before the check: ![Before](charts/q1_barre_sondrio.png)

### 2. Contrast
Tool: WebAIM Contrast Checker

| Pair (each part against the colour next to it) | Colours | Ratio | Reference (WCAG) | Result |
| :--- | :--- | :--- | :--- | :--- |
| Title, axis labels, municipality names and bar values (text) on white | `#000000` on `#FFFFFF` | 21:1 | 4.5:1 for text | passes |
| Source/tool footnote (text) on white | `#666666` on `#FFFFFF` | 5.74:1 | 4.5:1 for text | passes |
| Darkest bar (Livigno) on white | `#08306b` on `#FFFFFF` | 12.76:1 | 3:1 for graphical parts | passes |
| Medium blue (Bormio) on white | `#0c569e` on `#FFFFFF` | 7.39:1 | 3:1 for graphical parts | passes |
| Lightest bar (Gerola Alta / Piuro) on white | `#e8f5e9` on `#FFFFFF` | 1.12:1 | 3:1 for graphical parts | does not pass |
| Vertical dashed gridlines on white | `#444444` on `#FFFFFF` | 9.73:1 | Not needed | passes |

### 3. Colour-blind safety
* **Colour is not the only way:** every municipality is identified by its direct text label on the left, its exact numerical value at the end of the bar, and bar length starting from zero. Even in black and white, all values and rankings remain fully readable.
* **No red against green **

### 4. Alternative text
* **Short description:** horizontal bar chart comparing average annual winter overnight stays (Dec–Apr, 2019–2025) across the 13 ski municipalities of the Province of Sondrio. Details below.
* **Long description:** Average annual winter overnight stays (December to April, 2019–2025) across the 13 ski municipalities in the Province of Sondrio, sorted from highest to lowest. Livigno leads by a wide margin with 1,081,726 average stays, nearly five times ahead of second-placed Bormio (227,753). They are followed by Valfurva (106,417), Valdidentro (93,666), Valdisotto (60,164), Aprica (52,423), Madesimo (43,365), Chiesa in Valmalenco (33,344), Campodolcino (15,530), Teglio (9,194), Lanzada (6,908), Piuro (3,309), and Gerola Alta (609). *This long description is also included under the chart in the PDF, for every reader.*

### 5. What I changed after the check
* **Lightest bars (fixed):** the lightest colour of the original sequential palette (`#e8f5e9`, 1.12:1) did not meet the 3:1 contrast threshold against white. To fix this, I switched to highlighting only Livigno (dark blue, `#08306b`) and Bormio (medium blue, `#0c569e`), while setting all remaining municipalities to dark grey (`#666666`, which passes with 5.74:1 on white).

* After the fix: ![After](charts/q1_barre_sondrio_after.png)


## Chart 2

### 1. The chart
* File: [q1-mappa.png](charts/q1-mappa.png)
* Title: *Alta Valtellina dominates winter overnight stays across Sondrio's ski municipalities*
* Before the check: ![Choropleth map of winter overnight stays across Sondrio's ski municipalities](charts/q1-mappa.png)

### 2. Contrast
Tool: WebAIM Contrast Checker

| Pair (each part against the colour next to it) | Colours | Ratio | Reference (WCAG) | Result |
| :--- | :--- | :--- | :--- | :--- |
| Title (text), subtitle, legend and municipality labels on map on white | `#000000` on `#FFFFFF` | 21:1 | 4.5:1 for text | passes |
| Source / notes footnote on white | `#444444` on `#FFFFFF` | 9.73:1 | 4.5:1 for text | passes |
| Darkest municipality (Livigno) on white | `#254B8C` on `#FFFFFF` | 8.52:1 | 3:1 for graphical parts | passes |
| Lightest ski municipality on white | `#F0F9E8` on `#FFFFFF` | 1.08:1 | 3:1 for graphical parts | does not pass |

### 3. Colour-blind safety
- **Colour is not the only way:** all 13 ski municipalities are directly labelled on the map (with leader lines for smaller ones such as Campodolcino and Valdisotto), and the legend shows the value scale. In addition, the companion bar chart (`q1_barre_sondrio_after.png`) provides every exact value.
- **No red against green:** the map uses a sequential monochromatic blue palette (light to dark) for the ski municipalities and light grey for municipalities without operational ski lifts.
- **Datawrapper built-in check:** tested using Datawrapper's Colorblind check simulator (protanopia, deuteranopia, tritanopia, and grayscale). Result: the sequential palette stays monotonically ordered from light (low values) to dark (high values), and all non-ski municipalities remain clearly separated by their diagonal hatching pattern and direct labels.

### 4. Alternative text
- **Short description:** choropleth map showing average annual winter overnight stays (Dec–Apr, 2019–2025) across the 13 ski municipalities of the Province of Sondrio. Details below.
- **Long description:** geographic distribution of average annual winter overnight stays (December to April, 2019–2025) across the 13 ski municipalities of the Province of Sondrio, Lombardy. Winter tourism is heavily concentrated in Alta Valtellina, in the northeastern part of the province, led by Livigno (1,081,726 average stays), Bormio (227,753), Valfurva (106,417), Valdidentro (93,666), and Valdisotto (60,164). Outside Alta Valtellina, smaller ski hubs include Aprica (52,423), Madesimo (43,365), Chiesa in Valmalenco (33,344), Campodolcino (15,530), Teglio (9,194), Lanzada (6,908), Piuro (3,309), and Gerola Alta (609). Municipalities shaded in grey have no operational ski lifts (note: 6 municipalities are obscured by ISTAT statistical confidentiality for having fewer than 4 accommodation facilities). *This long description is also included under the chart in the PDF, for every reader.*

### 5. What I changed after the check
- **Lightest ski municipalities (not changed):** I kept the very light shade for the municipalities with the lowest winter overnight stays (such as Gerola Alta) even though it scores below 3:1 against white, in order to preserve the consistency of the sequential scale from light (low values) to dark (high values). Every ski municipality is still clearly identified by its direct text label on the map, and the companion bar chart [q1-barre-sondrio-after](charts/q1_barre_sondrio_after.png) provides the exact values with high contrast.

