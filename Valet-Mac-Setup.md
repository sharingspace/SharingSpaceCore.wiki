## Setup a GitHub account and get added to Repo

Well you've already done that otherwise you couldn't read this

## Clone the git repo

We are going to clone the repo into a folder in your user directory called anyshare

Please keep all the names I choose for now, otherwise these instructions may not work. You can always change things later.

git clone https://github.com/anyshare/anyshare-core ~/sites/anyshare

Note: you may be asked to download X-Code if you haven't already installed it.

## Pre-requisisites

Pre-requisisites for Valet are Homebrew, PHP 7, Composer and MySQL

## Install Homebrew

/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

## Install PHP 7

You’ll need at lest PHP 7 and you can check by running 
php -v

If you are running High Sierra then I believe you will have PHP 7

brew install homebrew/php/php70

## Install Composer

curl -sS https://getcomposer.org/installer | sudo php -- --install-dir=/usr/local/bin --filename=composer

and add this line to your ~/.bash_profile file:

export PATH=$PATH:~/.composer/vendor/bin

Create ~/.bash_profile: if it does not exists via:

cd ~

sudo nano .bash_profile

Note. On High Sierra I had to create the bin folder:

sudo mkdir -p /usr/local/bin 

## Install Valet

composer global require laravel/valet

valet install


## Install MySQL
I used version 5.7. See https://dev.mysql.com/doc/refman/5.7/en/osx-installation-pkg.html for installing.

Note when installing MYSQL you will be given a temporary password. You need to note this down. If you don't you will have to re-install MySQL. The tempoary password will be displayed similar to:

_"2018-07-01T17:43:07.760824Z 1 [Note] A temporary password is generated for root@localhost: Ey(+PqO&N3XX_

_If you lose this password, please consult the section How to Reset the Root Password in the MySQL reference manual."_

After MySQL you will need to create a MySQL database. I use Querious but there are free versions such as [MYSQL Workbench](https://www.mysql.com/products/workbench/) and for now I would recommend the later.

Note.The first time you run up MYSQL Workbench you will be asked to change your password and you must enter the password you previously saved. Change the password to secret 

After downloading and installing MYSQL Workbench, run it up and go to the "Database" tab and from there go to "Manage Server Connections". 

Enter the following:

Connection name: Anyshare

Hostname: 127.0.0.1

Password: secret

Save this new connection.

## Run the Database Migrations

From the anyshare folder run the command:

php artisan migrate:refresh 

This will make sure that all the migrations are run and you should be able to go back now to MYSQL Workbench, open up the anyshare connection and be able to view the various anyshare tables, such as communities, entries, users etc. 

Now you need to populate the database with dummy data by running:

php artisan db:seed

We could do better at this but if you go into the user or communities table now you should see data.

## Setup config files

The files you will need to  edit are aanyshare/.env and anyshare/config/database.php 

I believe the important bits of the .env file should look like this. 


APP_ENV=local

APP_DEBUG=true

APP_KEY=6SQE8Ux3CGJnQ0U4pugTAtTlRMwThLzl

APP_DOMAIN=anyshare.test

APP_COOKIE_DOMAIN=.anyshare.test

APP_URL=https://anyshare.test

DB_HOST=127.0.0.1

DB_DATABASE=anyshare

DB_USERNAME=root

DB_PASSWORD='secret'

DB_PORT=33060

Note the .env file is a hidden file.

database.php

The import sections of this file are:

   /*
    |--------------------------------------------------------------------------
    | Default Database Connection Name
    |--------------------------------------------------------------------------
    |
    | Here you may specify which of the database connections below you wish
    | to use as your default connection for all database work. Of course
    | you may use many connections at once using the Database library.
    |
    */

    'default' => env('DB_CONNECTION', 'mysql'),
and

        'mysql' => [
            'driver'    => 'mysql',
            'host'      => env('DB_HOST', '127.0.0.1'),
            'database'  => env('DB_DATABASE', 'anyshare'),
            'username'  => env('DB_USERNAME', 'root'),
            'password'  => env('DB_PASSWORD', 'secret'),
            'charset'   => 'utf8',
            'collation' => 'utf8_unicode_ci',
            'prefix'    => '',
            'strict'    => false,
        ],



## Running up Valet

In the sites folder run the following commands:

valet park

valet secure anyshare

valet start

After valet has started you should be able to go to a browser and enter:

https://anyshare.test


## Troubleshooting

### Installing

When installing, if you get "  Unable to determine linked PHP." try: 

brew link php@7.1 --force --overwrite   #try this and use your php version here, then...

brew tap homebrew/dupes

brew tap homebrew/versions

brew tap homebrew/homebrew-php

brew install php71

... then....

brew link php@7.1 --force --overwrite #copy paste this exact command, then...

valet install

### Running
When you try and load anyshare.test you get the message "It works" (Firefox), or "Site can't be reached" (Chrome).

"It works!" will always be a message from Apache. Apache has to be turned off for Laravel Valet to work, so run:

sudo apachectl stop

valet restart


Alternatively you have to use a port other than 80:

valet port 8888

and then access anyshare pages via:

anyshare.test:8888

(See: [It Works](https://stackoverflow.com/questions/39708139/laravel-valet-it-works/42966525))

## More info can be found at:
https://laravel.com/docs/5.6/valet
https://scotch.io/tutorials/use-laravel-valet-for-a-super-quick-dev-server
https://daylerees.com/code-smart-valet/

