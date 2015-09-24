####Avoid global variables - fine to repeatedly set them locally within functions
Try and avoid setting global variables - it's much better to set them in a function, otherwise you might cause issues with your programme by global variables causing havoc.

It's much better to set variables within functions, so just give them a local scope. And don't worry about any performance dip by setting the variable each time you run the function - this performance hit will be absolutely negligible, and it's so much better to set the variable each time within a function than pollute the global programme with a global variable. 

####Deciding between a prototype and regular function

So when you say: 

	var custom = new Custom();
	
you are setting the custom variable as an instance of the Custom entity. 

Then within the Custom entity, if a function relates directly to the Custom entity it should be a prototype - if however it could just be a standalone function regardless of the Custom entity, then just make it a normal function. 

If you want to access any of the functions in the Custom entity from elsewhere in the programme (e.g. from elsewhere in your main.js file), you'd need that function to be a prototype, as then you can reference it via Custom (e.g. custom.functionName) 

####Decoding JSON in PHP
So when you do a curl to get data from an API, it simply returns a long `string` of data (e.g. '{"intro": ["one", "two"]}') - the string in many cases might just happen to be in json format.  

However, in PHP it's only when you run `json_decode($data)` that this string now becomes a PHP object, which you can then work with to target certain properties. 

	// So after something like $data = json_decode($data), we now have a php object along the lines of:
	
	$data
		intro
			Array
				"one"
				"two"
	 
	
	So you can now do things like: 
	$data->intro[1];
	 
	Where $data is the object, intro is the array, and [1] is an element in that array. 
	
####Sliders in javascript
My code for the Boots ads worked, however Ed approaches sliders/carousels different code wise. 

Whereas I had functions which said showNextSlide or showPreviousSlide, both with lots of code inside them, often similar or repeated, `Ed would have one main function which would get you to any slide you wanted`. Then, his click events on the next and previous buttons would simply call that one function, but simply passing in -1 or +1. Saves code and is much more flexible. 

####New sites in WADE
Add a new site in My Sites->Network Admin->Sites

Then within each site, you can add categories and tags

For each post, you can only have one feature image. If you select a gallery format though, you can have lots of images. 

<http://url-generator.eboucas.dcs-dev-web-01.bfb1.sites.ipcdigital.co.uk/index.html> lets you configure your API call - likely go HTTP, API Version 1, campaign name that gave it when setting up the site, and then add the nodes (one for each category that you set up) - also you can add a filter for each node, so perhaps a tag within that category. Stack your nodes and filters up, then click go, and your API call URL will be generated. 

You can add tags and categories on the fly, so at the same time you are adding a new post. 

You can add custom fields too. You have to make a call as to whether it's best to add custom fields or have separate posts. For example I was wondering whether to have separate posts for each video within one section (each with it's own ID and title) - however, in this case, as I knew the exact number of videos (3 in this case), it was appropriate to use custom fields. If there was going to be an unconfirmed number of videos, it would have made sense to create them as separate posts and loop through them in my code. 

As we aren't using Wordpress in it's traditional format, if you click on view post, it'll just default to Time Inc's homepage. This is expected. 

We are fine to use the github new site generator project as before - no special configuration is required, we are simply making an API call in our actions class. 

A note on the new site generator template - it's fine to add the correct URL retrospectively (if the PM's don't know it when you start creating your site). It's just a case of remembering to update certain config files before pushing it live. Don't worry about having the wrong URL initially messing up the Jenkins builds - Jenkins doesn't use the URL.  

#javaScript and jQuery notes

In javaScript, child (nested) functions can access variables from their parent functions (so you don't need to pass variables to those nested functions, they can get them anyway). 

I had tried to pass a variable to an annoymous function that was bound to a click event. But this would never work, as a annoymous function bound to a click event is expecting an event to be passed to it, so if you passed a variable instead, it would not come out as you expected it to (if you console logged that variable within the annoymous function). As above, there is never a need to do what I was trying, as all child functions can access their parent's variables. 

When it comes to naming jquery variables, whether you add a $ depends on what your script is getting back - so if have `var videoNum = $(this).attr('data-video-no')` this is using jquery, but is returning a simple string. So this is fine as var videoNum. But if you were doing something like `var $videoDiv = $('.video-handle')` this would be appropriate to use a $, as you are getting back a jquery object. 

#When a jquery object becomes not a jquery object
So if I had something along the lines of: 
	
	var $videos = $('.video-thumb');
	var $currentVideo = $videos[videoNum];
	var videoId = $($currentVideo).attr('data-video-id');
	
In this example, I needed the extra $() around $currentVideo, as $currentVideo is actually not a jquery object, and so I can't use the attr jquery method on it. 

$videos is a jquery object. However, as soon as I set a new variable that's a particular element of that array, this particular element is not a jquery object. And so when I ran my code it rightly said `$currentVideo.attr is not a function`

Actually, looking at that code, as $currentVideo is not a jquery object, I shouldn't have assigned it a $ in the variable name in the first place. Which would have made it more obvious that I needed the $() around the variable name in this case. 
