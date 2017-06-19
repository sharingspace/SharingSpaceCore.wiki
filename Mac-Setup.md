### 1) Clone the Repository

```
git clone https://github.com/snipe/massmosaic-L5 your-folder
```

### 2) Download and Install
#### a) Composer
From anywhere in a terminal window type:
```
cd your-folder
curl -sS https://getcomposer.org/installer | sudo php -- --install-dir=/usr/local/bin --filename=composer
```
This will install it and also move it into the bin folder where it will be global. For more details see [here](https://scotch.io/tutorials/get-vagrant-up-and-running-in-no-time)

#### b) Composer



#### 3) Install [VirtualBox](https://www.virtualbox.org/wiki/Downloads) and [Vagrant](https://www.vagrantup.com/downloads.html)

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
192.168.10.10 anyshare.app
192.168.10.10 test.anyshare.app
```

As you test additional sub-domains for whitelabel testing, you'll need to add those into your `/etc/hosts` so your DNS knows what to do. The IP address should remain the same.