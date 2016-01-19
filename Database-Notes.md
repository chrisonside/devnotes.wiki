#Databases

![database diagram](http://www.elated.com/res/Image/articles/development/mysql-for-absolute-beginners/database.png)

A database is just a structured collection of related data (***STRUCTURED DATA***)- managed by a DBMS (database management system), such as mySQL.

A DBMS is simply the software that manages databases.  Confusingly, DBMS are often called databases too. **Strictly speaking, the database is the data itself, while the DBMS is the software that works with the database.**

Web scripts then communicate with the DBMS in order to insert, update, delete and retrieve data in the database. 

<http://www.elated.com/articles/mysql-for-absolute-beginners/>

<http://www.elated.com/res/Image/articles/development/mysql-for-absolute-beginners/database.png>


#####Database models

Database models are simply different ways to organise data in a database. The relational model for example. Used by mySQL, PostgreSQL, SQLite, Oracle, MS SQL Server etc - hence the name RDBMS. 

####Why use mySQL
* It's open source (therefore free & you can modify it)
* mySQL is widely available, usually coming with most web hosting setups, also it can be installed on loads of platforms (for personal dev work - e.g. Mac, Windows, Linux etc)
* It works great with PHP

####Make sure to have the MySQL server running locally

Whilst most web hosting accounts come with MySQL pre-installed, if you're developing websites using MySQL, you also want to have the MySQL server running on your own Mac, so you can create and test your databases and code. 

#####There are two components to a mySQL server: 

1. mysqld - this is the MySQL DBMS that does the actual leg work of managing your databases. 
	* It runs all the time in the background, accepting connections from client programs, web scripts and so on.   

2. Various client & utility programs
	* e.g. mySQL - the command-line MySQL Monitor client used to issue commands to the server. 
	* Also programs like mysqladmin and mysqldump (for doing admin on databases and exporting and backing them up)

N.b. many MySQL installs also include documentation, header files for devs and the MySQL test suite. 

##After installing SQL Server on your local machine - how to issue commands

When you install the MySQL server, you also installed mysql, the MySQL Monitor - a command line client program used to connect to the server and issue commands. 

If you don't want to use the command line to issue commands, there are things like the web-based phpMyAdmin which is included in many MAMP packages. 

But I'm going to use the command line. 

	$ mysql -u root
	
-u tells the MySQL Monitor to connect to the MySQL server using the root user - the root user is always available with MySQL, and the default is that MySQL's root user doesn't need a password. This is fine for a development setup on your Mac, but a shocking idea for a live server - if you install MySQL on a live server, make sure to secure it properly. XAMPP also comes with some security scripts to automatically make your XAMPP installation more secure. 

##SQL statements

Structured Query Language is used to communicate with most DBMS, including MySQL. 

You can use SQL to: 

* create and delete databases and tables
* insert new data into tables
* update data
* delete data
* retrieve data

Examples: 
 
	select now(); - tell me the current date and time

	show databases; - list all the MySQL databases on my computer

	create database tearound;
	
##Where local databases are stored on a Mac

Running this SQL command shows you where the created databases are stored: 

	SELECT @@datadir, @@innodb_data_home_dir

	Which on my Mac was usr/local/var/mysql/

##Tables

As with all relational databases, MySQL organizes its data in tables. **Think of a table holding data in a similar way to how an associatve array in PHP holds data.**

A table consists of: 

* One or more fields (columns) - e.g. in a books table, one field for book title, another field for book author

* One or more records (rows) - a set of field values. E.g. 1984, George Orwell. 

#####Creating tables
**To create a table in MySQL, you need to create a SCHEMA for the table - a text file containing a series of SQL statements that create the table and define the table's fields.**

So the schema was an sql file that I created, then ran through MySQL to create the actual table. 

	USE tearound;

	DROP TABLE IF EXISTS drinks;
	CREATE TABLE drinks
	(
		id		int unsigned NOT NULL auto_increment,	#Unique ID for the record
		person	varchar(255) NOT NULL, 		drink	varchar(255) NOT NULL,		sugar	int, 				
		milk	bool NOT NULL DEFAULT '0',

		PRIMARY KEY		(id)
	);
	
######Adding the primary key

The last line inside the CREATE TABLE statement defines a key for the table. A key is also called an index, and in simple terms it makes it quicker to find data in the table, at the expense of some extra storage space.

We are making the id field a PRIMARY KEY. Each table can only have a single PRIMARY KEY; this is the key that uniquely identifies each record in the table. In addition, by adding this key, MySQL can retrieve an entry based on its ID very quickly.

######Creating the actual table

Then to run our table schema through MySQL and actually create the table, it's: 

	source /whatever/your/path/drinks.sql
	
You've said in your schema to use the tearound database, so MySQL Monitor will know which database to insert the table into. The /whatever/your/path bit is the path to your drinks.sql schema file, from the folder you were in when you ran MySQL. 

Another way to run our table schema through MySQL is as mentioned in this article - <http://www.elated.com/articles/cms-in-an-afternoon-php-mysql/>, where he didn't have the line of code in the schema saying which database to use, but rather once he'd finished the schema file, opened up a fresh terminal window, changed into the folder containing my schema file, then ran:
	
	mysql -u root -p chrisCms < chrisCmsArticles.sql
	
	#I didn't enter a password when prompted as hadn't set one.  
	#Just before this I'd run 
	select CURRENT_USER();
	to check what my MySQL username was - it was root.

Whichever method you use to create the table, you can then do: 

	show tables - to check table was created
	SHOW tables FROM chrisCms; #Likely you'll have to state which database to examine
	
	use chrisCms; #tell MySQL you want to work in chrisCms database
	
	explain drinks - inspect table schema to check it's correct

	desc drinks - another way to request to see the schema of drinks table 

#####Adding records to tables
	
To add a couple of records into the table: 

	INSERT INTO drinks (person, drink, sugar, milk) VALUES ("lee", "tea", 0, 1), ("erlen", "coffee", 5, 1);

#####Retrieving records

	SELECT * FROM drinks; #retrieves all records and displays them in the MySQL monitor
	
	SELECT * FROM drinks WHERE id = 2;
	
	SELECT * FROM drinks WHERE sugars > 2;
	
	SELECT person, drink, FROM drinks; # retrieves just the person and drink fields
	
	
#Creating your own CMS

So learning how to use PHP & MySQL together…

<http://www.elated.com/articles/cms-in-an-afternoon-php-mysql/>

Basic steps: 

1. Create database
2. Create articles database table
3. Make a configuration file

Our configuration file will be a PHP file that stores various settings for our CMS. The config file will be used by all the script files in our CMS. 

	<?php 
	ini_set( "display errors", true ); // Display errors in browser - set to false for live site, as security risk
	date_default_timezone_set( "Europe/London" ); // As our CMS uses PHP's date function, we need to tell PHP our server's timezone
	// Now define some CONSTANTS (I can call these whatever I like, these aren't PHP specific names)
	// First tell PHP where to find our MySQL database, then also store our MySQL username and password
	define( "DB_DSN", "mysql:host=localhost;dbname=chrisCms" );
	define( "DB_USERNAME", "root" );
	define( "DB_PASSWORD", "password" );
	// Set path names - the path to the class files, and where our script should look for the HTML template files 
	// (both these paths are relative to our top level chrisCMS folder)
	define( "CLASS_PATH", "classes" );
	define( "TEMPLATE_PATH", "templates" );
	define( "HOMEPAGE_NUM_ARTICLES", 6 );
	define( "ADMIN_USERNAME", "chris" );
	define( "ADMIN_PASSWORD", "password" );
	// We need to inlcude the Artcle class file, as it'll be needed by all scripts in our application
	require( CLASS_PATH . "/Article.php" );

	// Define a simple function to handle any PHP exceptions that might be raised as our code runs. 
	// Show the user a generic message, but log the actual exception message to the web server's error log.
	// This function improves security by handling any PDO (PHP Data Objects) exceptions that might otherwise display 
	// the database username/password in the page. PDO is a lean, consistent way to access databases (that uses a unified API).
	// Once we've defined handleException(), we set it as the exception handler by calling PHP's set_exception_handler function 

	function handleExeption( $exception ) {
	echo "Sorry, there's a problem. Please try again later.";
	error_log ( $exception->getMessage() );
	}

	set_exception_handler( 'handleException' );

	// Note that the exception handler is a quick and dirty way to handle exceptions - in real life it'd be more robust. 

	// In a live server environment, you'd also likely place config.php outside your website's document root 
	// (as it contains passwords/usernames. It's not normally possible to read the source code of a PHP script via the 
	// browser, but can happen if the web server is misconfigured. 
	// You can also use hash() to make a hash from your admin password, and store the hash in the config.php instead of the paintext password. 
	// Then at login, you can hash() the entered password and see if it matches the hash in config.php. 

	?>
	
#####Build the Article Class
Now we've set up the config file, we can build the Article PHP class - this is the only class in our CMS, and it 

* handles the nitty gritty of storing articles in the database
* retrieves articles from the database

Once we've built this class, it's really easy for our other CMS scripts to create, update, retrieve and delete articles.

######Example database code (this is a separate piece of work from the stuff above)
USE tearound;

DROP TABLE IF EXISTS drinks;
CREATE TABLE drinks
(
	id		int unsigned NOT NULL auto_increment,	#Unique ID for the record
	person	varchar(255) NOT NULL, 					#Person ordering drink
	drink	varchar(255) NOT NULL,					#Drink requested
	sugar	int, 									#Sugars requested
	milk	bool NOT NULL DEFAULT '0', 				#Milk requested

	PRIMARY KEY		(id)
);







	
	
	








