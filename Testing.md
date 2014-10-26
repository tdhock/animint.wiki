Before submitting a pull request, you should check whether your changes pass [our tests](https://github.com/tdhock/animint/tree/master/tests). Tests can be run "non-interactively" with phantomjs "interactively" with Firefox. We've noticed that sometimes tests fail to run because a failure in the remote driver connection. In most cases, re-running the tests will solve that problem.

### Test with Firefox

To use Firefox as a browser when testing, enter the following in your R console:

```s
# assuming your working directory contains animint source code
devtools::load_all(); testthat::test_dir("tests")
```

This approach can be helpful when troubleshooting test errors, but is much slower than phantomjs.


### Test with phantomjs

To use phantomjs as a "browser" when testing, you'll have to use the command line, navigate to the directory containing animint source and run the following

```
R -e 'devtools::load_all(); testthat::test_dir("tests")'
```

TravisCI also uses phantomjs to perform the tests when you push commits to GitHub

### How does testing actually work?

Tests are designed to return informative messages in the case of failure (using the [testthat](http://adv-r.had.co.nz/Testing.html) testing framework). To understand these messages, one should have a high level understanding of what these tests are doing. Roughly speaking, tests are designed to verify that both the [compiler](https://github.com/tdhock/animint/wiki/Compiler-details) and [renderer](https://github.com/tdhock/animint/wiki/Renderer-details) work as intended. 

Testing is relatively easy on the compiler side as we simply check whether the list returned by `animint2dir` contains what we expect. To test the renderer, we have to check whether the [DOM](http://en.wikipedia.org/wiki/Document_Object_Model) contains what we expect. To automate this process within R, we make use of a few tools. First, the [servr package](https://github.com/yihui/servr) creates a local file server running in a separate R session which serves various files created during the test (this extra session is killed upon exiting the test). Second, [RSelenium](https://github.com/johndharrison/RSelenium/) calls [phantomjs](http://phantomjs.org/) to render the SVG visualizations in a [headless browser](http://blog.arhg.net/2009/10/what-is-headless-browser.html). Since [Travis CI](https://travis-ci.org/) has support for phantomjs, we can use it to automatically test any changes pushed to GitHub.