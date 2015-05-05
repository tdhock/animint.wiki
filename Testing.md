### Quick start

**animint** provides three main functions for testing:

```r
tests_init()
tests_run()
tests_exit()
```

In general, `test_init()` will start up a "remote-controlled" web browser and a local file server. Both of these things are needed throughout the tests, so it's sensible to start them once, then `tests_exit()` once tests are finished. By default, `test_init()` will use [phantomjs](http://phantomjs.org/) as the web browser, but it may be desirable to use a non-headless browser (e.g., `tests_init("firefox")`) for interactive testing so you can watch what's happening.

Tests adhere to the [testthat](http://adv-r.had.co.nz/Testing.html) framework and are automagically performed via [TravisCI](https://travis-ci.org/tdhock/animint) everytime we push to GitHub. If you want to simulate what TravisCI does, simply run `devtools::check("path/to/animint")`.

### What are we actually testing?

Tests are designed to verify that both the [compiler](https://github.com/tdhock/animint/wiki/Compiler-details) and [renderer](https://github.com/tdhock/animint/wiki/Renderer-details) work as intended. Testing is relatively easy on the compiler side as we simply check whether the list returned by `animint2dir()` contains what we expect. To test the renderer, we have to check whether the [DOM](http://en.wikipedia.org/wiki/Document_Object_Model) contains what we expect. To automate this process within R, we make use of a few tools. First, the [servr package](https://github.com/yihui/servr) creates a local file server running in a separate R session which serves various files created during the test (this extra session is killed upon exiting the test). Second, [RSelenium](https://github.com/johndharrison/RSelenium/) provides a way to render visualizations in different browsers, simulate user interactions, and obtain the resulting page source.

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


### Inspect test builds locally with wercker

#### Getting started

[wercker](http://wercker.com/) allows us to essentially pull down the testing environment and inspect it locally. Here I'll walk through how to pull down and inspect [this build](https://app.wercker.com/#buildstep/5547df39909f121c3a040996). First, you'll need to [install](http://devcenter.wercker.com/docs/cli/installing.html) the wercker command line tool and login to wercker.

```
wercker login
```

Next, pull download the build image.

```
wercker pull 5547df2c909f121c3a040943
```

Load the image into docker (this could take a while).

```
docker load -i repository.tar 
```

Check that your image is there.

```
docker images
```

```
REPOSITORY                       TAG                 IMAGE ID            CREATED             VIRTUAL SIZE
build-5547df2c909f121c3a040943   r-travis            3ab52601609b        37 minutes ago      1.852 GB
```

For some reason, I haven't had any luck using the `REPOSITORY` name to run the image, but using the `IMAGE ID` seems to work:

```
docker run -it --rm 3ab52601609b /bin/bash
```

#### Debugging inside the container

Now we're inside the testing environment (in other words, we're now inside the docker container). Note you can `exit` this container at any time. 

To ensure that tests run, you'll probably want to rename the package "source" to "animint" (otherwise animint tests might not work) and open R under animint's root path.

```
mv pipeline/source pipeline/animint
cd pipeline/animint
R
```

Next install animint's package dependencies, load animint, and run the tests. This should replicate the result you see on wercker (if not, I've made a mistake somewhere, so please let me know). 

```r
devtools::install_deps(dependencies = TRUE)
devtools::install_github("tdhock/ggplot2")
devtools::install()
setwd("tests"); source("testthat.R")
```

For debugging purposes, it's probably more convenient to use animint's test helper functions directly (instead of doing `setwd("tests"); source("testthat.R")`):

```r
library("animint")
library("RSelenium")
library("testthat")
tests_init()
# use the filter argument to just run the broken tests
tests_run(filter = "shiny")
```


### Cleaning up

After you've identified the issue, you'll want to `exit` the container, and stop it from running. After `exit`ing, you can see any running containers with:

```
docker ps -a
```

```
  CONTAINER ID        IMAGE                 COMMAND             CREATED             STATUS              PORTS                NAMES
  9c7b6a7fc235        3ab52601609b:latest   "/bin/bash"         3 hours ago         Up 3 hours          1410/tcp, 8787/tcp   cocky_bell  
```

Note you can return just the `CONTAINER ID`(s) with `docker ps -aq`. To stop all running containers do:

```
docker stop $(docker ps -aq)
```

Finally, if you want, you can remove the image with

```
docker rmi 3ab52601609b 
```
