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
* **No red against green**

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
- **Colour is not the only way:** all municipalities are labelled on the map, and the legend shows the value scale. In addition, the companion bar chart (`q1_barre_sondrio_after.png`) provides every exact value.
- **No red against green:** the map uses a sequential monochromatic blue palette (light to dark) for the ski municipalities and light grey for municipalities without operational ski lifts.
- **Datawrapper built-in check:** tested using Datawrapper's colorblind check simulator (protanopia, deuteranopia, tritanopia, and grayscale). Result: the sequential palette stays monotonically ordered from light (low values) to dark (high values).

### 4. Alternative text
- **Short description:** choropleth map showing average annual winter overnight stays (Dec–Apr, 2019–2025) across the 13 ski municipalities of the Province of Sondrio.
- **Long description:** geographic distribution of average annual winter overnight stays (December to April, 2019–2025) across the 13 ski municipalities of the Province of Sondrio, Lombardy. Winter tourism is heavily concentrated in Alta Valtellina, in the northeastern part of the province, led by Livigno (1,081,726 average stays), Bormio (227,753), Valfurva (106,417), Valdidentro (93,666), and Valdisotto (60,164). Outside Alta Valtellina, smaller ski hubs include Aprica (52,423), Madesimo (43,365), Chiesa in Valmalenco (33,344), Campodolcino (15,530), Teglio (9,194), Lanzada (6,908), Piuro (3,309), and Gerola Alta (609). Municipalities shaded in grey have no operational ski lifts. *This long description is also included under the chart in the PDF, for every reader.*

### 5. What I changed after the check
- **Lightest ski municipalities (not changed):** I kept the very light shade for the municipalities with the lowest winter overnight stays even though it scores below 3:1 against white, in order to preserve the consistency of the sequential scale from light to dark. Every ski municipality is still clearly identified by its direct text label on the map, and the companion bar chart [q1-barre-sondrio-after](charts/q1_barre_sondrio_after.png) provides the exact values with high contrast.

## Chart 3

### 1. The chart
- File: [q2_scatter_sondrio.png](charts/q2_scatter_sondrio.png)
- Title: *Overnight stays rise with lift capacity, led by distant Alta Valtellina resorts*
- Before the check: ![Scatter plot of lift hourly capacity vs winter overnight stays across 12 Sondrio ski municipalities](charts/q2_scatter_sondrio.png)

### 2. Contrast
Tool: WebAIM Contrast Checker

| Pair (each part against the colour next to it) | Colours | Ratio | Reference (WCAG) | Result |
| :--- | :--- | :--- | :--- | :--- |
| Title and axis titles/ticks (text) on white | `#000000` on `#FFFFFF` | 21:1 | 4.5:1 for text | passes |
| Source / note footnote (text) on white | `#666666` on `#FFFFFF` | 5.74:1 | 4.5:1 for text | passes |
| Blue circles on white | `#084594` on `#FFFFFF` | 9.17:1 | 3:1 for graphical parts | passes |
| Orange circles on white | `#D95F02` on `#FFFFFF` | 3.75:1 | 3:1 for graphical parts | passes |

### 3. Colour-blind safety
- **Colour is not the only way (fixed):** The two groups are distinguished by **shape** as well as colour, and every municipality is directly labelled. 
- **No red against green:** The chart uses blue (`#084594`) and orange (`#d95f02`), a standard colour-blind-safe categorical pair.

### 4. Alternative text
- **Short description:** Log-log scatter plot comparing total ski lift hourly capacity (people/hour) and average annual winter overnight stays (Dec–Apr, 2019–2025) across 12 ski municipalities in the Province of Sondrio. Details below.
- **Long description:** Log-log scatter plot showing the positive relationship between total ski lift hourly capacity (x-axis, people per hour) and average annual winter overnight stays (y-axis, December to April, 2019–2025) across 12 ski municipalities in the Province of Sondrio. Municipalities in Alta Valtellina are shown as blue circles and other mountain communities as orange squares. Overall, resorts with greater lift capacity record more overnight stays. Alta Valtellina leads at the top right, headed by Livigno (1,081,726 average stays; 43,518 people/hour) and Bormio (227,753; 23,125), followed by Valfurva (106,417; 9,140) and Valdisotto (60,164; 4,928). Outside Alta Valtellina, the largest resorts are Aprica (52,423; 16,335), Madesimo (43,365; 13,160), and Chiesa in Valmalenco (33,344; 10,350), while smaller municipalities sit toward the bottom left down to Gerola Alta (609; 2,120). Valdidentro is excluded because all 5 of its operational lifts lack hourly capacity data. *This long description is also included under the chart in the PDF, for every reader.*

### 5. What I changed after the check
- **Marker shapes (fixed):** Originally both groups used circles (`#084594` and `#d95f02`). Because colour should never be the only way to distinguish categories, I changed the orange series ("Other mountain communities") to squares.

* After the fix: ![After](charts/q2_scatter_sondrio-after.png)


## Chart 4

### 1. The chart
- File: [q3-lines.png](charts/q3-lines.png)
- Title: *Overnight stays during the winter in the ski resorts of the province of Sondrio have increased drastically since the pandemic*
- Before the check: ![Multi-series line chart of total winter overnight stays by ski season from 2019/20 to 2024/25](charts/q3-lines.png)

### 2. Contrast
Tool: WebAIM Contrast Checker (WCAG 2.x thresholds: 4.5:1 for normal text; 3:1 for large text and essential graphical parts).

| Pair (each part against the colour next to it) | Colours | Ratio | Reference (WCAG) | Result |
| :--- | :--- | :--- | :--- | :--- |
| Title and subtitle (text) on white | `#000000` on `#FFFFFF` | 21:1 | 4.5:1 for text | passes |
| Axis tick labels and source footnote on white | `#666666` on `#FFFFFF` | 5.74:1 | 4.5:1 for text | passes |
| Livigno blue line and direct label on white | `#15607A` on `#FFFFFF` | 7.03:1 | 3:1 line / 4.5:1 text | passes |
| Rest of Alta Valtellina line and label (medium blue) on white | `#0083AD` on `#FFFFFF` | 4.32:1 | 3:1 line / 4.5:1 text | does not pass |
| Other mountain communities line and label (bright teal/green) on white | `#00DCA6` on `#FFFFFF` | 1.78:1 | 3:1 line / 4.5:1 text | does not pass |
| COVID-19 vertical annotation line and text (red) on white | `#C92C2C` on `#FFFFFF` | 5.41:1 | 3:1 line / 4.5:1 text | passes |

### 3. Colour-blind safety
- **Colour is not the only way:** Every line has its own direct label and exact value at both the start point (2019/20) and the end point (2024/25).
- **No red against green:** The three data series use distinct lightness levels in the blue/teal family, while red is reserved only for the vertical reference line.
- **Datawrapper built-in check:** Tested using Datawrapper's *Colorblind check* simulator (protanopia, deuteranopia, tritanopia, and grayscale). Result: the three lines remain distinct by vertical position, lightness, and direct labels in all simulations.

### 4. Alternative text
- **Short description:** Multi-series line chart showing total winter overnight stays (Dec–Apr) across the 13 ski municipalities of the Province of Sondrio over six ski seasons, from 2019/20 to 2024/25. Details below.
- **Long description:** Total winter overnight stays (December to April) from ski season 2019/20 to 2024/25, grouped into three series: Livigno, Rest of Alta Valtellina, and Other mountain communities. All three groups dropped sharply in the 2020/21 season due to COVID-19 lift closures, then rebounded strongly from 2021/22 onwards. Livigno shows the largest growth, rising from 876,821 stays in 2019/20 to 1,472,381 in 2024/25. Rest of Alta Valtellina grew from 422,094 in 2019/20 to 651,671 in 2024/25. Other mountain communities increased more modestly, from 164,673 in 2019/20 to 206,166 in 2024/25. *This long description is also included under the chart in the PDF, for every reader.*

### 5. What I changed after the check
- **changed colors for 'Rest of Alta Valtellina' and 'Other mountain communities':**
  - 'Rest of Alta Valtellina': becomes #0b7ba5, with contrast ratio 4.78:1
  - 'Other mountain communities': becomes #028269, with contrast ratio 4.77:1

* After the fix: ![After](charts/q3-after.png)
