## Wamp

## Vagrant
I've been unable to find a Vagrantbox I can install silverstripe on out of the box. This guide is a work in progress. Once I get better aquainted with provisioning then I'll be able to create a VagrantFile that does all this for you.

### base box 
I've found the best box to use is Scotch-Box.

    git clone https://github.com/scotch-io/scotch-box.git my-project

### Silverstripe requirements
**the following notes havn't been tested.**

    sudo apt-get install php5-gd php5-curl php5-tidy

#### php.ini
/etc/php5/apache2/php.ini
in your php.ini file add the date.timezone setting as Pacific/Auckland

running out of memory during installation.
memory_limit = 512M

###PhpMyAdmin
    sudo apt-get install phpmyadmin

once installed going to http://192.168.33.10/phpmyadmin gives a file not found error

Open apache.conf using your favorite editor, mine is vim :)

    sudo vim /etc/apache2/apache2.conf

Then add the following line:

    Include /etc/phpmyadmin/apache.conf

then restart the server
    sudo service apache2 restart


[http://askubuntu.com/a/387074](http://askubuntu.com/a/387074)