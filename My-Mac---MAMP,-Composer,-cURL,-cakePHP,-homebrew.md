#My Mac

I've installed: 

* `Node.js` and with it, `NPM`

		Node.js was installed at /usr/local/bin/node
		
		npm was installed at /usr/local/bin/npm
		Make sure that /usr/local/bin is in your $PATH.
		
	I installed Node so that I could install `Firebase tools`, which requires node.js

* `HomeBrew`
* `cURL` (via the cURL website, and then looking at <https://www.youtube.com/watch?v=M0HDsZFQyGo>)
* `MAMP`
* Stupidly, I also downloaded `SQL Server`, although this had already been done by MAMP. If I start my SQL server manually in the command line, this crashes my local host as it clashes with MAMPs version! 
* `Composer` - to get Composer working, I had to create a php.ini file (where I configure my php settings) in /etc. This involved copying the existing php.ini.default file, and then adding a line into the my newly created php.ini file

	sudo cp /private/etc/php.ini.default /private/etc/php.ini
	
	sudo vim /etc/php.ini
	
	Then adding a line at the end of the new php.ini file (you can use a shortcut of escape and then shift and G to skip to the end of the huge php.ini file!) to say
	detect_unicode = Off
	
	// As per the Composer documentation, you can either install Composer per project, or globally so you can use it on multiple project (i.e. as a system wide executable). I went for globally, and followed this guide - <http://culttt.com/2013/01/07/what-is-php-composer/>:  
	
	curl -s https://getcomposer.org/installer | php
	sudo mv composer.phar /usr/local/bin/composer
	// The first command downloads the composer.phar file to your computer. The second line moves the composer.phar file in to your bin so that is accessible globally on your computer.
	Then I ran the following to get a list of the available commands and descriptions: 
	composer
	
* `Cake PHP` - for my cakePHP set up, I needed to add a database to my SQL Server, and then update the cakePHP database config file, to insert the database name. 

In order to use the mySQL command line using MAMP, it was

	/Applications/MAMP/Library/bin/mysql --host=localhost -uroot -proot
	// I could then add a database
	
Then it was a case of updating the cakePHP database config file to point to my SQL Server database. 

// I had to add a unix socket, as the database config file in the cake project was setting 'localhost' as the host, causing CakePHP to try to connect to a local socket file. Setting it explicitly means CakePHP can connect to the database. <http://stackoverflow.com/questions/19280245/cakephp-database-connection-mysql-is-missing-or-could-not-be-created>
	
	'unix_socket' => '/Applications/MAMP/tmp/mysql/mysql.sock',
	// I also went to the MAMP start page (via the MAMP GUI in the dock), to see the settings/parameters I'd need to connect to the MySQL Server from my own scripts. Then I put these into my cakePHP project too.
	Host 	localhost
	User 	root
	Password 	root
	
* `PHP` - PHP is pre-installed on Macs, however, to get cakePHP working, I needed to use the (more up to date) PHP version on MAMP, rather then the default PHP that shipped with OSX Lion. This involved updating my bash profile as follows, to use the MAMP version of PHP <http://stackoverflow.com/questions/4145667/how-to-override-the-path-of-php-to-use-the-mamp-path>

		PHP_VERSION=`ls /Applications/MAMP/bin/php/ | sort -n | tail -1`
		export PATH=/Applications/MAMP/bin/php/${PHP_VERSION}/bin:$PATH
		// Now if I do php -v, it will show the PHP version that's on MAMP, rather than the default PHP that shipped with OSX Lion. 

The final condition to satisfy cakePHP was to install the cake debug plugin. I followed these guidelines <http://stackoverflow.com/questions/15124398/how-to-install-debugkit-on-cakephp> - but then ultimately had to drag the newly pulled in (via composer) plugin from the plugin folder to the app/plugin folder in my cake project. 
	
* `SASS` has a `Ruby` dependency, but luckily Ruby comes pre-installed on Macs. Ruby uses Gems to manage its various packages of code, such as Sass. Just follow this to get it installed <http://sass-lang.com/install> 