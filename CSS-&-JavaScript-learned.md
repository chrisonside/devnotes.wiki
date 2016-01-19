#JavaScript 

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
 
#Nested functions & what they can access from their parents

In javaScript, child (nested) functions can access variables from their parent functions (so you don't need to pass variables to those nested functions, they can get them anyway). 

I had tried to pass a variable to an annoymous function that was bound to a click event. But this would never work, as a annoymous function bound to a click event is expecting an event to be passed to it, so if you passed a variable instead, it would not come out as you expected it to (if you console logged that variable within the annoymous function). As above, there is never a need to do what I was trying, as all child functions can access their parent's variables. 

#Naming jQuery variables

When it comes to naming jquery variables, whether you add a $ depends on what your script is getting back - so if have `var videoNum = $(this).attr('data-video-no')` this is using jquery, but is returning a simple string. So this is fine as var videoNum. But if you were doing something like `var $videoDiv = $('.video-handle')` this would be appropriate to use a $, as you are getting back a jquery object. 

#When a jquery object becomes not a jquery object
So if I had something along the lines of: 
	
	var $videos = $('.video-thumb');
	var $currentVideo = $videos[videoNum];
	var videoId = $($currentVideo).attr('data-video-id');
	
In this example, I needed the extra $() around $currentVideo, as $currentVideo is actually not a jquery object, and so I can't use the attr jquery method on it. 

$videos is a jquery object. However, as soon as I set a new variable that's a particular element of that array, this particular element is not a jquery object. And so when I ran my code it rightly said `$currentVideo.attr is not a function`

Actually, looking at that code, as $currentVideo is not a jquery object, I shouldn't have assigned it a $ in the variable name in the first place. Which would have made it more obvious that I needed the $() around the variable name in this case. 

#Targeting html elements in your javaScript

Ed uses js- or id's to target html elements in his javaScript. 

#Getting the HTML DOM element within the jQuery object
`container = $('.dc_container').get(0);`
This will get the html DOM element (ie the node) within the jquery object. If you wanted to change a CSS style on a jquery element for example, you couldn't do it on the jquery object, so you'd need to target the DOM element within. 

#CSS

###50% vertical align issues
50% vertical align doesn't work if parent has min-height in %, has to be height in %
absolute positioned divs don't respect padding of parent - unless you forget to position one of the axis (e.g. you forget left: 0;) - then it will respect that padding value. 

###CSS Animations
CSS animations (and transitions) don't work in IE9 - better to use jquery animate effects for more consistent browser support.

###Opacity zero compared to display none
Opacity - setting something opacity 0, means it's still there and so will get the clicks. Whereas if you set it to display none, then it will be taken out of the flow of the page and so things behind that now removed element will get the clicks. 




