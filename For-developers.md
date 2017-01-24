
# How to work with git and the unit test structure. 

You should only push changes to GitHub if you are very sure they are OK, because you might otherwise break code of other people. For larger things, create a new branch. For smaller things, do the following

* change1 -> local commit
* change2 -> local commit
* ...
* changeX -> local commit

If you are done, run a local check (in RStudio, run check, this will rebuild the package, vignette, and run unit tests)

If everything is fine, push to GitHub

-> this will trigger the Travis-CI checks, which will again re-build the package, vignette, and run unit tests on Linux with different R versions. Check if your changes break anything here https://travis-ci.org/florianhartig/BayesianTools

===

For CRAN commits run additional CRAN checklist