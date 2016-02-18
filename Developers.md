### Developers - Getting Started

__Changes should be submitted via Pull Request only__.

**As you're working on bug-fixes or features, please break them out into their own feature branches and open the pull request FROM that feature branch to the develop branch**. It makes it _much_ easier to decipher down the road, as you open multiple pull requests over time, and makes it much easier for me to approve pull requests quickly.

AnySha.re uses [Homestead](http://laravel.com/docs/5.1/homestead) to make sure all developers are working on the same environment, and don't have to worry about installing PHP, MySQL, mcrypt, etc. All of that is set up for you in the Homestead vagrant box, including a self-signed SSL certificate.

Your vagrant hostname will be `homestead` and the domain you'll use to view the local dev site is [https://anyshare.app](https://anyshare.app), but the Apache that comes with your Vagrant image will already be configured correctly, so you don't need to change anything.

Your configuration files for your development version are located in the `app/config/homestead` directory. (Note that this is different than previous dev environments, where you used the `local` directory.)

#### 1) Clone the Repository

```
git clone https://github.com/snipe/massmosaic-L5 your-folder
```

#### 2) Install the Dependencies via Composer

```
cd your-folder
curl -sS https://getcomposer.org/installer | php
php composer.phar install
homestead init
```

#### 3) Install [VirtualBox](https://www.virtualbox.org/wiki/Downloads) and [Vagrant](https://www.vagrantup.com/downloads)

#### 4) Adding The Vagrant Box

Once VirtualBox and Vagrant have been installed, you should add the laravel/homestead box to your Vagrant installation using the following command in your terminal. It will take a few minutes to download the box, depending on your Internet connection speed:

```
vagrant box add laravel/homestead
```

If `add lavaral/homestead` fails you cannot rerun the command until you delete all in `Users\<username>\.vagrant.d\tmp\*`.

If this fails, you may have an older version of vagrant that requires the url of the box. The following should work:

```
vagrant box add laravel/homestead https://atlas.hashicorp.com/laravel/boxes/homestead
```

#### 5) Installing Homestead

Once the box has been added to your Vagrant installation, you are ready to install the Homestead CLI tool using the Composer global command:

```
composer global require "laravel/homestead=~2.0"
```

Make sure to place the ~/.composer/vendor/bin directory in your PATH so the homestead executable is found when you run the homestead command in your terminal.

Once you have installed the Homestead CLI tool, run the `init` command to create the `Homestead.yaml` configuration file:

```
homestead init
```

The `Homestead.yaml` file will be placed in the ~/.homestead directory. If you're using a Mac or Linux system, you may edit `Homestead.yaml` file by running the homestead edit command in your terminal:

```
homestead edit
```

#### 6) Set Your SSH Key

Next, you should edit the `Homestead.yaml` file. In this file, you can configure the path to your public SSH key, as well as the folders you wish to be shared between your main machine and the Homestead virtual machine.

Don't have an SSH key? On Mac and Linux, you can generally create an SSH key pair using the following command:

```
ssh-keygen -f ~/.ssh/homestead -C "homestead"
```

Once you have created a SSH key, specify the key's path in the authorize property of your `Homestead.yaml` file.

#### 7) Homestead.yml

Below is a sample `Homestead.yml` file. You will want to change the path in the `folders` section and the `sites` section to point to the AnyShare files on your local machine. 

```
---
---
ip: "192.168.10.11"
memory: 2048
cpus: 1
provider: virtualbox

authorize: ~/.ssh/homestead.pub

keys:
    - ~/.ssh/homestead

folders:
    - map: ~/Sites/massmosaic/laravel/massmosaic-L5
      to: /var/www/html

sites:
    - map: '~^(?<project>.+)\.anyshare.app$'
      to: /var/www/html/public

databases:
    - homestead

variables:
    - key: APP_ENV
      value: local

# blackfire:
#     - id: foo
#       token: bar
#       client-id: foo
#       client-token: bar

# ports:
#     - send: 93000
#       to: 9300
#     - send: 7777
#       to: 777
#       protocol: udp
```

#### Using Homestead

To bring your homestead box up, simply type:

```
homestead up
```

If you make changes to the `Homestead.yml` file that you need to apply to your Homestead box, type:

```
homestead halt
homestead up --provision
```

This will halt the virtual machine and run it through the provisioning configs again.

#### 8) SSHing in

Once your Homestead image is running, ssh into the instance by running:

```
homestead ssh
```

#### 9) Kickstarting the App

First, run:

```
composer install
```

to install the dependencies.

When composer first runs, it will copy `.env.example` over to `.env`. Open this `.env` file and fill out the configuration details.

Then run:

```
php artisan migrate
```

to set up the database tables.


#### 10) Fix permissions

You'll need to make sure that the app/storage directory is writable by your webserver, since caches and log files get written there. You should use the minimum permissions available for writing, based on how you've got your webserver configured.

```
chmod -R 755 app/storage
```

If you still run into a permissions error, you may need to increase the permissions to 775, or twiddle your user/group permissions on your server.

```
chmod -R 775 app/storage
```

#### 11) Update your local DNS

In the command line on your host machine:

```
sudo vi /etc/hosts
```

and add the following lines:

```
192.168.10.11 anyshare.app
192.168.10.11 test.anyshare.app
```

As you test additional sub-domains for whitelabel testing, you'll need to add those into your `/etc/hosts` so your DNS knows what to do. The IP address should remain the same.

#### Accessing the Database

The preferred way to connect to your database is using a dedicated application like Sequel Pro (OS X), HeidiSQL (Windows), and MySQL Workbench (Cross Platform).

Connect using SSH tunnel (with IP address `192.168.10.11`), username `homestead`, password `secret` and SSH key you used in your `Homestead.yml` file. 

To set up PhpMyAdmin to be able to easily view your database, use the info here at [this article on StackOverflow](http://stackoverflow.com/questions/23788096/how-to-setup-phpmyadmin-on-a-laravel-homestead-box). Basically, you're just going to download PhpMyAdmin and set up a new `sites` entry for it in your `Homestead.yml`, then re-run `homestead up --provision`.

#### About Folder Syncing with Homestead

You can make changes to the files in `your-folder` normally. Vagrant automatically syncs those files to a directory within the VM's system, so you can edit files in `your-folder` with your normal text editor, check them into git, etc - and when you reload your host at https://anyshare.app, the changes will show up there.

So basically, if your AnyShare files are at `/Users/agianotto/Sites/anyshare`, you keep editing those files, nothing changes. Think of Vagrant as just the web server wrapper that handles all of the database, SSL and PHP stuff for you.

This may seem a little confusing if you're not used to Vagrant/Homestead, but you'll get used to it. Once you've started your Homestead instance, the only time you really need to do anything with it is if you need to run database migrations, since the MySQL you're using for the app lives within the Homestead instance. Since the other files (like vendors, etc) are all shared, you can run your composer updates from `your-folder` without sshing into the Vagrant box, just by using your command line terminal for your computer.