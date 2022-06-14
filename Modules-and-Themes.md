# Overview
The package of Omeka S doesn’t come with any modules, and only one theme, the default theme. 

* So there’s little overwriting that would happen.
* Generally, you take the modules folder (and subfolders) from your previous version and just carry them over to the new one.
* Updating the base or core is separate from updating the modules.
## Installation of Modules and Themes 
* The easiest way to install a module or a theme is to use the module "Easy Install". This lists "official" modules and themes, but also those found on the web in other areas (github ex).

## Updates- Procedure
* Test
* > Updates will be done on new branch on test, checked, then committed
* >
* Once merged into QA, will be merged to production

## Exclusions from GIT, on both test and production
* Themes 
* Modules
* Logs
## New Sites
* New sites on test site will not be added to GIT
* New Sites on Production will not be added to GIT
## Test Site vs. Production
* Many modules will be installed on test site, and not on Production
