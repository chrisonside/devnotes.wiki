#curl, libcurl, PHP/cURL

Notes based on this tutorial - <http://www.startutorial.com/articles/view/php-curl>

`curl` - a command line tool for getting or sending files using URL syntax

`libcurl` - a library by Daniel Stenberg that allows you to connect and communicate to many types of servers with many different types of protocols (e.g. http, https, ftp etc). libcurl also supports things like http form based upload, cookies, proxies and user+password authentication. So you could for instance get libcurl to perform a task such as authentication to a password protected account and then fetch data from there. 

From <http://stackoverflow.com/questions/1347545/why-use-curl-instead-of-other-methods>

	1.2 What is libcurl?

	libcurl is a reliable and portable library which provides you with an easy interface to a range of common Internet protocols.

	You can use libcurl for free in your application, be it open source, commercial or closed-source.

	libcurl is most probably the most portable, most powerful and most often used C-based multi-platform file transfer library on this planet - be it open source or commercial.

	**Also, curl facilitates downloading data from multiple sources simultaneously with better efficiency than say file_get_contents() or file()**.

`PHP/cURL (aka curl in PHP)` - the module for PHP that makes it possible for PHP programs to use libcurl

##Steps for using curl in PHP

1. Initialise a CURL sesh
2. Set various options for the session
3. Execute and fetch/send data from/to server
4. Close the sesh

		<?php
			//step1 - initialise a curl sesh
			$cSession = curl_init(); 
			
			//step2 - set the options. Set the url we are sending the request to. Note we want to pull back content based on a google search on the term 'curl' - so we add a search term of curl using ?q=curl. 
		curl_setopt($cSession,CURLOPT_URL,"http://www.google.com/search?q=curl");
			
			// CURLOPT_RETURNTRANSFER tells curl to return the string instead of print it out
		curl		_setopt($cSession,CURLOPT_RETURNTRANSFER,true);
			// Set the options for our curl - e.g. CURLOPT_HEADER tells curl to ignore the header in the return value.
		curl_setopt($cSession,CURLOPT_HEADER, false); 
		
		// Execute the curl sesh using curl_exec
		$result=curl_exec($cSession);
		
		// Close the curl session
		curl_close($cSession);
		
		// Output the return string
		echo $result;
		?>

##Advanced tasks

If you are doing more advanced tasks with curl, it's a good 
idea to include: 

* curl_error() - if you're using a more advanced system, you should always use curl_error() to check the errors based on the return value(bool) of the curl_exec()
* curl_setopt() - there are loads of options. <http://www.php.net/manual/en/function.curl-setopt.php> for the manual file which explains the various options. 
