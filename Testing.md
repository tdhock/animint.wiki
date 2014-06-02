## Testing overview

Tests are designed to return informative messages in the case of failure (using the [testthat](http://adv-r.had.co.nz/Testing.html) testing framework). To understand these messages, one should have a high level understanding of what these tests are doing. Roughly speaking, tests are designed to verify that both the [compiler](https://github.com/tdhock/animint/wiki/Compiler-details) and [renderer](https://github.com/tdhock/animint/wiki/Renderer-details) work as intended. 

Testing is relatively easy on the compiler side as we simply check whether the list returned by `gg2animint` contains what we expect. To test the renderer, we have to check whether the [DOM](http://en.wikipedia.org/wiki/Document_Object_Model) contains what we expect. To automate this process within R, we make use of a few tools. First, the [servr package](https://github.com/yihui/servr) creates a local file server running in a separate R session which serves various files created during the test (this extra session is killed upon exiting the test). Second, the [RSelenium package](https://github.com/johndharrison/RSelenium/) runs a [selenium server](http://docs.seleniumhq.org/) which allows us to perform [headless browser](http://blog.arhg.net/2009/10/what-is-headless-browser.html) testing of the DOM. For this reason, **a selenium server must be installed on your machine, so you should run `RSelenium::checkForServer()` before performing tests!**

## Running tests

Tests are located [here](https://github.com/tdhock/animint/tree/master/tests) and can be run in at least two different ways:

```s
devtools::check('path/to/animint')
```

Since `R CMD check` can take a while, you could also run just the testthat tests by doing

```s
devtools::install('~/R/animint') # path to the animint source code
  kill.other.R.processes <- function(){
    ps.cmd <- sprintf("ps -C R -o pid", ps.parameter)
    ps.lines <- system(ps.cmd, intern=TRUE)
    stopifnot(length(ps.lines) > 1)
    ps.table <- read.table(text=ps.lines, header=TRUE, colClasses="integer")
    pid <- ps.table$PID
    kill.pid <- pid[pid != Sys.getpid()]
    kill.cmd <- paste("kill", kill.pid)
    system(kill.cmd)
  }
  kill.java.processes <- function(){
    system("pkill java")
  }
kill.other.R.processes()
kill.java.processes()
setwd(system.file("tests", package = "animint"))
source("testthat.R")
```

One should be able to run all tests via the code below, but in practice the tests/animation.R code will hang if servr is install, and the tests/testthat.R code will produce an error if servr is not installed.

```s
devtools::install('path/to/animint') # First install any changes you've made
setwd(system.file("tests", package = "animint"))
for (i in Sys.glob("*.R")){
  print(paste("Running:", i))
  source(system.file("tests", i, package = "animint"))
}
```