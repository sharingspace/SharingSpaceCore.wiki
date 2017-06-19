### 1) Download and Install
#### a) Composer
From anywhere in a terminal window type:
```
cd your-folder
curl -sS https://getcomposer.org/installer | sudo php -- --install-dir=/usr/local/bin --filename=composer
```
This will install it and also move it into the bin folder where it will be global. For more details see [here](https://scotch.io/tutorials/get-vagrant-up-and-running-in-no-time)

#### b) [VirtualBox](https://www.virtualbox.org/wiki/Downloads) 

#### c) [Vagrant](https://www.vagrantup.com/downloads.html)

#### d) Homestead Vagrant Box
Once VirtualBox and Vagrant have been installed, you should add the laravel/homestead box to your Vagrant installation using the following command in your terminal. It will take a few minutes to download the box, depending on your Internet connection speed:
```
vagrant box add laravel/homestead
```
Note: if this command doesn’t work, try:
```
vagrant box add --insecure -c laravel/homestead --force
```

If `add lavaral/homestead` fails you cannot rerun the command until you delete all in `Users\<username>\.vagrant.d\tmp\*`.

#### e) Homestead

You may install Homestead by simply cloning the repository. Consider cloning the repository into a Homestead folder within your "home" directory, as the Homestead box will serve as the host to all of your Laravel projects:

```
cd ~
git clone https://github.com/laravel/homestead.git .homestead
```
Note: This will clone homestead into a hidden folder called .homestead in your user root folder. 

Make sure you have the latest [stable release] (https://github.com/laravel/homestead/releases):
```
git checkout v5.3.2
```

### 2) Create Homestead.yaml File
Once you have cloned the Homestead repository, run the bash init.sh command from inside the .homestead folder to create the Homestead.yaml configuration file. The Homestead.yaml file is used for configuring your Homestead Vagrant box and can be found within the .homestead folder:
```
cd .homestead
bash init.sh 
```
On success you should get the message “Homestead initialized!”

### 3) Set Your SSH Key

On your Mac you can check if you already have an ssh key by looking inside the ~/.ssh folder and if you see files named in a similar fashion to xyz.pub and xyz, eg. github_rsa.pub and github_rsa then you already have SSH keys.

If you don't have an SSH key you can create an SSH key pair using the following command:
```
ssh-keygen -f ~/.ssh/homestead 
```
 
This will create a private and public key called homestead and homestead.pub. If you already have a SSH key but want to create another one, that’s just fine. 

### 4) Configuring Homestead

Homestead configuration is done via the homestead.yaml file, located within the .homestead folder. Edit this file so that the contents match the following. Note, the name in authorize section and the keys section should match the names of the SSH keys you are using.

```
ip: "192.168.10.10"
memory: 2048
cpus: 1
provider: virtualbox
 
# public SSH key
authorize: ~/.ssh/homestead.pub
 
# private SSH key
keys:
    - ~/.ssh/homestead
 
# folders you wish to be shared between your main machine and the Homestead virtual machine
folders:
    - map: ~/sites/anyshare.dev
      to: /home/vagrant/Code
 
sites:
	- map: 'anyshare.app'
  	to: /home/vagrant/Code/public
	- map: 'openshare.anyshare.app'
  	to: /home/vagrant/Code/public
	- map: 'closedshare.anyshare.app'
  	to: /home/vagrant/Code/public
 
databases:
    - homestead
 
variables:
    - key: APP_ENV
      value: local 
```

### 5) Editing Hosts file
You must add the "domains" for your sites to the hosts file on your machine. The hosts file will redirect requests for your Homestead sites into your Homestead machine. This file is located at /etc/hosts. In the command line on your host machine:

```
sudo vi /etc/hosts
```
and add the following lines:

```
192.168.10.10  anyshare.app
192.168.10.10  testshare.anyshare.app
```
The first of these domains will be for the corporate site and the second one for a test Sharing Network. 
Note: The ip address used here should match that of the one set in your Homestead.yaml file.
Note: Changes to this file probably need you to restart Apache: sudo /usr/sbin/apachectl restart

As you test additional sub-domains for Sharing Network testing, you'll need to add those into your `/etc/hosts` so your DNS knows what to do. The IP address should remain the same.


### 6) Clone the AnyShare Repository
From a terminal window cd into your user folder (cd ~) create a sites folder (mkdir sites) and from within the sites folder that run: 
```
git clone https://github.com/snipe/massmosaic-L5 anyshare.dev
```
Note: The destination folder (and path), anyshare.dev, must match the folders entry in your Homestead.yaml file, ie. folders:
    - map: ~/sites/anyshare.dev
      to: /home/vagrant/Code

### 7) Update .env File
Within anyshare.dev copy .env.example over to .env and fill out the configuration details as follows:
``` 
APP_ENV=local
APP_DEBUG=true
APP_KEY=6SQE8Ux3CGJnQ0U4pugTAtTlRMwThLzl
APP_DOMAIN=anyshare.app
APP_COOKIE_DOMAIN=.anyshare.app
APP_URL=https://anyshare.app
APP_TIMEZONE=US/Eastern
APP_LOCALE=en
 
DB_HOST=192.168.10.10
DB_DATABASE=homestead
DB_USERNAME=homestead
DB_PASSWORD=secret
 
CACHE_DRIVER=file
SESSION_DRIVER=file
QUEUE_DRIVER=sync
 
MAIL_DRIVER=smtp
MAIL_HOST=smtp.mandrillapp.com
MAIL_PORT=587
MAIL_USERNAME=snipe@snipe.net
MAIL_PASSWORD=MSRob1PfVCR63L3YAlHlYw
MAIL_ENCRYPTION=tls
 
CDN_HTTPS=https://anyshare.app/assets
CDN_HTTP=https://anyshare.app/assets
CDN_DEFAULT=https://anyshare.app/assets
 
CLOUDFLARE_EMAIL=null
CLOUDFLARE_SECRET=null
 
GITHUB_CLIENT=6c0bfbad291782fb5416
GITHUB_SECRET=271c25cc2af8fc977d7a17cf58e0afba96d6024a
GITHUB_REDIRECT=https://anyshare.app/auth/github/callback
 
FACEBOOK_CLIENT=1226344944053146
FACEBOOK_SECRET=80014f9c4ab0fb4736657fb543b53f96
FACEBOOK_REDIRECT=https://anyshare.app/auth/facebook/callback
 
GOOGLE_CLIENT=null
GOOGLE_SECRET=null
GOOGLE_REDIRECT=null
 
TWITTER_CLIENT=null
TWITTER_SECRET=null
TWITTER_REDIRECT=null
GOOGLE_MAPS_API_KEY=null
 
STRIPE_SECRET=sk_test_3z65lD7e7u8gmifXdprq54YD
STRIPE_KEY=pk_test_TVE0hOGlAHi679PKRgU3R3wi
 
ROLLBAR_TOKEN=057be3cb264a49a6b2f443c198437549
ROLLBAR_DEBUG_LVL=debug
 
AWS_ACCESS_KEY_ID=null
AWS_SECRET_ACCESS_KEY=null
AWS_REGION=null
 
SLACK_MEMBERS_TOKEN=YGmbz2l8aqUB9DM0Q9NIiI9Y
SLACK_WANT_TOKEN=1a7jcoLfzocSkhvrOe9r3rQz
SLACK_HAVE_TOKEN=LdNrtK2N0WDKTWkoHnsgXBYq
```
### 8) Install the Dependencies
This will install any dependent software that your environment needs including Laravel and any other third-party software. From with the anyshare.dev folder run the command:
```
composer install
```

### 9) Launching The Vagrant Box
Once you have edited the Homestead.yaml, run the vagrant up command from your Homestead directory. Vagrant will boot the virtual machine and automatically configure your shared folders and Nginx sites.

To destroy the machine, you may use the vagrant destroy --force command.

### 10) Accessing Homestead Globally
Sometimes you may want to vagrant up your Homestead machine from anywhere on your filesystem. You can do this on Mac / Linux systems by adding a Bash function to your Bash profile ( ~/.bash_profile). These scripts will allow you to run any Vagrant command from anywhere on your system and will automatically point that command to your Homestead installation:

```
function anyshare() {     ( cd ~/Homestead && vagrant $* ) }
```

Make sure to tweak the ~/.homestead path in the function to the location of your actual Homestead installation. Once the function is installed, you may run commands like anyshare up, anyshare halt or anyshare ssh from anywhere on your system.

Note: If you change your .env file you will have to restart vagrant:
```
anyshare halt anyshare up
```

If you change your Homestead.yaml file you will have to restart vagrant:
```
anyshare halt anyshare up -- provision
```

### 11) Create Database Tables
To create the database tables, from within anyshare.app run:
```
php artisan migrate
```

To seed these tables with dummy data, from within anyshare.dev, run:
```
composer dump-autoload 
php artisan db:seed
```

If you have any mySQL issues try ssh into the vagrant box and running it from there, that is:
```
Anyshare ssh
cd ~/Code
php artisan migrate
```

If you want to add yourself into the user table as a super admin run:
```
php artisan db:seed --class=SuperAdminSeeder
```
 
Note: If you are a new dev add yourself to this file. 

If you also want to create three shares, open, closed and secret, run:
```
php artisan db:seed --class=OpenClosedShareSeeder
```
 
### 12) Compiling CSS Assets
Laravel Elixir provides a clean, fluent API for defining basic Gulp tasks for your Laravel application. Elixir supports common CSS pre-processors like Sass.
 
You will require Node and NPM which Laravel Homestead includes as default; however, if you aren't using Vagrant, then you can easily install the latest version of Node and NPM using simple graphical installers from their download page.

You can check whether Node and NPM are installed by running:
```
node -v (v6.11.0 or higher)  npm -v (3.10.10 or higher)
```

Install Gulp globally (this will allow any project to use it):
```
npm install gulp-cli -g
```

Note: If you have previously installed Gulp globally, remove it first with npm rm --global gulp command. 

Now we need to install Gulp locally for our anyshare project, so cd into anyshare.dev and run:
```
npm install --save-dev gulp
```
This will add a Gulp dependency to your package.json file.

To install this dependency run the following command (Note you are not installing npm here, rather the gulp dependency which was added to the package.json file):
```
npm install
```

To auto compile your SASS code run:
```
gulp watch
```

Note: If you get any sass errors try running:
```
npm rebuild node-sass
```
Note: In the event that the gulp command is not found, there's a chance it's installed in the wrong folder. Type this in for a solution: 
```
npm config set prefix /usr/local
```
[Ref] (http://blog.webbb.be/command-not-found-node-npm/)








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

