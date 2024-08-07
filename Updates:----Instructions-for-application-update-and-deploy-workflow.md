# Update Procedure
## Notes
* All updates, other than content related, will go through change management process at UCit. 
* Exclusions from GIT, on both test and production:
* > Logs

## Begin- On libappstest.libraries.uc.edu
### Generate BackUps
1. login to libappstest via ssh
1. Deactivate all modules in Omeka S admin interface
1. Keep one backup before current
1. Backup - Files (from source - all files): 
1. cd /var/www; 
1. tar -czf ~/omekas-files-backup-_**yyymmdd**_.tar.gz omekas (puts the file in your home directory). 
1. Check backup has run successfully
1. Database Backup (be sure this is only on one line): `mysqldump -h <host.url> -u <user> -p <database name> > ~/omekas-db-backup-yyyymmdd.mysql` 
1. Resulting file backup file location: ./haitzlm/omekas-files-backup-20230309.tar.gz

### Git Procedure 
1. `sudo su - apache`
(now in apache home directory, so need to:)
1. `cd /var/www/omekas`
1. `git checkout qa`
1. `git pull`
1. `(check omeka s for latest version, then modify following line accordingly)
1. `**Create new branch:** git checkout -b upgrade-3-1-1` (if already created, omit -b)
1. Go to https://omeka.org/s/download/ and copy the download button link (be sure to get link version without site tracking code appended)
1. `cd /tmp`
1. `wget <copied link>`
1. `unzip filename.zip`
1. `rm -rf /tmp/omeka-s/config` (Remove the config directory so we don't overwrite our custom config)
1. `cp -R /tmp/omeka-s/* /var/www/omekas/`
1. `cd /var/www/omekas`
1. `git status` (to see what files have changed)
1. `git checkout config/local.config.php` (Restore the config/local.config.php file)
1. **Restore the database.ini file**
1. Use `git add` to stage all of the modified files
1. `git commit -m "Upgrade to 3.1.1"`
1. `git push origin upgrade-3-1-1`
1. Create the pull request on GitHub and review the changes
    * Review the changes in the new version

1. Might need to upgrade modules or themes as well
1. Verify the changes work on libappstest
1. Commit changes to git: `git add .`, `git commit -m "Upgrade to version x.x.x"`
1. `git push origin upgrade-3-1-1`
1. Create a pull request to merge update branch into qa branch
1. Review and merge pull request
1. `git checkout qa` (until next upgrade branch)
1. `git pull origin qa` (update the files on the server)
1. reactivate all modules on test to insure compatibility. 


### Change Management
1. Submit change request
1. Get approval
1. Use/create templates for test and backout plan.
1. Notify stakeholders


### Push Updates to Production (libapps.libraries.uc.edu:  
1. Login to libapps.libraries.uc.edu
1. Deactivate all modules in Omeka S admin interface
1. Set apache user as owner of all Omeka files: `sudo chown -R apache:apache /var/www/omekas`
1. Switch to apache user: `sudo su - apache`
1. Back up the /var/www/omekas directory: `cd /var/www; tar -czf /var/www/backups/omekas-files-backup-yyymmdd.tar.gz omekas`
1. Back up the database: `mysqldump -h <host.url> -u <user> -p <database name> > /var/www/backups/omekas-db-backup-yyyymmdd.mysql`
1. Check for modified files: `cd /var/www/omekas; git status`
1. Backup any modified files and resolve changes
1. On GitHub.com, create a pull request to merge the qa branch into the production branch.
1. `git checkout -f production`
1. `git pull`
1. **Go to page such as :https://libapps.libraries.uc.edu/sites/admin/site if the "update database button is not showing!!**
1. Go to https://libapps.libraries.uc.edu/sites and click the "Update database" button
1. Re-activate any new modules, check themes, etc. 
1. Verify everything works
1. Update the change request

### How to back out
1. Restore the backup file and/or database backup.

