# JavaScript Object Notation - JSON

So JavaScript objects: 

* provide a structured way to store data
* give you one location to store a lot of information
* let you organise that information as easy to access key value pairs

**`Because objects provide such a great way to store and access data, they've become the model for one of the most popular data exchange formats on the web - JSON`.**

JSON is commonly used in combination with AJAX, to exchange data between a server and a web browser.  

E.g. using AJAX, a browser could: 

* request a list of the latest photos uploaded on the Flickr website
* the `information for those images is sent in JSON format, which can easily be converted to a javaScript object` and used to display those images on a webpage 

Other examples:

Web servers also exchange information with each other using the JSON format. For example you could build a programme in PHP, that sits on your web server an talks to Twitter - if you use  web server to request that Twitter sends you the latest tweets that feature your hash tag. The data Twitter sends your web server is in JSON format. 

There are even databases that use JSON to send and receive data, to update and read from a database. MongoDB for instance. 

Treehouse uses it to store data about users - <https://teamtreehouse.com/christopherreidy.json>

Good plugin is JSON view for Chrome - lets you read JSON easily. 

## Note - JSON is not the same as a JavaScript object

JSON looks just like a JavaScript Object Literal - however, it isn't exactly the same...

`JSON is really just a string` that is a series of characters - so letters, numbers, symbols, inside of quote marks. 

Web servers are awesome at sending strings of text around the internet - after all, that's all HTML is (a string of tags and words).  

So JSON is a string that's formatted just like a JavaScript Object Literal - but why? Because `once a web browser gets a hold of that string, it can easily convert it to a pure JavaScript object - and you can then use your own programming to work with that pure JavaScript object`.

In order to `convert a JSON string into a JavaScript object`, the pure JavaScript approach to this is using the `JSON.parse(jsonString);` - there might be alternatives for different libraries and frameworks, but this is the pure javascript way. 

# JS Fiddle for searching student records

<http://jsfiddle.net/chrisonside/mm4nmbq9/2/>


# jQuery

Relates to the interactive layer

So you have

* mark-up - HTML
* presentation - CSS
* Behaviour and interactivity - JavaScript/jQuery

Mid 2000s, several pieces of JavaScript software, know as javascript libraries, emerged - jQuery being one of them - to simplify the adding of interactivity for web dev.

`jQuery is just like any other function - you call it using the dollar sign, then pass it parameters (selecting which element to target), then the selected elements get returned. You can then add any of the jQuery methods on them to add interactivity and behaviour.` *JQUERY DOES THIS BY MANIPULATING THE DOM*  

#### Unobtrusive javaScript

Unobtrusive javaScript is all about putting user first and making website function regardless of the user's device, browser or connection. 

<http://blog.teamtreehouse.com/unobtrusive-javascript-important>
It is the separation of behaviour from markup or structure. Just like the CSS gurus of old taught us there should be a separation of layout from markup, there should be a separation of behaviour from markup. That’s HTML for the content and structure of the document, CSS for the layout and style, and Unobtrusive JavaScript for behaviour and interactivity. 

`It boils down to this: your site, and it’s content, should still be accessible when JavaScript is unavailable – the only way to guarantee this is by employing Unobtrusive JavaScript techniques.`

#### jQuery

* helps you obtain the goal of unobtrusive javaScript according to this video...
* is a piece of software/a javascript library - so basically a collection of javascript code. jquery is javascript. 

So you can use jquery like a function - jQuery() - shorthand is $()

If you feed the jquery function with a string of the selector you want to add behaviour to - `what the jQuery function returns, is the jQuery representation of those matched elements`.  

`Because it's a jQuery representation of those matched elements, you can call additional jQuery methods on them to add interactivity and behaviour.`

Good to refer to the <api.jquery.com> documentation as you work. 

jQuery employs principle of least surprise - so if you know one method called hide(), you can take a guess that there's another method called show()

#### Completion functions

Quite like this phrase. Loads of methods have an optional completion function parameter. For example you could have $( '.book' ).show( 'slow'); or you could add a completion function:

$( '.book' ).show( 'slow', function() {
	// What goes here will happen after book selector has shown
});

#### Method chaining

jQuery helps you reduce repetition in your code with method chaining. 

So adding methods after each other to affect the same selected elements. 

Chaining works because most jQuery methods return the element selected - so the hide method for example will return the selected element. 

	$( '.book' ).hide(); // Will return the selected book element.
	
And so as most of the jQuery methods return the selected element, you can then chain another method and it will get to work on that selected element. 

jQuery chain able functions run from left to right. Subsequent chained methods won't run until the first chained method is complete (and has returned the selected element to work on)

	$('.div').hide(2000).show(2000);
	
## The DOM

When the browser reads the html file, it creates a tree like structure of nodes - the DOM tree / Document Object Model. 

A node is a branching point that reveals more nodes. E.g. html (reveals head and body, body reveals container div, container div reveals h1, p, etc)

The DOM can be interrogated in your code to find out more info about the page. 

`But as well as interrogating the DOM, it can be manipulated`

E.g. manipulated as in html elements being added or removed - you use javaScript for this. Historically browsers didn't agree as to how to manipulate the DOM, but frameworks like jQuery helped smooth over any inconsistencies. 

`Whilst most modern browsers now agree on the DOM implementation, the javaScript can often be lengthy - people use jQuery for ease of use and backwards compatibility`. 

## Working in inspect element

cmd shift j

The document object can be accessed in the console by using the document variable - every browser has this defined:

	document
	
Everything in the html document hangs off this document object. E.g. this would bring back an array of all of the children in the head of the document (so all the script tags and meta tags in the head etc) 

	document
	document.head.children

You can access an element in that array by passing in an index. E.g. this time on the body 

	document.body.children[0];
	
This is a very brittle way to programme though, as you don't know that element will always be first in the DOM (you might make mark up changes).

Main takeaway is that everything in the DOM can be accessed programatically.  

#### Traversing the DOM

The process where you can move around the DOM from one element to another is called traversal.

So we did it just now, going from the document to the document.head.children to the document.head.children[0]. 

But modern browsers allow you to select elements in a less brittle way: 

	document.getElementByClassName('targetDiv');
	// You don't need a . before targetDiv, as you've already said you want to get a class name. 
	
You can of course run this command in the console, just as you can in your javascript.

You can also use an index if you like: 

	document.getElementByClassName('targetDiv')[0];

If you're calling elements by ID or class name, there are various javascript methods to use but they vary slightly (especially across older browsers) - therefore jQuery is best as it's simple and works across all older browsers, simply calling elements by their CSS selectors, whether that be an ID or class.  

`So you can manipulate the DOM using javascript, but it's easier to do using jQquery`.


## Key components of the jQuery API

`DOM Manipulation methods`:

* Add/remove HTML elements
* Update/read HTML element attributes (e.g. check if an element has a class or not)
* Transform HTML elements (e.g. hide or show elements or cause some sort of transformation effects to happen. `Manipulation over time`)

`Traversing the DOM methods`: 

* Moving from parent element to its children
* Moving from child element to its parent
* Moving from sibling to sibling elements

`Event methods`:

* Keyboard and Mouse events

## jQuery API documentation

Note that in the jQuery API documentation, some methods are duplicated in the various `documentation categories` - so addClass for instance appears in both the Attributes and CSS documentation categories. 

`Dimensions` is a handy category as there are methods for getting and setting the CSS dimensions for the various properties (handy when doing custom animations).

`Effects` is also a useful category. So this covers `manipulation over time`.

`Events` - so when a user interacts with a thing. E.g. user clicks mouse, or presses key, or resizes window. 

`There are also special events which are triggered by the browser itself when something happens`.

`Offset` - this category is to help figure out the offset of a particular element, whether from the top or left, or from a parent or from the document element as a whole etc. Lots of methods available. You can both query and animate the offset in some circumstances.

`Traversing` - all the methods you want to traverse the DOM and then also to manipulate the DOM while you are traversing. 

`Selectors` - very useful, shows you lots of selectors, some of which you'd only use for behaviour (you'd be unlikely to use them in your CSS). You can also learn a bit about CSS by looking at this section. 

When coding jquery, consider first what you're doing - `am I traversing the DOM or also manipulating it? Am I adding events? etc.`

#Document ready - ready() method in jQuery
When it comes to using jQuery, you want it ready once the DOM hierarchy has been fully constructed. So we use the ready() method for this.

N.b. This is better than the load event, which is when the page (including images and so on) is loaded. But we want jQuery ready for action once the DOM tree has been constructed by the browser. 

So we'd have something like: 
	
	function myCode() {
		$('.warning').hide().show('slow');
	}

	$(document).ready(myCode); 
	// The reason we don't call myCode with parentheses here, is that we don't want to call the function ourselves, rather we want jQuery to run the code when it's ready to. 
	
That's a key point I think, as to why you sometimes call functions with () and sometimes not - it makes sense that if you include the () you'd call the function right away, whereas not having parentheses gives more control, and means the function is only called when our programme wants it to be called. 
	
Would also work if you used a function expression: 

	var myCode = function() {
		$('.warning').hide().show('slow');
	}

	$(document).ready(myCode); 
	
Or you could use an anonymous function, very common in jQuery.

	$(document).ready(function() {
		$('.warning').hide().show('slow');
	});
	
If you are calling jQuery at the very bottom of your mark-up (before closing body tag), you don't really need the ready() function, as you can assume the DOM tree has been constructed up to this point already. So if you want to dive straight in with your jQuery and start manipulating nodes above where you call jQuery, you can do this without requiring the ready() function. 

And it's best practice to include jQuery at the foot of a page, to improve user experience. 

It's common to use the CDN version too, as users will download it quicker from the servers around the world, also they might already have that version cached from that CDN already, if they've visited your webpage before and it's the same version. 

#### jQuery documentation notes

So for the ready() method for example, it gives an example of: 

	$( document ).ready( handler )

If you scroll up the documentation, it provides info as to what that handler could be - in this case a function, which executes after the DOM is ready. 

Handler − a function that executes each time the event is triggered.

Note that a Click Handler is slightly different - it is also a function that executes each time something happens, but in this case, specifically after a click event - $('button').click(); - If you wanted, you could have another handler (e.g. an anonymous function) inside of that click handler. 

# Four P's of problem solving

#### Preparation

* get jQuery in the project. 
* Set main aim and solution

#### Plan

* Pseudo code for how to do it


#### Perform
e.g. of the first three P's in action:

	// Problem to solve: Prevent spoilerphobes from seeing spoilers
	// Solution: Hide spoilers and reveal them through user interaction


	// 1. Hide spoiler
	$('.spoiler span').hide();

	// 2. Add a button
	$('.spoiler').append('<button>Reveal Spoiler</button>');

	// 3. When button pressed
	$('.spoiler button').click(function() {
		// Show spoiler
		$('.spoiler span').show();
		// Get rid of button
		// When using a handler (in this case the annoymous function) within a click handler function like this, you can use a special VARIABLE called this, which refers to THIS OBJECT that something is happening to.
		$(this).remove();
	});

#### Perfect 
Say if you wanted more precision, and there were for instance different nodes with the class name spoiler, you could update the code. That way you would only be targeting the specific spoiler clicked on.

	$('.spoiler span').hide();

	$('.spoiler').append('<button>Reveal Spoiler</button>');

	$('.spoiler button').click(function() {
		$(this).parents('.spoiler').children('span').show();
		$(this).remove();
	});
	
### Note
Remember, with chaining, a jQuery element is returned. 

In the case of hide(), it returns all the selected elements that match that CSS selector. 

But in the case of prev() and next(), it returns the sibling either previous or next to the element you are selecting. 

So rather than this: 
	
	$(this).parents('.spoiler').children('span').show();

I could have done it this way instead: 
	
	$(this).prev().show();

Prev() would return the sibling to the selected element, then I could show that sibling. 

I prefer my way though, as it allowed for other elements to be inserted into the DOM retrospectively. 

# jQuery lightbox example

	// Problem: Currently user clicking on image in gallery takes them through to dead-end image page
	// Solution: Create a lightbox, where the background fades and the large image appears in overlay
	
	// Rather than having the overlay mark up in the DOM already (and then just showing that div when required), it's more user friendly and best practice to append that mark-up using javascript. 
	// Reason being that you don't want to add any additional mark-up that's unnecessary. Therefore if people don't have jQuery or javascript turned on, you're not forcing them to download stuff they don't need.
	// We can do this because jQuery allows you to create a DOM element that isn't part of the DOM yet, and still use it in your jQuery code.
	
	var $overlay = $('<div id="overlay"></div>');
	// N.b. var overlay = '<div id="overlay"></div>' would have just been a string, but we want a jQuery object. 
	
	var $image = $("<img>");
	var $caption = $("<p></p>");

	//Add an image to overlay
	$overlay.append($image);

	//Add a caption to overlay
	$overlay.append($caption);

	//Add overlay
	$("body").append($overlay);
	// Note that we had display: none on the overlay in our CSS

	//Capture the click event on a link to an image
	$("#imageGallery a").click(function(event){
	
		event.preventDefault();
		var imageLocation = $(this).attr("href");
		// Update overlay with the image linked in the link
		$image.attr("src", imageLocation);
		
		// Show the overlay.
		$overlay.show();
		
		// Get child's title attribute and set caption
		var captionText = $(this).children("img").attr("title");
		$caption.text(captionText);
	});

	// When overlay is clicked
	$overlay.click(function(){
		//Hide the overlay
		$overlay.hide();
	});

# Mobile friendly nav dropdown

	//Problem: The nav looks gross in smaller browser widths and on small devices
	//Solution: Hide the text links and swap them out with a more appropriate navigation

	//Create a select and append to #menu
	var $select = $("<select></select>");
	$("#menu").append($select);

	//Cycle over menu links
	$("#menu a").each(function(){
		var $anchor = $(this);
		//Create an option
		var $option = $("<option></option>");

		//Deal with selected options depending on current page
		if($anchor.parent().hasClass("selected")) {
    		$option.prop("selected", true);
    	}
    
    	//option's value is the href
    	$option.val($anchor.attr("href"));
    	//option's text is the text of link
    	$option.text($anchor.text());
    	//append option to select
    	$select.append($option);
    });
    
    //Bind change listener to the select
    $select.change(function(){
    //Go to select's location
    window.location = $select.val();
    // Note that the value of the select reflects the value of the option inside that is selected
    });
    
    // We use media queries in the CSS to say when to show and hide the large nav and the mobile friendly dropdown.
    
# Form Validation

	
	// Problem: Hints are showing even when the form is valid
	// Solution: Hide and show them at appropriate times

	// Set variables to make code more readable
	var $password = $('#password');
	var $confirmPassword = $('#confirm_password');

	// Hide hints to start with
	$('form span').hide();

	// Set up simple validation functions that return boolean values
	function isPasswordValid() {
		return $password.val().length > 8;
	}

	function arePasswordsMatching() {
		return $password.val() === $confirmPassword.val();
	}

	function canSubmit() {
		// Only activate the button if both the above returned values are true
	return isPasswordValid() && arePasswordsMatching();
	}

	// Set up event handler functions
	function passwordEvent() {
		if(isPasswordValid()) {
			$password.next().hide();
		} else {
			$password.next().show();
		}
	}

	function confirmPasswordEvent() {
		if(arePasswordsMatching()) {
			$confirmPassword.next().hide();
		} else {
			$confirmPassword.next().show();
		}
	}

	function enableSubmitEvent() {
		$('#submit').prop('disabled', !canSubmit());
		// Nice technique here - so rather than say 'disabled', true/false, you are working out if the canSubmit() function returns true or false and then setting the opposite for the disabled property.
	}

	// Set up listeners and call appropriate event functions
	$password.focus(passwordEvent).keyup(passwordEvent).keyup(confirmPasswordEvent).keyup(enableSubmitEvent);
	$confirmPassword.focus(confirmPasswordEvent).keyup(confirmPasswordEvent).keyup(enableSubmitEvent);
	
	// Initialise the submit button being disabled
	enableSubmitEvent();
	

# Drawing application, where you can create new colors

// Cache the initial color (one of our color list items will already have the selected class in the mark up)
var color = $('.selected').css('background-color');
// Then grab the canvas element, and grab a drawing context using the javaScript getContext method
var $canvas = $('canvas');
var context = $canvas[0].getContext('2d');
// Set a global variable of lastEvent so that we can use this at various points in our script
var lastEvent;
// Set a flag
var mouseDown = false;

// When clicking on control list items (the three dots)
// N.b. delegating the click, as we want it to apply to dynamically added (to the DOM) elements. 
	
	$(".controls").on("click", "li", function(){
		//Deselect sibling elements
		$(this).siblings().removeClass("selected");
		//Select clicked element
		$(this).addClass("selected");
		//cache current color
		color = $(this).css("background-color");
	});
  
	//When "New Color" is pressed
	$("#revealColorSelect").click(function(){
		//Show color select or hide the color select
		changeColor();
		$("#colorSelect").toggle();
	});

	//update the new color span
	function changeColor() {
		var r = $("#red").val();
		var g = $("#green").val();
		var b = $("#blue").val();
		$("#newColor").css("background-color", "rgb(" + r + "," + g +", " + b + ")");
	}
	
	//When color sliders change
	$("input[type=range]").change(changeColor);

	//When "Add Color" is pressed
	$("#addNewColor").click(function(){
		//Append the color to the controls ul
		var $newColor = $("<li></li>");
		$newColor.css("background-color", $("#newColor").css("background-color"));
		$(".controls ul").append($newColor);
		//Select the new color
		$newColor.click();
	});

	//On mouse events on the canvas
	$canvas.mousedown(function(e){
		lastEvent = e;
		mouseDown = true;
	}).mousemove(function(e){
		//Draw lines
		if(mouseDown) {
    		context.beginPath();
    		context.moveTo(lastEvent.offsetX, lastEvent.offsetY);
    		context.lineTo(e.offsetX, e.offsetY);
    		context.strokeStyle = color;
    		context.stroke();
    		lastEvent = e;
    	}
    }).mouseup(function(){
    	mouseDown = false;
    }).mouseleave(function(){
    	$canvas.mouseup();
    });


# JQuery plugins

Millions out there - some do specific things (e.g. a slider), whilst other plugins are a whole suit of tools which solve a whole range of web application problems (e.g. <https://jqueryui.com/>). 

key things to consider are: 

* Find one that does what you need
* Don't include too many - each will weigh down your code
* Find one with good documentation
* That is actively maintained & developed - you can often see plugin activity in github
* That is responsive friendly
* That plays nice with mobiles

##Plugin patterns

Most plugins follow the same pattern, which makes it easy to incorporate them into your site.

* A JavaScript file (every plugin will have this)
* A CSS file (most will have a CSS file)
* Images (e.g. icons for buttons - lots of plugins have a few images too)

<http://git.blivesta.com/animsition/>
<https://github.com/blivesta/animsition> - github, online site for sharing projects and managing code using the file version control system known as git.  

In this project, the author keeps the javaScript files & CSS files that do the magic, in the src folder. However, he puts the files that he is distributing, in the `dist` folder, i.e. the distribution folder, just like in our ad repo. 

**Note that each plugin author arranges their files in github in different ways, so the above is not always the case at all**

#### Downloading the plugin files

* If we `download zip` - we can examine the complete project in our finder. 
* Treehouse guy recommends then changing the dist folder name to the name of the plugin, and making it a flat file - so taking the CSS and JavaScript files out of their folders and putting them into the now renamed dist folder (e.g. now called animsition). 
* Then, he drags this folder into his project, into the js folder. 
* Note that he doesn't try and integrate the js or CSS for animsition into his project's existing JS and CSS files - it's best practice to keep all of the files for a plugin together in a single folder - so keep both the CSS and JS files for Animsition, in the Animsition folder, which now sits in your project's js folder. 
* He keeps the full fat js files to begin with, so he can understand how the plugins work. Then when it comes to production, he deletes them and only includes the minimised versions. 

#### jQuery plugin pattern

###### 1.Attach files

* Remember to include jquery in your project too (at bottom of page is best practice) or nothing will work! (e.g. use a CDN). 
* You need to call jQuery prior to your plugin script tags reference
* You'll also need to reference the CSS file (for the plugin) in your project (e.g. in the head section) - you should include this reference before the reference to your main CSS file, as that way you can override the plugin's default styling with your own styling - also, if the author ever does important CSS updates, you can include their updated CSS file, and not worry about overwriting any CSS changes you've made. 

###### 2.Structure your HTML

###### 3.Add our programming

* Add your own JAvaScript to actually get the plugin to work (either within script tags, or more likely, via an external js file.)
* Select an element on the page using jquery (read the plugin documentation to see what element we should target)
* Call the plugin function - the easiest part, it's usually something like `$('.target-div').animsition();` - it can often be as simple as adding one line.

###### 4.(Optional) - customise plugins
Good plugins are powerful, in that they allow you to customise the plugin. 

Most plugins let you set/change settings, by `passing a javascript object literal when you call the plugin`. This is simply a set of name value pairs. In the case of a plugin, the `options object` is made up of option names and accompanying settings (that you want to provide for each option) - the authors will have built their plugin to examine the options object, examine the values provided, and configure the plugin accordingly.

Always start with the documentation for guidance on the options object - most plugins will let you pass a javascript object literal (and will advise on the options and settings).

	`$('.target-div').animsition({
		inClass: 'fade-in-right-lg',
		outClass: 'fade-out-right-lg',
		linkElement: 'header a',
		inDuration: 1000,
		outDuration: 500
	});
	// in this example, we read the documentation for what the loading effect (inClass they call it) and outgoing animations are, when we want the fading out to the right effect. And also, rather than go through our html markup and attach classes to every link element in our header, we saw that we could configure the link element in our javascript object literal which we pass the plugin. 
	
#### Sticky js

In the case of <http://stickyjs.com/>, when you choose to fork from github, and then look through the files in github, you see that the only file necessary to download is their sticky js file. There is no CSS file or any images to download. 

Similar to the Animsition plugin, you call the plugin from your main.js file (or whatever you've called your external javascript file): 

	$('.header').sticky();

If you look under the hood in inspect element, you can see that a class gets appended to your element (think it was 'is-sticky') - so you can then add your own CSS which targets the element when it has the class is-sticky. e.g. you might want to change the color of the header and it's links when it becomes sticky. 

`Plugin programmers often add their own custom events` to jquery's event model, and you can then add your own progamming on the back of this custom event being triggered. `Sticky JS has a custom event` called `sticky-start` for instance: 

	$('.header').on('sticky-start', function(){
		$('description').html('We build <strong>amazing</strong> apps');
	});
	
	$('.header').on('sticky-end', function(){
		$('description').html('We build apps');
	});
	
#### Slick js

Pretty cool slider, with great documentation. Swipe friendly (or can disable swipe). 

One thing to note here, `if you are only using a plugin on one particular page, it's fine to just call the plugin from a script tag at the bottom of that particular page (after including jquery and the plugin scripts)`, as this stops every page from having to reference the plugin in the main.js file.

With slick js, we included two CSS files from the plugin in the end - this is sometimes the case that there are multiple CSS files - the first slick CSS file handled layout and all the essentials, whereas the second referred to user interface elements, and is totally optional, as Slick js recognise that lots of designers might want to use their own UI elements, and they didn't want to clutter up the main slick CSS file unnecessarily. 

**Most jquery plugins provide 2 ways to change the appearance of whatever the plugin does.**	 
	
	* display settings, which you can change as part of the configuration object
	Other times, the plugins look and feel is dictated by the CSS file
	
Not all plugin documentation (Slick for example) says how CSS changes will affect layout, so you have to experiment sometimes - change one CSS property at a time in this case, so you can work out what does what (use inspect element to make it easier). E.g. Slick added it's navigation dots via generated content (`:before` in this case). Add your additions to your main.css file (rather than amending the slick CSS file) - as mentioned above, if the plugin creator updates their plugin, you want to just be able to drop the latest files into your project, rather than dropping them in and worrying about losing your CSS updates or having to weave your CSS changes into that updated slick file. 


## Sometimes, plugins don't work well together

e.g. Sticky js was being affected by Slick.js

Looking in inspect element, we see that `sticky js uses position fixed`, which `takes an element out of the flow of the page` - so it looks like out Slick.js carousel is simply lying on top of the fixed (sticky) element. 

It was simply a case of adding a z-index to the sticky header in this case. 

Usually every plugin issue can be solved using inspect element, knowledge of HTML, CSS and JavaScript. 