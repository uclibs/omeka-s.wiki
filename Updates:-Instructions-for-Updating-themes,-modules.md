
# Check latest version of themes vs installed theme versions  (https://omeka.org/s/themes/)
# On Production: test for added CSS to any theme!
## Modules/Themes - To Update
* Note that to update a theme, cannot use Easy Admin, as it shows the old install, and will not let you install the new from this page. 

* login to omekatest
* sudo su - apache
* cd omekas directory
* git status
* create new git branch for this update
* git status
* git checkout -newbranch
* delete previous backup directory
* cd themes directory
* make backup on server of current directory (`cp -R modules modules_backup`- ie make copy of modules called modules_backup)
* repeat (above) for themes
* go to download pages https://omeka.org/s/themes/ or /modules
* copy download link
* in themes directory: `wget <download location>`
* unzip file `unzip <filename>`
* delete zip file
* git status 
* repeat wget, unzip, delete as needed
* check theme in application (all settings saved?)
* can do a git commit of either module or theme update, then move on to the other.
**git commit -m "Updated themes"
**New**
**New**
*- note that in some cases, you have to rename the folder. For example  Omeka-S-module-EasyAdmin-master had to be renamed to EasyAdmin to avoid the "Omeka-S-module-EasyAdmin-master/module  cannot be found" error. In some modules, the name to rename the module is in the readme file of the module. " Example: "Uncompress files and rename module folder `Generic`."

* de-activate module to be updated (do not deactivate all)
* rename module folder (append BU to module folder via -CLI)
* go to Easy Admin 
* upload new module version
* install
* activate or 
* Upgrade
* if update fails, rename the BU module created above and restore old version
* if successful, delete <modulename>BU directory

**From manual (https://omeka.org/s/docs/user-manual/sites/site_theme/):
`On the Omeka S installation dashboard, go to a Site, then to the Themes page, and verify that you are seeing the new version of the theme.`
`Check to be sure your settings have been preserved and there are no errors. After this, you can safely delete the old theme folder that you saved to your computer.`
`To uninstall a theme, simply delete the folder from the /themes directory in your Omeka S installation. All settings on that theme, from all sites, are saved elsewhere and will not be deleted. This means you can reinstall the theme again at a later date and recover your settings.`



# Omeka S Application
*Review status in December and Summer to insure up to date on versions. If security releases are needed, do asap
*Plan major updates for December and after Spring Quarter
*Schedule and then complete Change Mngmt form

# Modules
*Modules should be part of major application updates, unless needed for a specific project
*Insure compatibility with current version of Application
*Some modules may not be "upgradable" during certain times of the year, work with exhibit owner to decide on best way forward.
*Security issues with modules should be updated asap. 

# Themes
*Like Modules, Themes should be updated when the application itself is updated
*Special care is needed to review any CSS customizations for exhibits, and to insure the customizations are backed up when updating a theme.
*Security issues with themes should be updated asap. 