# My Mac

I've installed:

* SASS
* Node.js & NPM
* Composer
* Homebrew
* GULP
* SQL Server
* Firebase CLI
* cURL
* Cake PHP
* Ruby 2.2.2 (but not RVM, I uninstalled this)
* rbenv (I [edited](http://stackoverflow.com/questions/10940736/rbenv-not-changing-ruby-version) PATH and bash_profile in order to point to rbenv version of ruby)
* XCode Command Line Tools
* Bundler (package manager) 1.13.6

Note: 

* I've uninstalled MAMP, as it was clashing with my semi-native dev environment set-up



## Node.js and NPM

NPM is a package manager of Node.js.

	Node.js was installed at /usr/local/bin/node
		
	npm was installed at /usr/local/bin/npm
	Make sure that /usr/local/bin is in your $PATH.
		
	N.b. I used echo $PATH to check that the directory was in my $PATH 


## Firebase CLI 	

After installing Node, I could install `Firebase tools`, which requires node.js. I just ran the following to get the Firebase CLI. 
	
	// This first to fix a permissions issue on npm installs - this command recursively changes the owner of the files in your /usr/local folder to the current user:
	sudo chown -R $USER /usr/local 
	
	npm install -g firebase-tools

## HomeBrew
Homebrew is a free and open-source software package management system that simplifies the installation of software on Apple's OS X operating system.

Homebrew is written in the Ruby programming language and targets the version of Ruby that comes installed with the OS X operating system. It is by default installed into /usr/local and consists of a core git repository, allowing users to update Homebrew in the same way the latest code would be pulled down into a source repository.

## cURL 

(via the cURL website, and then looking at <https://www.youtube.com/watch?v=M0HDsZFQyGo>).

A command line tool for getting or sending files using URL syntax. Since cURL uses libcurl, it supports a range of common Internet protocols, including HTTP, HTTPS, FTP, SMTP etc.

## MAMP
MAMP installs a local server environment in a matter of seconds on your computer. It comes free of charge, and is easily installed. MAMP will not compromise any existing Apache installation already running on your system. You can install Apache, PHP and MySQL without starting a script or having to change any configuration files.

>Server programs, when addressed via the network, need to be assigned to a certain network port. This way, multiple server programs may run on one server machine. Every service has a default port: The Apache web server typically uses port 80, the MySQL database server utilises port 3306. 
These ports are configurable. The default configuration for MAMP uses ports 8888 and 8889, and 7888. That way, the MAMP servers can run alongside other servers installed on your Mac. Should ports 7888, 8888 or 8889 be in use by a different application, please change the values accordingly.

So when I run the MAMP servers, I can see the projects in my MAMP folder `/applications/MAMP/htdocs` at `http://localhost:8888`.


## SQL Server 

Stupidly, I also downloaded `SQL Server`, although this had already been done by MAMP. If I start my SQL server manually in the command line, this crashes my local host as it clashes with MAMPs version! 

## Composer

<https://getcomposer.org/doc/00-intro.md>

Composer is a tool for dependency management in PHP. It allows you to declare the libraries your project depends on and it will manage (install/update) them for you.

Composer deals with packages and libraries, managing them on a per-project basis, installing them in a directory (e.g. vendor) inside your project. By default it does not install anything globally. Thus, it is a dependency manager. It does however support a "global" project for convenience via the global command.

This idea is not new and Composer is strongly inspired by node's npm and ruby's bundler.

Suppose:  

* You have a project that depends on a number of libraries.  
* Some of those libraries depend on other libraries.

Composer:

* Enables you to declare the libraries you depend on.
* Finds out which versions of which packages can and need to be installed, and installs them (meaning it downloads them into your project).

To get Composer working, I had to create a php.ini file (where I configure my php settings) in /etc. This involved copying the existing php.ini.default file, and then adding a line into the my newly created php.ini file

	sudo cp /private/etc/php.ini.default /private/etc/php.ini
	
	sudo vim /etc/php.ini
	
	Then adding a line at the end of the new php.ini file (you can use a shortcut of escape and then shift and G to skip to the end of the huge php.ini file!) to say
		
	detect_unicode = Off
	
	As per the Composer documentation, you can either install Composer per project, or globally so you can use it on multiple project (i.e. as a system wide executable). I went for globally, and followed this guide - <http://culttt.com/2013/01/07/what-is-php-composer/>:  
	
	curl -s https://getcomposer.org/installer | php
	sudo mv composer.phar /usr/local/bin/composer
	
The first command downloads the composer.phar file to your computer. The second line moves the composer.phar file in to your bin so that is accessible globally on your computer.
	Then I ran the following to get a list of the available commands and descriptions: 
	
	composer
	
## Cake PHP

For my cakePHP set up, I needed to add a database to my SQL Server, and then update the cakePHP database config file, to insert the database name. 

In order to use the mySQL command line using MAMP, it was

	/Applications/MAMP/Library/bin/mysql --host=localhost -uroot -proot
	// I could then add a database
	
Then it was a case of updating the cakePHP database config file to point to my SQL Server database. 

I had to add a unix socket, as the database config file in the cake project was setting 'localhost' as the host, causing CakePHP to try to connect to a local socket file. Setting it explicitly means CakePHP can connect to the database. <http://stackoverflow.com/questions/19280245/cakephp-database-connection-mysql-is-missing-or-could-not-be-created>
	
	'unix_socket' => '/Applications/MAMP/tmp/mysql/mysql.sock',
	// I also went to the MAMP start page (via the MAMP GUI in the dock), to see the settings/parameters I'd need to connect to the MySQL Server from my own scripts. Then I put these into my cakePHP project too.
	Host 	localhost
	User 	root
	Password 	root
	
PHP is pre-installed on Macs, however, to get cakePHP working, I needed to use the (more up to date) PHP version on MAMP, rather then the default PHP that shipped with OSX Lion. This involved updating my bash profile as follows, to use the MAMP version of PHP <http://stackoverflow.com/questions/4145667/how-to-override-the-path-of-php-to-use-the-mamp-path>

	PHP_VERSION=`ls /Applications/MAMP/bin/php/ | sort -n | tail -1`
	export PATH=/Applications/MAMP/bin/php/${PHP_VERSION}/bin:$PATH
	// Now if I do php -v, it will show the PHP version that's on MAMP, rather than the default PHP that shipped with OSX Lion. 

The final condition to satisfy cakePHP was to install the cake debug plugin. I followed these guidelines <http://stackoverflow.com/questions/15124398/how-to-install-debugkit-on-cakephp> - but then ultimately had to drag the newly pulled in (via composer) plugin from the plugin folder to the app/plugin folder in my cake project. 

## SASS
`SASS` has a `Ruby` dependency, but luckily Ruby comes pre-installed on Macs. Ruby uses Gems to manage its various packages of code, such as Sass. Just follow this to get it installed <http://sass-lang.com/install> 