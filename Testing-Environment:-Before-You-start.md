This page is designed to store notes on common items used to install test platforms for cacti.

### Variables
Replace the following variables

Field | Description
--- | --- 
<b>_\_ssh_user\__</b> | the ssh user that you log in with
<b>_\_ssh_host\__</b> | the hostname of the box being configured
<b>_\_website_group\__</b> | the group that apache belongs to which should be able to read the website
<b>_\_cacti_version\__</b> | the version of cacti you wish to use
<b>_\_cacti_folder\__</b> | the folder that will store cacti

### Git Settings
Try to ensure that `git` is updated to the latest version possible.  1.x versions of Git will struggling to push updates back to GitHub for example.

Also, define your author username/email:
```
git config --global user.name 'netniV'
git config --global user.email 'netniv@hotmail.com'
```
