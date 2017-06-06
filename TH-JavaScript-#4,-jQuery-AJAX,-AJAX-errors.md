##Using jQuery AJAX methods (over the 4 step pure JavaScript process)

jQuery supplies various tools that make working with AJAX super easy (even easier than writing plain JavaScript for your AJAX calls - jQuery handles lots of the tedious housekeeping chores you'd need to code manually with JavaScript).

So loads of devs use jQuery when it comes to their AJAX requirements - it makes their AJAX requests faster and easier. 

So we'd go from the pure JavaScript way, with the four steps, to the jQuery version:

	function sendAJAX() {
		$('#ajax').load('sidebar.html');
	}
	
So `.load()` is a jQuery method, which is shorthand for requesting a chunk of HTML and inserting it into a page. So this method rolls all of the 4 pure JavaScript methods into one. 

#####The jQuery team... 

* Made shorthand functions for the most common types of things web developers want to do with AJAX
* <https://api.jquery.com/category/ajax/shorthand-methods/>
* These methods perform the more common types of Ajax requests in less code.

E.g. Whilst jquery's load() method uses less code, you could also use jQuery's $.get(..) method for example.

		$.get(url, data, callback);
		// data is any data you want to send to the web server, which is added as a query string

The $.get() function is one of the javascript functions that doesn't require a selector (actually it doesn't work with a selector). 

e.g. $.get('sidebar.html', function(response) {
	$('#target').html(response);
});

or rather than cram them into the get function syntax, you could write the code in a different way:

var url = '/employees.php';
var data = {
	firstName: 'chris',
	lastName: 'reidy'
};
var callback = function(response) {
	// Do something with the data
};
	
$.get(url, data, callback)

// The success callback function is passed the returned data (response).

jQuery passes the data from the server response to the callback function of $.get(). This is the same as which of the following XMLHTTPRequest object properties?

The responseText property


Which should I use? 

Different methods work for different situations. 

E.g. the load() method must be chained onto a jQuery selection. e.g. $('#element').load('page.html');
The selector identifies where on the page the .load() method should insert the response.

The $.getJSON() jQuery method loads JSON-encoded data from the server using a GET HTTP request - this is almost the same as $.get(), except $.getJSON() also parses the returned JSON file (so it is now JavaScript!)

#####$.each(array_or_object, callback);

$.each is a jQuery method for looping through an array of items - it does the same thing as a JavaScript for loop, but uses less code. As it's a jQuery general utility method, it's just $.each rather than being applied to a selector. And the callback function itself accepts two arguments, which are index and value (these arguments are provided by the each() method). You can rename these arguments if you like, so function(index, employee) for example.  

So for example: 

	$.each(array, function(index, value) {

	});
	
or

$(document).ready(function() {
  var url = '../data/employees.json';
  $.getJSON(url, function(response) {
    var statusHTML = '<ul class="bulleted">';
    $.each(response, function(index, employee) {
      if (emloyee.inoffice === true){
        statusHTML += '<li class="in">';
      } else {
        statusHTML += '<li class="out">';
      }
      statusHTML += employee.name + '</li>';
    });
    statusHTML += '</ul>';
    $('#employeeList').html(statusHTML);
  });
  
  
}); // End ready - only need document ready if js is called at top of html file


jQuery's $.post() method

url pointing to server side programme to process the form data, the data that you send along with the post, and the callback that handles the response from the server.

You can pass a javaScript object as the data if you want, or more commonly, you can pass form details. To pass form details, jQuery has a cool function for this, serialize(), which scoops up the form fields, encodes them so they are ready to be sent to the server. So the serialize method `creates a text string with standard URL-encoded notation of fields in an HTML form.`

If you use this form scooping function, the actual form html code won't change - the form could just as easily work with AJAX as without. Only difference will be that our form won't direct to a new page on submission. It'll stay on the same page but show a success message. We'll use jQuery's preventDefault() for this too. 

	$('form').submit(function(evt){
		// So prevent the default event of the form submitting
		evt.preventDefault();
		// Set up our server side URL
		var url = $(this).attr('action');
		// Grab and prep the form data
		var formData = $(this).serialize();
		// Now make our AJAX post 
		$.post(url, formData, function(response){
			// Now replace the form fields
			$('#signup').html('<p>Thanks for signing up!</p>');
		}); // End post
	}); // End submit

###Under the hood - $.ajax()

So the following jQuery methods: 

* $('#ajax').load('sidebar.html');
* $.get(url, data, callback);
* $.post(url, formData, function(response)...
* $.getJSON( url, data, callback;

... are shorthand methods that make certain types of request easy. But under the hood `they are all built on a more robust method called &.ajax()`:

	$.ajax(url, settings);

* url is the same as in the other methods, so the url for the request
* settings is where it gets a little more complex. The settings argument is a javascript object containing one or more key:value pairs that set options to control how the request is made. There are loads of options - you can do anything AJAX is capable of with this jQuery function. It's the ultimate AJAX function. 

Check the jQuery API page to see the potential settings open to you...


So you could rewrite the $.post method to use the $.ajax method instead:

	// Code setting up the submit button handler and url and formData variables (and serialisation for form data) would appear here...
	$.post(url, formData, function(response) {
	$('#signup').html('<p>Thanks for signing up!</p>')
	}); 

Would become (we are using some of the options from the jQuery api page), such as the success property, which sets a callback function that runs when the browser successfully receives a response from the server:

	$.ajax(url, {
		data: formData,
		type: 'POST',
		success: function(response) {
			$('#signup').html('Thanks for signing up!')	}
	}); 

The $.ajax() and $.post() methods above will produce the same results - so why use $.ajax() over a shorthand method like $.post()? For flexibility - the shorthand methods are convenient yet limited. For example on the $.ajax() method you can set a timeout (in ms to wait to hear back from the server) so you could quit the AJAX request and do something different rather than waiting endlessly.

Also for example if the url in the AJAX request required authentication to access it, you could pass a username and password as values in the AJAX request, but you could only do this if you were using the $.ajax() method. 

###In general...

You'll be fine using jQuery's shorthand methods for your AJAX requests

But the $.ajax() method is great to have in your toolbox as it's very powerful and comes in handy too. 

##Handling errors

What happens if the server can't process your request due to a technical error, or if the file you request is not on the server.

`jQuery's ajax functions fail silently`.

So no big song and dance when a request fails. But equally, the success callback won't do anything either.

`Often that's ok to let things fail silently, but sometimes you will want to let your users know when there's a problem...`

#####.fail() method

* The `.fail() jQuery method can be tagged to ALMOST any of the jQuery AJAX methods`
* except for .load()...
* & also doesn't work for remote AJAX requests that use JSONP (so requests to a different web server/site) - e.g. if you are using AJAX to download tweets from Twitter or photos from Flickr, the .fail() method won't ever run - for these, you need to check the response in the normal success callback, to see how the server responded.  

* .fail() takes a single argument - a callback function. 
* So .fail(callback)...
* jQuery passes several arguments to this callback, but the only one that's really useful is the first argument - `a jQuery XHR object - jqXHR`
* the jqXHR object is an enhanced version of a regular XML HTTP request object.
* the jqXHR object contains important info about the error
* E.g. you could retrieve the HTTP error code - jqXHR.status
* Or the error text - jqXHR.statusText - you could use that text to explain the error to the user.

		$.get('missingtext.html', function(data){
			$('#targetDiv').html(data);
		}).fail(function(jqXHR){
			$('#targetDiv').html("<p>Sorry! There is a " + jqXHR.statusText + " error.</p>");
		});
		
###Practicing an AJAX call...

	$.getJSON('../data/rooms.json', function(data) {
		var statusHTML = '<ul class="rooms">';
		$.each(data, function(index, room) {
			if(room.available === true) {
			statusHTML +='<li class="empty">';
			} else {
				statusHTML +='<li class="full">';
			}
			statusHTML += room.room + '</li>';
		});
		statusHTML += '</ul>';
		$('#roomList').html(statusHTML);
	});
