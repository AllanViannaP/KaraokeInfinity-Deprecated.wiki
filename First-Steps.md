# First Steps

In this section, we will configure your environment and project to set up the server.

If you do not have any environment configured to run PHP projects, please follow these steps:

- [Linux](https://github.com/AllanViannaP/KaraokeInfinity/wiki/First-Steps#linux-development-environment-setup)
- [Windows](https://github.com/AllanViannaP/KaraokeInfinity/wiki/First-Steps#windows-development-environment-setup)

If you already have an environment configured, skip to the following step:

- [Project Steps](https://github.com/AllanViannaP/KaraokeInfinity/wiki/Project-steps)

---

# Linux Development Environment Setup

To configure your Linux development environment, I recommend using [Linux Mint](https://linuxmint.com/).

## Step 1: Install a Code Editor

First, download [Visual Studio Code](https://code.visualstudio.com/) or any other editor of your choice.

## Step 2: Install Apache2

To install Apache2, use the following command:

```
sudo apt install apache2
```

## Step 3: Install PHP and Dependencies

To install PHP and its necessary dependencies, run the following commands:

```
sudo apt install software-properties-common

sudo add-apt-repository ppa:ondrej/php

sudo apt-get update

sudo apt install php7.4 php7.4-cli php7.4-common php7.4-curl php7.4-gd php7.4-json php7.4-mbstring php7.4-mysql php7.4-opcache php7.4-pgsql php7.4-readline php7.4-soap php7.4-xml php7.4-zip
```

### Restart Apache After PHP Installation

After installing PHP, restart Apache using:

```
sudo service apache2 restart
```

### Remove the Default Apache Index File

To delete the default index.html file in Apache, use:

```
sudo rm /var/www/html/index.html
```

## Step 4: Install phpMyAdmin

Download [phpMyAdmin](https://www.phpmyadmin.net/) and extract it to your Downloads folder. Then, move it to the Apache web directory:

```
sudo mv ~/Downloads/phpMyAdmin-5.2.1-all-languages /var/www/html
```

### Remove the Default Apache Index File in phpMyAdmin Directory

Make sure the default index.html file is removed from the Apache directory where phpMyAdmin is located.

## Step 5: Install MySQL

To install MySQL, use the following commands:

```
sudo apt update
sudo apt install mysql-server
```

### Check MySQL Status

To verify that MySQL is running, use:

```
sudo systemctl status mysql
```

### Set a Password for MySQL

To set a root password in MySQL, enter MySQL with:

```
sudo mysql
```

Then, run the following command:

```
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'PASSWORDHERE';
```

Replace PASSWORDHERE with your desired password. After setting the password, exit MySQL with:

```
exit;
```

## Step 6: Install Git

To install Git, run:

```
sudo apt install git
```

## Step 7: Install Composer

Download [Composer](https://getcomposer.org/) using the following commands:

```
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php composer-setup.php
sudo mv composer.phar /usr/local/bin/composer
```

---

# Windows Development Environment Setup

To configure your Windows development environment, follow these steps:

## Step 1: Install XAMPP

First, download and install [XAMPP](https://www.apachefriends.org/). During the installation, make sure to include:

- Apache
- MySQL
- phpMyAdmin
- PHP

## Step 2: Install a Code Editor

Download [Visual Studio Code](https://code.visualstudio.com/) or any other editor of your choice.

## Step 3: Install Git

Download and install [Git](https://git-scm.com/downloads).

## Step 4: Install Composer

Download and install [Composer](https://getcomposer.org/).

Follow the prompts during installation to configure Composer for use with your PHP installation.

Now, your environment is set up and ready for development!
