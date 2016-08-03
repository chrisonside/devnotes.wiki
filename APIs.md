#APIs

When you create an API for your website/app, you are basically creating a website that external devs can access to pull data. Some APIs allow external devs to POST, DELETE and PUT too (known as RestAPIs, which are APIs that are built with GET, POST, DELETE and PUT at their heart.). 

Here's an intro to the Workstack API:
`Welcome to the Workstack API reference.  
The Workstack API is organized around REST. Our API has predictable, resource-oriented URLs, and uses HTTP response codes to indicate API errors. We use built-in HTTP features, like HTTP authentication and HTTP verbs, which are understood by off-the-shelf HTTP clients. JSON is returned by all API responses, including errors.
Every API Request must include the api_token parameter to authenticate the user. Without it the server will return a 401 Unathorized message.`

Lots of APIs though will not want you to be deleting or posting - the Nasa API for instance just allows you to make GET requests to retrieve data.

So creating an API for external devs amounts to creating an agreement as to what data they can get, and in what format it will be returned. 

Of course, external devs don't need an API to access your website data - they could just strip your website's data with a line of code. However, this is shortsighted and unsustainable, as if there is no agreement in place, then if the website you're stripping updates how it does things, your script will be out of date and your app will break. 

If you are interacting with an official API, that agreement in place gives security to both parties - you (the external dev) have security as you'd know that the data you were pulling would always be available, and it'd be available in the format you were expecting. 

Versioning in APIs is common (and is included in Ed's API too) - basically if the people controlling the API decide that they want to structure data in a different way, they'll release a version 2 of the API, however those external http requests based around version 1 will still work fine (unless version 1 is eventually deprecated - external devs would be warned in messages way beforehand though).
 
So you don't make API requests from your html mark-up - you'll make the API request from your PHP or JavaScript (or other programming language). 

In Ed's API for example, you'd make the API call in your js file, AJAX would be used to bring back a JSON feed, then you'd use jquery to echo out content to the page. 

In a PHP app, you might well use cURL to make a GET request, pull back a JSON feed and set the result to a variable/variables, which are then passed through to your partials. 

cURL is simply a browser, like Chrome. But you can use cURL in the command line, and so it's popular for making requests from PHP applications to APIs. But you definitely don't need cURL as an essential when it comes to API's - it's just one tool available to you when interacting with APIs. 

So with Ed's API, in our main.js file, you'd do an API call like: 
	
	function init() {
		fetch('url-for-the-api-goes-here/api/v1/postgroups?people:filter[tag]=people&people:filter[orderby]=menu_order&people:filter[order]=asc&intro:filter[tag]=intro', {
			intro: populateIntro,
			people: populatePeople
		});
	}
	
	// Then you'd use jquery to target a div and populate it
	function populateIntro(data) {
		var template = getTemplate('intro');
		var html = template({
			title: data[0].title,
			content: data[0].content
		});

		$('#intro').html(html);
	}
