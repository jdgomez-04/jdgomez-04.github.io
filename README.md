# Julian Gomez GIS portfolio

Static site: index.html + img/. No build step.

## Fill the slots (main PC)
Dashed "Slot" boxes mark where maps go. For each one:
1. Export the map as JPG, about 1600 px wide (ArcGIS Pro: Share > Export Layout, JPG, 150 dpi).
2. Save it in img/ with the file name the slot names.
3. Replace the slot's <div class="slot">...</div> with:
   <figure class="frame"><img src="img/NAME.jpg" loading="lazy" alt="WHAT THE MAP SHOWS"><figcaption>One-line caption.</figcaption></figure>
Delete any slot you don't fill before going public.

## Host on GitHub Pages (free)
1. Create a public repo named jdgomez-04.github.io.
2. Upload index.html and the img/ folder.
3. Settings > Pages > Deploy from branch: main, / (root).
4. Live at https://jdgomez-04.github.io in a minute or two. Add it to LinkedIn (Contact info + Featured) and to your resume header.
