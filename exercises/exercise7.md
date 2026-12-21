# Exercise 7
##  Log of my tests with tools

Before uploading data to an online tool: for RAWGraphs, the official website states that data are processed exclusively within the browser. As for Datawrapper, the data are sent to the service; the dataset's licence (IODL 2.0) permits reuse, provided I cite the source. In both cases, I checked their respective websites to see what can be exported under the free plan (an SVG file from RAWGraphs, and a PNG file from Datawrapper).

| Date | Tool or library | What I tried (chart and data) | Result (file) | Kept or dropped, and why |
|---|---|---|---|---|
| 19/12/2026 | Python (matplotlib) | Horizontal bar chart comparing the average annual winter overnight stays across the ski municipalities of the Province of Sondrio (Q1) | [q1_barre_sondrio.png](charts/q1_barre_sondrio.png) | Kept: full control over labels, colors, title, legend |
| 20/12/2026 | Datawrapper | Choropleth map of winter overnight stays across the Sondrio ski municipalities (Q1) | [q1-mappa.png](charts/q1-mappa.png) | Kept: clean layout, built-in color blindness control |
| 20/12/2026 | RAWGraphs | Scatter plot with Q2 dataset | [viz.png](charts/viz.png) | Dropped: there are no options to add or edit title, legend, source notes, or custom labels for the municipalities. Furthermore, the labels on the y-axis are cut off on the left side |
| 21/12/2026 | Python (matplotlib) | Scatter plot with Q2 dataset | [q2_scatter_sondrio.png](charts/q2_scatter_sondrio.png) | Kept: full control over log scales, custom label offsets, distinct marker shapes, and verified color contrast |
| 21/12/2026 | Flourish | Line chart with Q3 seasonal dataset | [Flourish-q3.png](charts/Flourish-q3.png) | Dropped: less control over value labels and an ineffective visual hierarchy |
| 21/12/2026 | Datawrapper | Line chart with Q3 seasonal dataset | [q3-lines.png](charts/q3-lines.png) | Kept: clean labeling at the start and end points, annotations using vertical reference lines, and a clear title and subtitle |

## Summary
6 tests: three tools or libraries (RAWGraphs, Datawrapper, matplotlib), in addition to sketching on paper.
For the project work, tests 1 and 4 (using matplotlib) and tests 2 and 6 (using Datawrapper) were retained—representing two different tools, as required by the course guidelines.

## Use of AI
Test 1: I asked Gemini to write the Matplotlib code to help me set a monochrome color scale for the bars in the chart (this is permitted, as it falls under the visualization phase). This instance is documented in the appendix dedicated to the use of generative AI within my project.
