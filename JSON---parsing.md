If you've made a call using AJAX and JSON is returned from an API, you’d need to parse the JSON to turn it from a JSON string into a javaScript object which you can then use in your page.

	JSON.parse() // native javascript option
	jQuery.parseJSON() // jquery option
	jQuery’s $.getJSON() parses response to javaScript automatically.  	
If you're calling an API from a silex route and the API returns JSON to the app.php, Silex will (I think) turn the JSON into a Symfony Response object. So you can either:
	
	json.encode() // e.g. if you want to var_dump out the Symfony Response object in JSON format from within your app.php

Or more likely, you'll just want to provide data (to the view) in JSON format, so you don't need to do json.encode(), rather you'd just use the Silex json function:

	return $app->json($app['data']);
	// And then in your view, parse the JSON in the success function of the AJAX method that called the Silex route (unless your AJAX method was $.getJSON, in which case the parse is done automatically) 