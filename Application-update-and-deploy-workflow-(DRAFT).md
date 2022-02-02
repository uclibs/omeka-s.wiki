### On libappstest.libraries.uc.edu
1. `cd /var/www/omekas`
1. `git checkout qa`
1. `git pull`
1. Make our Omeka (file) changes (version upgrade, new module, new theme)
  * Upgrades
    * Review the changes in the new version
    * Download source files from https://github.com/omeka/omeka-s/releases
    * Run our custom upgrade script (to be created)
    * Might need to upgrade modules or themes as well
1. Verify the changes work on libappstest
1. Commit changes to git: `git add .`, `git commit -m "Upgrade to version x.x.x"`
1. `git push origin qa`

### Change Management
1. Submit change request
1. Get approval

### On libapps.libraries.uc.edu
1. Back up the /var/www/omekas
1. `cd /var/www/omekas`
1. `git checkout production`
1. `git pull`
1. `git merge qa`
1. In Omeka S, activate any new themes, modules, etc.
1. Verify everything works

### How to back out
1. Restore the backup file