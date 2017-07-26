So when calling 'W' (our headless CMS API) from app.php, W returns data in JSON format.

We were unclear on exactly what happens then in app.php, as var_dumping the returned data in app.php shows it to be an object as opposed to a JSON string:

	// result is 'Object'
	var_dump(gettype($app['data’]));
	
And if you var_dump that object it's laid out like a PHP object. 

Reading around on how Silex handles data, this stood out: 
	
>do you remember the cardinal rule of controllers? A controller always returns a Symfony Response object.
	
So my theory is that even if W spits out JSON, a Symfony Response object is created.  You can then inspect or manipulate that object, or simply return it to the view. E.g. 

	if($app['data']->brand[0]->trialLive)...
	
	return $app['twig']->render('finished.twig', array(
                'competition' => $app['data']->brand[0]
            ));

###### To view the Symfony Response object in JSON format within app.php

...you just json_encode() it:
 
	json_encode($app['data']);
	
##### But more likely, you'll want to return data in JSON format to the view

In this case, you don’t need to json_encode() the Symfony response object first - you just simply use the Silex JSON function, which I assume converts the Symfony response object to JSON. If you’ve called this Silex route via AJAX, you’d just parse the returned JSON data in the success function of your AJAX call on the client side.

	return $app->json($app['data']);