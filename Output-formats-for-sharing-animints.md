An animint is a named list of ggplots and option lists. If `viz` is an animint, then it can be viewed in several ways:
- `animint2dir(viz)` makes a directory with files on your local filesystem.
- `animint2gist(viz)` posts a gist to your github account. Make sure to set `options(github.username="YOUR_USERNAME", github.password="YOUR_PASSWORD")` in your ~/.Rprofile.
- `structure(viz, class="animint")` can be used to show animints in Rmd documents, for example http://cpsievert.github.io/animint/worldPop/worldPop.html