### Quick start

**animint** provides three main functions for testing:

```r
tests_init()
tests_run()
tests_exit()
```

In general, `test_init()` will start up a "remote-controlled" web browser and a local file server. Both of these things are needed throughout the tests, so it's sensible to start them once, then `tests_exit()` once tests are finished. By default, `test_init()` will use [phantomjs](http://phantomjs.org/) as the web browser, but it may be desirable to use a non-headless browser (e.g., `tests_init("firefox")`) for interactive testing so you can watch what's happening.

### How does testing actually work?

Tests are designed to return informative messages in the case of failure (using the [testthat](http://adv-r.had.co.nz/Testing.html) testing framework). To understand these messages, one should have a rough understanding of what these tests are doing. Tests are designed to verify that both the [compiler](https://github.com/tdhock/animint/wiki/Compiler-details) and [renderer](https://github.com/tdhock/animint/wiki/Renderer-details) work as intended. 

Testing is relatively easy on the compiler side as we simply check whether the list returned by `animint2dir` contains what we expect. To test the renderer, we have to check whether the [DOM](http://en.wikipedia.org/wiki/Document_Object_Model) contains what we expect. To automate this process within R, we make use of a few tools. First, the [servr package](https://github.com/yihui/servr) creates a local file server running in a separate R session which serves various files created during the test (this extra session is killed upon exiting the test). Second, [RSelenium](https://github.com/johndharrison/RSelenium/) simulates user actions in a web browser and assists in obtaining source code of rendered visualizations. Since [Travis CI](https://travis-ci.org/) has support for phantomjs, we can use it to automatically test any changes pushed to GitHub.

### Writing tests

#### Reusable functions

We have a [collection of functions](https://github.com/tdhock/animint/blob/master/tests/testthat/functions.R) that are reused across the testing suite. For example, `animint2HTML()` is a wrapper around `animint2dir()` that adds the _rendered_ SVG/HTML to the function output. If you write tests, please try to understand and use these functions so we don't re-invent the wheel. 

#### Accessing the DOM

To access the DOM, simulate user behavior, and control the web browser that renders test plots, we reference a global object named `remDr`. This object is introduced to the global environment by `tests_init()` and is an instance of **RSelenium**'s [remoteDriver class](http://www.rdocumentation.org/packages/RSelenium/functions/remoteDriver-class). A good example of using `remDr` is the [`clickID()` function](https://github.com/tdhock/animint/blob/d27438df80c1a245744adea70dd1efe0a4216880/tests/testthat/functions.R#L21-L26). In this function, we use the `findElement` and `clickElement` methods to simulate a user click on an element with a certain ID.

#### Debugging workflow 1

When writing a new test, say 'test-new.R', I suggest this workflow:

```r
tests_init()
tests_run(filter = "new")
```

If the "new" tests fail, and you want to know why, inject a `browser()` at the point of interest in 'test-new.R', then do:

```r
devtools::load_all()
tests_run(filter = "new")
```

This will give you access to the testing environment. If you are using phantomjs, it may be useful to see what's happening with: `remDr$screenshot(display = TRUE)`

#### Debugging workflow 2

Start R in the animint/tests directory, then do
```r
library(testthat)
library(animint)
library(RSelenium)
tests_init("firefox")
setwd("testthat")
source("functions.R")
```
then execute whatever code you want in the test-*.R files.
