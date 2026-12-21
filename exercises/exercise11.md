# Exercise 11

## Chart 1

### 1. The chart
* File: [q1_barre_sondrio.png](charts/q1_barre_sondrio.png)
* Title: *Livigno dominates winter stays, nearly five times ahead of Bormio*

### 2. Contrast
Tool: WebAIM Contrast Checker

| Pair (each part against the colour next to it) | Colours | Ratio | Reference (WCAG) | Result |
| :--- | :--- | :--- | :--- | :--- |
| Title, axis labels, municipality names and bar values (text) on white | `#000000` on `#FFFFFF` | 21:1 | 4.5:1 for text | passes |
| Source/tool footnote (text) on white | `#666666` on `#FFFFFF` | 5.74:1 | 4.5:1 for text | passes |
| Darkest bar (Livigno) on white | `#08306b` on `#FFFFFF` | 12.76:1 | 3:1 for graphical parts | passes |
| Medium blue (Bormio) on white | `#08306b` on `#FFFFFF` | 7.39:1 | 3:1 for graphical parts | passes |
| Lightest bar (Gerola Alta / Piuro) on white | `#e8f5e9` on `#FFFFFF` | 1.12:1 | 3:1 for graphical parts | does not pass |
| Vertical dashed gridlines on white | `#444444` on `#FFFFFF` | 9.73:1 | Not needed | passes |

### 3. Colour-blind safety
* **Colour is not the only way:** every municipality is identified by its direct text label on the left, its exact numerical value at the end of the bar, and bar length starting from zero. Even in black and white, all values and rankings remain fully readable.
* **No red against green:** the chart uses a sequential monochromatic blue/teal palette from dark (highest values) to light (lowest values).

### 4. Alternative text
* **Short description:** horizontal bar chart comparing average annual winter overnight stays (Dec–Apr, 2019–2025) across the 13 ski municipalities of the Province of Sondrio. Details below.
* **Long description:** average annual winter overnight stays (December to April, 2019–2025) across the 13 ski municipalities in the Province of Sondrio, sorted from highest to lowest. Livigno leads by a wide margin with 1081726 avarege stays, nearly five times ahead of second-placed Bormio (227753). They are followed by Valfurva (106417), Valdidentro (93666), Valdisotto (60164), Aprica (52423), Madesimo (43365), Chiesa in Valmalenco (33344), Campodolcino (15530), Teglio (9194), Lanzada (6908), Piuro (3309), and Gerola Alta (609). *This long description is also included under the chart in the PDF, for every reader.*

### 5. What I changed after the check
* **Lightest bars (fixed):** the lightest colour of the original sequential palette did not meet the 3:1 contrast threshold against white. To fix this, I switched to highlighting only Livigno (dark blue, #08306b) and Bormio (medium blue, #0c569e), while setting all remaining municipalities to dark grey (#666666, which passes 3:1 on white).

* | Before the check | After the fix |
| :---: | :---: |
| ![Before](charts/q1_barre_sondrio.png) | ![After](charts/q1_barre_sondrio_after.png) |
