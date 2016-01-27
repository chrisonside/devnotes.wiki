#TH JavaScript #3 - AJAX

AJAX stands for Asynchronous JavaScript & XML. 

Technically it's official name is really XMLHttpRequest Object (shortened to XHR object) 

**Simply, lets you updated HTML without loading a new web page**. Happens on Treehouse, Google Maps, Facebook, Twitter...

E.g. if you search in `google maps`, you stay on the same web page, just get a new map and some of the user interface elements change. Same as when you zoom in or drag around to other parts of the map. `Just part of the parts of the page are being updated, thanks to Ajax`.

Ajax is also to thank when you get infinite scroll on things like Twitter (where it pulls in more tweets as you scroll to the bottom of the current list of tweets).

On Reddit (and probably the Watford Observer website/forum), if you up-vote a story,you don't update the web page, but your vote is sent to the server using AJAX. 

So AJAX gives us another faster and more user friendly way to update our web pages, that feel more responsive to users and don't waste their time waiting for page refreshes, and act more like desktop applications.

* AJAX lets you build pages that can ask for information from a web server (Request) using JavaScript
* The web server returns data to the browser (Response)
* JavaScript does something with that response - so processes that data, usually to selectively change parts of the web page. 
* The amount of data returned by the web server is usually much less than for a full web page
* Which is why AJAX can make your pages feel fast and responsive. 

####Acronym explained

Asynchronous - refers to how the request is sent to the server. When a web browser makes an AJAX request, it doesn't stop everything it's doing & just wait for a response. Everything will keep running, including your javaScript, it all keeps ticking over.

You can send out multiple AJAX requests (one after another), but bear in mind that you `can never tell` which will come back first, as some might get returned quicker than others, depending on server response times, complexity of the request & internet traffic. 

So `JavaScript is used to send out the AJAX request, to process to the incoming response, and to update your page`. 

XML - Extensible Mark-up language. Originally, XML was seen as the format server responses should be sent in, but it's not the only format you can receive data in, indeed it's not even the most common method now. 

Things you might request using AJAX: 

* A simple request for a web page
* A text file
* A search sent to a database
* A complete form full of information

Good example is `signing up to an email newsletter`  - you click on sign up, and a request is sent to the server, which enters your email into the database, and a response is sent back, ultimately showing a success message to the user, without refreshing their page. 

You can see AJAX requests in action by right clicking in the console and selecting to highlight `LogXMLHttpRequests` - shortened to XHR in the console log. 

There is a server side part of the AJAX equation, (not covered in this course), which requires one of the various server side programming languages & frameworks, like PHP, Python, Ruby on Rails, Java, .Net etc.

##How AJAX works - steps:

1. `Create an XMLHTTP Request Object` (tells the web browser to get ready - you want to send an AJAX request, and the web browser needs to do the legwork in creating an object that has all the methods required to send and receive data)
2. `Create/define a callback function` - i.e. the programming I want to run when the server returns its response - so when you process the returned data, and update the HTML on the page (just like when server sends new map tiles to google maps).
3. `Open a request`
		
		Give the browser two pieces of info: 
		The method the browser will use to send the request (usually GET or POST)
		And URL where request is sent

4. `Send the request` to the web browser.


So in your code, you'd include the following javascript: 

Step 1) Create an XMLHttpRequest Object:

	var xhr = new XMLHttpRequest();
	// You need to create a new XMLHttpRequestfor each AJAX call on the page
	
Step 2). Define the callback function (which is also an event handler in this case, handling things after the onreadystatechange event): 

Think of a callback as like leaving a note to the browse... give me a call when you're ready. To trigger the callback code, we use a special browser event (event is something that happens in the web browser) - e.g. submitting a form might be an event, but the callback might be code to then validate that form.
	
`AJAX comes with its own set of events` - we can add programming to respond to those events
The most important is `onreadystatechange event` - triggered whenever there is a change in an AJAX request, like opening a request, sending it, or receiving response.

	xhr.onreadystatechange = function() {
		if(xhr.readyState === 4) {
			document.getElementById('ajax-div').innerHTML = xhr.responseText;
		}
	}
	
The XMLHttpRequest object keeps track of the state using a special property called readyState, which has different values depending on the state of the AJAX request (4 means the request is done, and the server has sent back a response).

Also, ever XMLHttpRequest object has a property called responseText - the information that the web server sends back.

3). Open a request

Every XMLHttpRequest object has a method called open(), which prepares the browser for sending the request. 

	xhr.open('GET', 'sidebar.html');
	// Expects 2 arguments:
	// request method (GET, POST, PUT, DELETE etc)	// GET to send request for data
	// POST if sending data, like data from a form, for the server to save in a database
	// Use POST when you're sending data that's going to be saved in a database
	
	// And URL where the request is going.
	// This URL could point to a file, or a server side progam on your web server.
	// In this example, he was just pointing to a file on the workspace, hence the super simple sidebar.html file.

4). Send the request

The previous 3 steps prepared the browser and gave it all the info it needed to make the request, but now to actually send it. 

	xhr.send();
	// In this case, we are just requesting a chunk of HTML, so we don't need to provide any arguments to send() method. 
	// However, when you need to submit information to the server, like the user's input from a web form, you can pass the send method that data. 
	
***Each stage in the AJAX process involves a `ready state` - when a browser reaches a new step in the process, the `readystate of the request changes`.
	
##Ajax Response formats

Web Servers usually respond to AJAX request with a `text response` - could be a simple message like 'ok' or message received - so a HTML text snippet - for example if you submit a simple form, like submitting your details to a newsletter sign-up, then rather than take you to a new page, the AJAX response might just issue a text response which says you were successful in sending your details. 

Or you could use AJAX to request a `static file` - meaning a file sitting on the web server. 

If you're dealing with lots of data coming back from the server, it's a good idea to have a structured data format - so data that is ordered consistently, has identifiers that indicate what the data is, and is easy for javaScript to analyse and use - the process of breaking the data up into easily accessible chunks, is called parsing. `Two common data interchange formats are XML and JSON`. 

Whilst XML is ok, it takes a bit of work to get that working easily with javaScript - so JSON more commonly used when working with AJAX applications - `JSON is a more JavaScript like data format`.


##Summary

	<script>
		var button = document.getElementById('click-me');
		
		var xhr = new XMLHttpRequest();
	
		xhr.onreadystatechange = function() {
			if(xhr.readyState === 4) {
				document.getElementById('ajax-					div').innerHTML(xhr.responseText);
			}
		}
	
		xhr.open('GET', 'sidebar.html');
		
		var sendAjax = xhr.send();
	
		button.onclick = sendAjax;
	
	</script>
	
	<button id="click-me">Click me</button
	

#### More complex requests (than just requesting a chunk of html)

Frequently when working with AJAX, you'll be working with dynamic data on the server side, so rather than just asking for a chunk of html, you'll be asking for the latest tweets from a friend's Twitter page for example. 

Say you wanted to retrieve the latest photos from your flickr account, or grab new tiles on google maps, you'd need to send the server some information. You can do this by adding data to the URL sent to the server.... 

You can use query strings in your request for the above - the query string data helps the web server to choose/control the output of its response

	http://website.com/employees.php?lastName=Reidy
	
Commonly, the data in a query string is used to search a database, and return just a single record or subset of information. 

Query string = one or more name/value pairs (separated by &).

##General rule, is that: 
* If you're requesting something from a web server, like a chunk of HTML, search results, or photos from a flickr account, or tweets, it'd be GET. 
* If you're sending information to be stored in a database, if the data is sensitive, or if you're sending lots of information from a form, use POST (you can use GET in conjunction with a form, if the form info is not sensitive and is to make a simple request (or GET) from a web server).

POST and GET requests require some encoding for characters which are considered special (characters which would otherwise mean something in the context of the URL, so you need to encode them to avoid unwanted functionality occurring): 

	& => %26
	space => +
	+ => %2B
	
A disadvantage of the GET method is that all the info is sent in the URL - not good for sensitive data. It would also show up in the browser's web history, and in the web server's log files.

Also, IE can only handle URLs that are 2083 characters long, so it limits the amount of data you can send. So if you need to send lots of info, like a blog post, the GET method isn't great. 

###POST

POST - sends data separately from the URL, in the body of the request = more secure, and lets you send more info to the server.

With POST, you also need to set up a special header for the request - an instruction sent to the server, telling it what type of data it should expect. 


#AJAX Limitations

So we know AJAX can make request of a web server, and get responses back, but there are limitations on how you can use AJAX.

`AJAX is normally limited by a web browser's same origin policy`, which controls how javaScript can access content from a web server. `In general, you can use AJAX to communicate from one page to another on the same web server, but not to access other web servers`. So in general, you could't have a webpage on your site using AJAX to communicate with another website, or a bank's website for example. 

Also, `switching from http to https isn't allowed`. 

You `can't switch port numbers`. The browser won't allow this either - so if you try and switch from the default port of 80 when doing your AJAX request, that'd be a no. 

You `can't switch hosts`. So you can't be on www.mypage.com and request a page from db.mypage.com - even though they share the same domain (mypage.com), they are different hosts (www and db)

##Circumventing same origin policy

So what about when it comes to requesting information from 3rd party sites, like Google Maps, Twitter, or Flickr etc...? These assets are all on different domains from my own site... There are ways to circumvent same origin policy. 

1). Create a Web Proxy

Web servers are not limited by the same origin policy (in the same way that browsers are), so a web server can request data from servers at other domains. 

So on your server, you can set up a script using PHP (or Ruby on Rails), that asks for other information from another web server. Then you can use AJAX to talk to the script on your site, which talks to the other site (which the browser would have blocked), thus getting you your information. This makes sure that the AJAX part stays within the same website and obeys the same origin policy. 

2). JSONP - JSON with Padding

This relies on the ability to link to javascript files across domains. Browsers actually do allow many types of cross domain links - e.g. you can link to photos on other sites, to CSS files and javaScript files across different domains (this is how a CDN works for example)

So JSONP relies on this features - instead of using AJAX to contact another web server, you load a javaScript file from the other site, which is perfectly ok with the web browser. This contains the information you are after. 

jQuery provides a really easy way to use JSONP

3). CORS - Cross-Origin Resource Sharing

This is a recent method, and is a w3 recommendation already implemented in most modern browsers. It requires set up on the server end, but allows servers to accept requests from other domains. 

It also allows for even more complex types of authentication that require the web browser to show credentials before the web server will provide any response. 

##Also remember

Ajax doesn't work unless you're viewing your page through a web server (LAMP, WAMP is fine)! Bare this in mind when doing dev work (if you open your site directly in a browser without going through a web server, your AJAX won't work).

#Practice

	var xhr = new XMLHttpRequest();
	xhr.onreadystatechange = function() {
		if(xhr.readyState === 4 && xhr.status === 200) {
    		var sidebar = document.getElementById('sidebar');
    		sidebar.innerHTML = xhr.responseText;
    	}
    };
	xhr.open('GET', 'sidebar.html');
	xhr.send();

##More on readyState & HTTP status properties

readyState goes from 0 (when XMLHttpRequest object is created) to 4 - 4 is the key readyState for us in the example above. 

`4 is when the web server has sent everything it is going to send`. 

However, you often want to check for more than just the readyState of 4, what if the request gets stuck along the way, which could happen for any number of reasons. 

You could use the `status property` (the HTTP status code is another property of the request object) to help you too: 

	var xhr = new XMLHttpRequest();
	xhr.onreadystatechange = function(){
		if (xhr.readystate === 4 && xhr.status === 200 ) {
			// Then do something
		}
	}
	
The status property of the request object, is a number sent from the web server. 

	200 = ok (standard response for a successful http request)
	Other numbers are usually bad...
	404 = status for file not found
	401 = not authorised to access the url
	500 = server has an error, or when the server side programming that's processing the request isn't working

You can use the status property in your programming, for instance you could have a function which says if the status code is 200, do this code, but if it's a 404, display this message, else if it's a 500 status, show this message etc. 

There is also a property called `responseText`, which tells you what the status is in words (e.g. ok, not found etc). You could even use that in your programming. 

	if(hr.status === 404) {
		alert(xhr.responseText);
	}
	
####When to display error messages
	
It's very common, if you're doing an AJAX request for a little section of a web page, to not display an error message if it can't pull the data through - the users probably won't realise a little piece of the site is not pulling through, so you don't want to draw their attention to it by inputting an error message!

However, if you are getting people to fill out a form and then post this using AJAX, if there's an error, it's more helpful to draw the users attention to it, and display a message saying what's wrong, and can they try again...


##Formats we'll receive data in

`To a web browser, the response, whether plain text, html or jSON, is simply a text response - a string of characters`.

So far we've talked mainly about a web server responding with a text response - plain text or HTML - this is very common. 

But it's also very common for the web server to send data in the JSON format (and sometimes XML) when working with AJAX.

Whilst XML is a reliable data format, it doesn't work well with javaScript.

`JSON is a way to use javascript to pass data around, ` using basic javascript arrays and objects to store data.

###But remember: 
To a web browser, the response, whether plain text, html or jSON, is simply a text response - a string of characters.

##Vital to remember about JSON
`Even though javaScript is formatted to look like javaScript, it ISN'T javaScript - it's a plain text string, just a bunch of characters that have no magical significance to your web browser.`

***So in order to use JSON data, we need to take this string, and covert it into javaScript.***

This is known as parsing - and all web browsers can do it easily, with one simple command.


###2 ways to format JSON

* Using array notation
* Using object notation

It's common to combine both.

The problem with using arrays alone is that it's hard to tell what array elements are used for (you are just guessing based on their value, as there is no key). `That's where the object part of JavaScript Object Notation comes in handy`.

javaScript object is a set of property/value (key/value) pairs, the key simply being a name to identify that property.

####There is an additional requirement for JSON objects compared to regular javaScript objects...

In JSON, you need to put double quotes around the key names (in javaScript, no quotes at all are required around the key names)

In JSON, strings also require double quotes (unless it's a number or boolean).

You can use JSONLint to check your JSON. Errors with JSON will get picked up by the console too.

As soon as you have your data in a JSON format, it's easy to use javaScript to extract data from it. 

##Note

Also in the example they looked at on this course, they were only examining the JSON exchange of data from the front end, so just looking at the javascript that's needed to send the AJAX request and then processing the results. In real life, you'd also have to consider the programming on the server, like PHP, Python or Ruby, that receives the request and sends back the response. 

**Note that it's rare to have to hand code JSON, as it's usually programmatically created by the web server.**

##The following are all valid JSON:

	1). An array of values
	
	[
		"AJAX Basics", 
		"JQuery Basics"
	]
	

	2). As a javaScript object containing property name/value pairs

	{
		"course1" : "AJAX Basics", 
		"course2" : "jQuery Basics"
	}
	
	
	3). As an array of javaScript objects
	
	[
		{
			"course" : "AJAX Basics"
		},
		{
			"course" : "jQuery Basics"
		}
	]
	

###Practice

var xhr = new XMLHttpRequest();
xhr.onreadystatechange = function() {
	if(xhr.readystate === 4) {
		var employees = JSON.parse( xhr.responseText );
	}
}
xhr.open('GET', 'data/employees.json');
xhr.send();

// Note that in a real life application, we would point to a server side script that would dynamically generate this JSON data with the most current information on our employees, but in this example we are using a plain text file (employees.json).

If before the parse, you had done:

	console.log( typeof xhr.responseText );

It would have said 'string' in the console. As it's still just a string at that point, and needs to be converted to real javaScript.

`JSON.parse is built into all web browsers, even IE8. It takes a string, and trys to convert it into a javaScript object`. In  our example, the text response from the web server was a JSON formatted string, from the employees.json file. 

If your JSON is not formatted correctly, or is not JSON, and you try and parse it using JSON.parse, you'll get an error in the console.

`When the JSON.parse method is complete, it returns a javaScript object`. 

In our example, JSON.parse had converted the JSON string into a javaScript array of elements, that we can manipulate with javaScript. (Note that unlike other programming languages, arrays are considered a type of object in javaScript).  

If you now did: 

	console.log(typeof employees);
	// console would say `object`.

And if you now wrote:
 
	console.log(employees)
	// console would come back with an array of objects
	
####Proessing the JSON data - (i.e. once you've parsed the JSON data into usable javaScript, what next)

It's time to look at how to output that data to your page. It's common to do a simple mockup with html and css, to show how you want your page to look like after you've updated its content with JSON & AJAX. Then work backwards...

	var xhr = new XMLHttpRequest();
	xhr.onreadystatechange = function() {
		if(xhr.readyState === 4){
			var employees = JSON.parse(xhr.responseText);
			var statusHTML = '<ul class="bulleted">';
			for(var i = 0; i < employees.length; i++) {
				if(employees[i].inOffice === true){
					statusHTML += '<li class="in">';
				} else {
					statusHTML += '<li class="out">';
				}
				statusHTML += 'employees[i].name';
				statusHTML += '</li>';
			}
			statusHTML += '</ul>';
			document.getElementByID('employeeList').innerHTML = statusHTML;
		}
	}
	xhr.open('GET', 'data/employees.json');
	xhr.send();
	
So in this example we load the JSON data file via AJAX, and then use javascript to convert this data to HTML.

In a real life application, we'd probably be receiving data that was retrieved from a database and converted into JSON by a web server. ***But all of the programming at our end would be the same.***

#####If you have multiple AJAX requests, remember to use different variable names for each!

So `not just var xhr` each time or you'll overwrite other AJAX requests. 