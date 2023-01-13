# Overview
The package of Omeka S doesn’t come with any modules, and only one theme, the default theme. 

* In general, content is not included in GIT. This includes modules and themes.This insures content is not overwritten. 

## Installation of Modules and Themes 
* Generally,we take the modules folder (and subfolders) from your previous version and just carry them over to the new one.
* The modules and themes directory will be backed up before each update. 
* Updating the base or core is separate from updating the modules.
* The easiest way to install a module or a theme is to use the module "Easy Install". This lists "official" modules and themes, but also those found on the web in other areas (github ex).
* Modules and Themes are not included in GIT.
## Test Site vs. Production
* Many modules will be installed on test site, and not on Production
## Update Module/Theme Procedure
* Updates should be done within Omeka S using in- application tools
## Git Procedures
1. `sudo su - apache`
1. `cd /var/www/omekas`
1. `git checkout qa`
1. `git pull`
1. `git checkout -b modulechanges` (if already created, omit -b)
1. `git add .`
1. `git status` (check for all green)
1. `git commit -m "remove unneeded modules"`
1. `git status`
1. `git push origin modulechanges`
1. `authenticate`
1. `go to github.com and create a PR for modules changes branch`
1. `(as long as PR is ok,  I can merge PR)`
1. `git checkout qa` (until next upgrade branch)`
1. `git pull origin qa` (update the files on the server)`
1. `(see creating change request on wiki page...)`



