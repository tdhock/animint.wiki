Before submitting a pull request, you should check whether your changes pass [our tests](https://github.com/tdhock/animint/tree/master/tests). For convenience, **animint** provides a function -- `animint::run_tests()` -- that can run **animint** tests in different browsers. For details/examples, see the help page `help(run_tests, package = 'animint')`


### Known testing Issues

Testing requires several background processes that we attempt to kill upon exiting testing. If the tests exit in a non-standard way (such as invoking a `browser()` during tests and manually `Q`uitting), then process(es) might not exit properly. In that case, you might see something like:

```r
> run_tests()

Undefined error in RCurl call.
Error in queryRD(paste0(serverURL, "/session"), "POST", qdata = toJSON(serverOpts)) : 
    Calls: <Anonymous> -> <Anonymous> -> queryRD
```

If you see this error, try doing `run_tests()` again. If that doesn't work, you may need to kill processes manually. In that case, feel free to [post an issue](https://github.com/tdhock/animint/issues) and we'll be glad to help.

### How does testing actually work?

Tests are designed to return informative messages in the case of failure (using the [testthat](http://adv-r.had.co.nz/Testing.html) testing framework). To understand these messages, one should have a rough understanding of what these tests are doing. Tests are designed to verify that both the [compiler](https://github.com/tdhock/animint/wiki/Compiler-details) and [renderer](https://github.com/tdhock/animint/wiki/Renderer-details) work as intended. 

Testing is relatively easy on the compiler side as we simply check whether the list returned by `animint2dir` contains what we expect. To test the renderer, we have to check whether the [DOM](http://en.wikipedia.org/wiki/Document_Object_Model) contains what we expect. To automate this process within R, we make use of a few tools. First, the [servr package](https://github.com/yihui/servr) creates a local file server running in a separate R session which serves various files created during the test (this extra session is killed upon exiting the test). Second, [RSelenium](https://github.com/johndharrison/RSelenium/) simulates user actions in a web browser and assists in obtaining source code of rendered visualizations. Since [Travis CI](https://travis-ci.org/) has support for phantomjs, we can use it to automatically test any changes pushed to GitHub.