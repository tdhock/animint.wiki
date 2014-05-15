## Animint paper

Susan VanderPlas and Toby Dylan Hocking wrote an [8-page conference paper](https://github.com/tdhock/animint-paper/blob/master/HOCKING-animint.pdf?raw=true) in March 2014. If you would like to contribute code to animint, please read the paper first to get an overview of the package. It explains:
- the purpose of animint: make it easy to design interactive animations.
- the clickSelects and showSelected keywords which permit interactivity.
- the design of the animint package.
- the advantages and disadvantages of animint compared to other interactive data viz libraries.

## TODOs

If you would like to contribute to animint, please read the TODO list at top of the [NEWS](https://github.com/tdhock/animint/blob/master/NEWS) file. They are categorized:

- BUG: things which used to work but have stopped working. Tests should be added to prevent these. For example at one point in 2013, animint rendered the correct number of legend entries for the WorldBank viz, but in the beginning of 2014 animint rendered too many legend entries. 
- GGPLOT: things which ggplot2 supports but animint does not yet support. For example facets, coord_equal.
- DSL: changes to the animint domain-specific language (DSL) which would allow interactive/animated features. These involve changes to how we define the ggplots, and how the compiler works. For example custom alpha/color/etc for selected geoms, using selected.alpha/selected.color/etc aesthetics.
- EXAMPLE: examples to show off animint features, which should affect neither the compiler nor renderer. For example the pirates data set.
- RENDER: changes to the JavaScript rendering code which would result in better interactive plots, without having to change the definition of the ggplots. For example rendering a selection widget for every selection variable.
- OUTPUT: different output formats for viewing/sharing an interactive animation. For example, animint2knitr(L) could be used in an Rmd file which could be converted via knitr::knit2HTML to a web page with R code and interactive animations.
- OPTIMIZATION: things which are currently supported, but with an implementation that could be improved in terms of render/compile speed, disk usage, memory, etc. Typically these optimizations are not really noticed for small data sets, but make it easier to visualize large data sets. For example, can we gzip the TSV plot data files to reduce disk space and download times?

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
  - types, a map from aes names to animint variable types, e.g. {"fill":"rgb", "xmin":"numeric"}.
  - classed is the same as the geom name, e.g. "geom2_scatter_point"
  - chunk_order, nest_order, and subset_order are arrays of variable names, which seem to be similar, but are used for different purposes, so please do not confuse them:
    - chunk_order is a list of selector names used to pull values when getting chunk ids out of the chunks map. For example chunk_order=["set.name"], Selectors["set.name"].selected="test", and chunks={"train":1, "test":2} means to look for chunk 2.
    - nest_order is a list of aes names used with the [D3 nest operator](https://github.com/mbostock/d3/wiki/Arrays#-nest). This is only used right after downloading a chunk of data, before storing the chunk in data. Typically it contains "group" for ribbons and lines.
    - subset_order is a list of aes names used to get downloaded data out of the data map. For example subset_order=["showSelected2"], aes={"showSelected2":"insert"}, Selectors.insert.selected="Virus2" and data={"geom15_text_insertScatter_chunk1246": {"Virus1":[...], "Virus2":[...]}}.
  - chunks is a recursive map of selector values to integer chunk ids. the relevant selector variables are defined by chunk_order.
  - data is a map of chunk file names to arrays of data to plot. the relevant selector variables are defined by subset_order.
  - nextgeom defines the geom to draw after this geom.
  - params is a map with data-independant but layer/geom-specific characteristics, e.g. {"color":"grey", "size":10}.
  - select_style is either "opacity" or "stroke" and it designates how to show the current selection, but it is DEPRECATED and we should work to remove it as soon as possible. The [NEWS](https://github.com/tdhock/animint/blob/master/NEWS) file describes the replacement: e.g. geom_rect(selected.color="blue") or geom_point(selected.alpha=0.55) which gives the designer much more control.
  - Some info about the download status to show in a summary table:
    - download_status is a map of chunk file names to download status strings.
    - total is an integer which is the total number of chunks that can be downloaded, useful for the download status table.
    - tr is a [D3 selection](https://github.com/mbostock/d3/wiki/API-Reference#selections) for the relevant row of the download status table.
- Widgets is a map containing non-data non-plot user interface Widgets.
  - loading is the download status table.
  - there eventually should be other stuff here when we implement drop-down menus for each selector.
- Selectors is a map from selector variable names to a map of
  - selected is the currently selected value.
  - geoms is an array of geom names to update after the value of this selector changes.
- SVGs is a map from geom names to SVG elements -- why don't we put this under Geoms? Because they are necessary in the beginning when the plot is constructed.
- Plots is a map from plot names to a map of plot-specific data:
  - axis is a map of data used to draw the axes.
  - geoms is an array of geom names used in this plot.
  - legend is a map from legend name to a map of data used to draw that legend.
  - options is a map of plot-specific options e.g. {"width":300}.
  - title is a string, the title to display above the plot.
- element is the HTML element to which we add all the animint plot elements. Usually this is a div.
