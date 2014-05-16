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

## Detailed discussion of package design

Before contributing to animint, you should first read about its design. There are two main components, which have separate wiki pages that explain their details:
- The [compiler](Compiler details) is written in R code.
- The [renderer](Renderer details) is written in JavaScript code.

## Documenting the package

We use roxygen2, so before checking or testing the package please run

```r
devtools::document(clean = FALSE)
```

## Testing the package

After contributing code, you should write a test in tests/testthat using [testthat](http://adv-r.had.co.nz/Testing.html). Then you should run the following R code in the animint package directory to run the package tests

```r
library(testthat)
library(animint)
auto_test("R", "tests/testthat")
```

As of 15 May 2014, there are many tests that do not pass, with errors such as

```
  h. Failure(@test-text.R#20): text may contain commas and parentheses -----------
  html does not match 'Yemen, Rep.'. Actual value: "TODO: figure out how to run the JavaScript in html.file outside a web browser"
  
  i. Failure(@test-text.R#21): text may contain commas and parentheses -----------
  html does not match 'Virgin Islands (U.S.)'. Actual value: "TODO: figure out how to run the JavaScript in html.file outside a web browser"
```

These errors result from test code that assumes the existence of animint2HTML(), such as

```r
test_that("text may contain commas and parentheses", {
  html <- animint2HTML(viz)
  expect_match(html, "Bahamas, The")
  expect_match(html, "Yemen, Rep.")
  expect_match(html, "Virgin Islands (U.S.)")
})
```

Since animint2HTML is currently implemented with just a stub that returns a constant text string, these errors can be safely ignored. Eventually we should use node or some other JavaScript engine to implement the applyJS function in tests.R so these tests will pass (see links in NEWS file).