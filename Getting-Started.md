### Getting Started

__Changes should be submitted via Pull Request only__.

**As you're working on bug-fixes or features, please break them out into their own feature branches and open the pull request FROM that feature branch to the develop branch**. It makes it _much_ easier to decipher down the road, as you open multiple pull requests over time, and makes it much easier for me to approve pull requests quickly.

AnyShare uses [Homestead](http://laravel.com/docs/5.1/homestead) to make sure all developers are working on the same environment, and don't have to worry about installing PHP, MySQL, mcrypt, etc. All of that is set up for you in the Homestead vagrant box, including a self-signed SSL certificate.

Your vagrant hostname will be `homestead` and the domain you'll use to view the local dev site is [https://anyshare.app (https://anyshare.app), but the Apache that comes with your Vagrant image will already be configured correctly, so you don't need to change anything.

Your configuration files for your development version are located in the `app/config/homestead` directory. (Note that this is different than previous dev environments, where you used the `local` directory.)

#### Accessing the Database

The preferred way to connect to your database is using a dedicated application like Sequel Pro (OS X), HeidiSQL (Windows), and MySQL Workbench (Cross Platform).

Connect using SSH tunnel (with IP address `192.168.10.11`), username `homestead`, password `secret` and SSH key you used in your `Homestead.yaml` file. 

To set up PhpMyAdmin to be able to easily view your database, use the info here at [this article on StackOverflow](http://stackoverflow.com/questions/23788096/how-to-setup-phpmyadmin-on-a-laravel-homestead-box). Basically, you're just going to download PhpMyAdmin and set up a new `sites` entry for it in your `Homestead.yaml`, then re-run `homestead up --provision`.

#### About Folder Syncing with Homestead

You can make changes to the files in `your-folder` normally. Vagrant automatically syncs those files to a directory within the VM's system, so you can edit files in `your-folder` with your normal text editor, check them into git, etc - and when you reload your host at https://anyshare.app, the changes will show up there.

So basically, if your AnyShare files are at `/Users/agianotto/Sites/anyshare`, you keep editing those files, nothing changes. Think of Vagrant as just the web server wrapper that handles all of the database, SSL and PHP stuff for you.

This may seem a little confusing if you're not used to Vagrant/Homestead, but you'll get used to it. Once you've started your Homestead instance, the only time you really need to do anything with it is if you need to run database migrations, since the MySQL you're using for the app lives within the Homestead instance. Since the other files (like vendors, etc) are all shared, you can run your composer updates from `your-folder` without sshing into the Vagrant box, just by using your command line terminal for your computer.