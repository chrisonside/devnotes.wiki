If you call WADE from app.php, WADE returns JSON. 

However, if you `var_dump($app['data'])` that data in your Silex app.php, it doesn't look much like JSON, even though when you run a PHP function to test if it is JSON, it says it is. 

We wondered if this was just how the Silex debugger outputted the results, but my theory after reading around was:

>…do you remember the cardinal rule of controllers? A controller always returns a Symfony Response object.

So.... even if WADE spits out JSON, I'm guessing a Symfony response object is created. This is backed up by:

```var_dump(gettype($app['data'])) /// result is Object```

So we now have a Symfony response object which we can manipulate or return to the view (for outputting object properties in Twig):

###### To view the Symfony Response object in JSON format within app.php

...you just json_encode() it and var dump it out:
 
	json_encode($app['data']);
	
##### But more likely, you'll want to return data in JSON format to the view

In this case, you don’t need to json_encode() the Symfony response object first - you just simply use the Silex JSON function, which I assume converts the Symfony response object to JSON. If you’ve called this Silex route via AJAX, you’d just parse the returned JSON data in the success function of your AJAX call on the client side.

	return $app->json($app['data']);
