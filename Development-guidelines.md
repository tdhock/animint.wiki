## Firebug

Use FireFox with FireBug to debug the animint.js JavaScript code. 

- DOM tab: browse all the JavaScript plot data.
- HTML tab: see the correspondence between the HTML/SVG tags and the layout of items on the page. Also right click -> inspect element with firebug on anything onscreen to see its HTML.
- Script tab: insert breakpoints into the JavaScript code -- essential for debugging animint.js.
- Console tab: interactive shell for evaluating JavaScript code at the current breakpoint.

![firebug on animint](https://raw.githubusercontent.com/tdhock/animint-docs/master/firebug.png)

## The DOM tab

The "plot" object is where you can see a copy of the plot meta-data, and all the data downloaded so far for rendering purposes.

- Animation contains
  - variable, the selector variable used for animation.
  - ms, the number of milliseconds between each animation frame.
  - next, a map from current value to next value of the selector variable.
- Geoms is a map from geom names to a map of geom/layer characteristics, each of which has
  - aes, a map e.g. {"x":"percent", "clickSelects":"year"}.
  - chunk_order, nest_order, and subset_order are lists of variable names, which seem to be similar, but are used for different purposes, so please do not confuse them:
    - chunk_order is a list of selector names used to pull values when getting chunk ids out of the chunks map. For example chunk_order=["set.name"], Selectors["set.name"].selected="test", and chunks={"train":1, "test":2} means to look for chunk 2.
    - nest_order is a list of aes names used with the D3 nest operator https://github.com/mbostock/d3/wiki/Arrays#-nest, after downloading a chunk of data. Typically contains "group" for ribbons and lines.
    - subset_order is a list of aes names used to get downloaded data out of the data map. For example subset_order=["showSelected2"], aes={"showSelected2":"insert"}, Selectors.insert.selected="Virus2" and data={"geom15_text_insertScatter_chunk1246": {"Virus1":[...], "Virus2":[...]}}.
    - 