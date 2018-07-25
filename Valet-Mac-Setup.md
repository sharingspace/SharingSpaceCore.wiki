## Clone the git repo

git clone https://github.com/anyshare/anyshare-core ~/sites/anyshare.test

## Pre-requisisites

Pre-requisisites for Valet are PHP 7, Homebrew, Composer and MySQL


## Install Homebrew

curl -sS https://getcomposer.org/installer | sudo php -- --install-dir=/usr/local/bin --filename=composer

## Install PHP 7

You’ll need at lest PHP 7 and you can check by running 
php -v

brew install homebrew/php/php70

## Install Composer

See https://getcomposer.org/doc/00-intro.md#globally

then add composer binary to your PATH
export PATH="$PATH:$HOME/.composer/vendor/bin" 

 ## Install Valet

composer global require laravel/valet
valet install

cd ~/sites/
valet park
valet secure anyshare.dev

## Setup config files

The files you will need to  edit are .env and config/database.php 


## Install MySQL
I used version 5.7. See https://dev.mysql.com/doc/refman/5.7/en/osx-installation-pkg.html for installing.

Note when installing MYSQL you will be given a temporary password. You need to note this down. If you don't you will have to re-install MySQL.

After MySQL you will need to create a MySQL database. I use Querious but there are free versions such as [MYSQL Workbench](https://www.mysql.com/products/workbench/)



## Troubleshooting

When installing, if you get "  Unable to determine linked PHP." try: 

brew link php@7.1 --force --overwrite   #try this and use your php version here, then...

brew tap homebrew/dupes

brew tap homebrew/versions

brew tap homebrew/homebrew-php

brew install php71


... then....


brew link php@7.1 --force --overwrite #copy paste this exact command, then...

valet install


## More info can be found at:
https://laravel.com/docs/5.6/valet
https://scotch.io/tutorials/use-laravel-valet-for-a-super-quick-dev-server
https://daylerees.com/code-smart-valet/

