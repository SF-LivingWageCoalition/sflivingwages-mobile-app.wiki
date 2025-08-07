## About WP Dev Server

**This wiki is a work in progress. Ignore everything for now!**

In order to test features that interact with the website we have setup a development-only clone of livingwage-sf.org.

The development server is located on a subdomain: [https://dev.livingwage-sf.org](https://dev.livingwage-sf.org)

This site should be used as a "playground" to develop features, test new plugins and configurations, implement PHP code, and so on.

**WARNING: Do not push changes from this dev server to the actual website!**

## Server Access

Assuming the dev server is up-to-date, you can login (using your credentials from the live website) at [https://dev.livingwage-sf.org/wp-admin](https://dev.livingwage-sf.org/wp-admin)

Direct file (SFTP) access:  
user: livingwagesf_dev  
pass: 8HlUEs%3?m

MySQL database access:  
hostname: mysql.dev.livingwage-sf.org  
database: dev_livingwagesf_org  
user: livingwagesf_dev  
pass: 8HlUEs%3?m

Connect to the database from the command line with:  
mysql -u livingwagesf_dev -p -h mysql.dev.livingwage-sf.org dev_livingwagesf_org  
<strike>You can also go to http://mysql.dev.livingwage-sf.org/ to manage the MySQL database from the web.</strike>  
You an also use PHPMyAdmin to manage the MySQL database from the web: https://west1-phpmyadmin.dreamhost.com/signon.php?pma_servername=jammer.pdx1-mysql-a7-3b.dreamhost.com

## Server Setup Instructions

How to setup and update the dev server to reflect changes made on the live site:

1. [Create the SFTP user](https://help.dreamhost.com/hc/en-us/articles/216385837-Creating-a-user-with-Shell-SSH-access) : livingwagesf_dev *(Done once)*

2. [Create the subdomain](https://help.dreamhost.com/hc/en-us/articles/215457827-Adding-a-subdomain) : dev.livingwage-sf.org (accessible by user livingwagesf_dev) *(Done once)*  
The Secure Certificate (HTTPS) should be applied automatically, otherwise create one using the "Let's Encrypt" option.

3. Create the database hostname : mysql.dev.livingwage-sf.org *(Done once)*

4. [Create the MySQL database](https://help.dreamhost.com/hc/en-us/articles/221691727-Creating-a-MySQL-database) : dev_livingwagesf_org *(Done once)*  
Database Name: dev_livingwagesf_org  
Hostname: mysql.dev.livingwage-sf.org  
Username: livingwagesf_dev  
Password: 8HlUEs%3?m  
Database Comment: "WordPress Database (dev.livingwage-sf.org)"

5. [Download WordPress](https://wordpress.org/download/) *(Done once)*

6. [Install WordPress](https://developer.wordpress.org/advanced-administration/before-install/howto-install/) *(Done once)*  
*Important:* Before uploading the files to the dev server, download the wp-config.php file from the live site (see [Editing wp-config.php](https://developer.wordpress.org/advanced-administration/wordpress/wp-config/)), add it to the unzipped wordpress folder, and change the MySQL settings to that from Step 4. Use the same table prefix ('t5bdjw_') as the live site.  
<strike>*Important:* Find and rename wp-config-sample.php to wp-config.php, then edit the file (see [Editing wp-config.php](https://developer.wordpress.org/advanced-administration/wordpress/wp-config/)) and add the database information (including the $table_prefix). You should also include any modifications that were made to this file on the live site. Access the live site files using SFTP or via the File Manage plugin on the site admin screen.</strike>  
Connect to the dev server via SFTP and navigate to the dev.livingwage-sf.org folder to upload the files inside the unzipped wordpress folder (do not upload the folder, just the files inside).

7. Install the [UpdraftPlus](https://wordpress.org/plugins/updraftplus/) plugin on the dev site *(Done once)*

8. Clone the live site to the dev server:  
From the livingwage-sf.org admin panel select UpdraftPlus > Backup/Restore (https://www.livingwage-sf.org/wp-admin/options-general.php?page=updraftplus)  
In the 'Existing backups' section, under the column 'Backup data (click to download)', download each piece of the latest backup.  
From the dev.livingwage-sf.org admin panel select UpdraftPlus > Backup/Restore. In the 'Existing backups' section, next to 'More tasks:', select 'Upload backup files', then drag and drop the backup files or use the 'Select Files' button to find them on your machine.
