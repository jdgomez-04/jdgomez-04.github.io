# jdgomez-04.github.io

Julian Gomez's GIS and remote sensing portfolio. Live at https://jdgomez-04.github.io

Static site: index.html + img/. No build step.

To add a map: export it as a ~1600 px wide JPG into img/, then in index.html swap the matching dashed "Slot" div for a figure:
`<figure class="frame"><img src="img/NAME.jpg" loading="lazy" alt="What the map shows"><figcaption>Caption.</figcaption></figure>`
Delete any slot you don't fill.
