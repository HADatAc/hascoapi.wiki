## Step 1 - Update the System

Before installing the software, we need to update the system packages to the latest versions available.
```bash
sudo apt-get update -y && sudo apt-get upgrade -y
```

## Step 2 - Install Apache Web Server

To install and enable the Apache Web server execute the following command:
```bash
sudo apt install apache2
sudo systemctl enable apache2 && sudo systemctl start apache2
sudo systemctl status apache2
```

You should receive the following output:
```bash
user@machine:~$ sudo systemctl status apache2
● apache2.service - The Apache HTTP Server
     Loaded: loaded (/lib/systemd/system/apache2.service; enabled; vendor preset: enabled)
     Active: active (running) since Wed 2024-05-29 14:40:17 WEST; 6 days ago
       Docs: https://httpd.apache.org/docs/2.4/
    Process: 326336 ExecReload=/usr/sbin/apachectl graceful (code=exited, status=0/SUCCESS)
   Main PID: 2256716 (apache2)
      Tasks: 11 (limit: 18752)
     Memory: 77.7M
        CPU: 1min 20.210s
     CGroup: /system.slice/apache2.service
             ├─ 326407 /usr/sbin/apache2 -k start
             ├─ 326408 /usr/sbin/apache2 -k start
             ├─ 326409 /usr/sbin/apache2 -k start
             ├─ 326410 /usr/sbin/apache2 -k start
             ├─ 326411 /usr/sbin/apache2 -k start
             ├─ 350856 /usr/sbin/apache2 -k start
             ├─ 350866 /usr/sbin/apache2 -k start
             ├─ 350868 /usr/sbin/apache2 -k start
             ├─ 350869 /usr/sbin/apache2 -k start
             ├─ 350870 /usr/sbin/apache2 -k start
             └─2256716 /usr/sbin/apache2 -k start


Jun 17 16:10:38 host.test.vps systemd[1]: Starting The Apache HTTP Server...
```

## Step 3 - Install PHP8.1 with dependencies

To install PHP8.1 with extensions, execute the following commands:
```bash
sudo apt-get install php8.1 php8.1-cli php8.1-common php8.1-imap php8.1-redis php8.1-snmp php8.1-xml php8.1-zip php8.1-mbstring php8.1-curl libapache2-mod-php
```

## Step 4. Install MariaDB database server

To install the MariaDB database server, execute the command below.
```bash
sudo apt install mariadb-server
sudo systemctl start mariadb && sudo systemctl enable mariadb
sudo systemctl status mariadb
```

You should receive the following output:
```bash
root@host:~$ sudo systemctl status mariadb
● mariadb.service - MariaDB 10.6.16 database server
     Loaded: loaded (/lib/systemd/system/mariadb.service; enabled; vendor preset: enabled)
     Active: active (running) since Wed 2024-05-29 15:04:48 WEST; 6 days ago
       Docs: man:mariadbd(8)
             https://mariadb.com/kb/en/library/systemd/
   Main PID: 2266082 (mariadbd)
     Status: "Taking your SQL requests now..."
      Tasks: 8 (limit: 18752)
     Memory: 24.5M
        CPU: 2min 34.747s
     CGroup: /system.slice/mariadb.service
             └─2266082 /usr/sbin/mariadbd
```

## Step 5. Create a Drupal Database and User

Access the **mariadb monitor** by following command:
```bash
sudo mysql
```

Next, we need to create a Drupal database, and a Drupal user, and grant the permissions for that user to the database.
```mysql
 CREATE USER 'drupal'@'localhost' IDENTIFIED BY 'YourStrongPasswordHere';
 CREATE DATABASE drupal;
 GRANT ALL PRIVILEGES ON drupal.* TO 'drupal'@'localhost';
 FLUSH PRIVILEGES;
 EXIT;
 ```
## Step 6. Download and Install Drupal

Before we install Drupal, first, we need to download it in the default Apache document root:
```bash
cd /var/www/html
sudo wget https://ftp.drupal.org/files/projects/drupal-9.5.11.zip
sudo unzip drupal-9.5.11.zip
sudo mv drupal-9.5.11/ drupal/
sudo rm drupal-9.5.11.zip
sudo rm -R drupal-9.5.11
```

Set the right permissions to files and folders.
```bash
sudo chown -R www-data:www-data drupal/
find . -type d -exec chmod 755 {} \;
find . -type f -exec chmod 644 {} \;
```
## Step 7. Create Apache Virtual Host File

Go into the Apache directory and create a configuration file for the Drupal CMS.
```bash
cd /etc/apache2/sites-available/
touch drupal.conf
```

Open the file, paste the following lines of code, save the file, and close it.
```plain
<VirtualHost *:80>
	ServerName yourdomain.com
	DocumentRoot /var/www/html/drupal

	<Directory /var/www/html/drupal>
		Options Indexes FollowSymLinks
		AllowOverride All
		Require all granted
	</Directory>

	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined

</VirtualHost>
```

Enable the Apache configuration for Drupal and rewrite the module.
```bash
sudo a2enmod rewrite
sudo a2ensite drupal.conf
```

Check the syntax:
```
apachectl -t
```

You should receive the following output:
```bash
root@vps:~$ apachectl -t
Any warnings
Syntax OK
```

Before reloading de **apache2** server, follow the next steps to confirm that rewrite-module is enabled.

If the syntax is OK, restart the Apache service.
```bash
systemctl reload apache2
```

Once the Apache service is restarted, you can finish the Drupal installation at **http://yourdomain.com**

## Step 8. Finish the installation

Access your Drupal website at **http://yourdomain.com** to finish the installation.

![drupal1](https://github.com/HADatAc/hascoapi/assets/5778109/1476dbc7-ff70-4978-baa5-65c85d0c2492)

On the second window, choose the standard installation and click the **Save and Continue** button.

![drupal2-new](https://github.com/HADatAc/hascoapi/assets/5778109/e2b3db35-bb02-4bae-9102-229914641740)

The next step **Verify requirements** will check all the necessary Drupal settings. **==If you find any problems, you should search the web to solve them.==**

The next step is to enter the database credentials created in **Step 5.** in this tutorial.

![drupal-db](https://github.com/HADatAc/hascoapi/assets/5778109/61e3fe1e-e827-47d1-8370-8a410655ed4b)

Once the database setup is done, you need to allow some time for the installation.

![drupal2](https://github.com/HADatAc/hascoapi/assets/5778109/185d870f-41ac-4b86-a25f-6a66bf7a84a2)

The last step is to configure the website specifications like website name, username, password, contact email, etc.

![drupal5](https://github.com/HADatAc/hascoapi/assets/5778109/8f5b39c9-57ae-4a65-bcd4-58e1a4aa9d53)

After the creation of the username and password, you will be automatically logged into the Drupal dashboard.

![drupal6](https://github.com/HADatAc/hascoapi/assets/5778109/7738d4e5-fb7e-4edf-aad8-1107c9838bdd)

That was all. You successfully installed and configured Drupal 9 on Ubuntu 22.04.