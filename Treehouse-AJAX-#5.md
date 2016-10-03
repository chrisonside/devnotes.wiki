##jQuery AJAX + API calls (Treehouse 5...)

So all websites let you use a web browser to visit them. 

But some websites also provide a method for accessing certain content, from another web server, using a server side programming language like PHP, Ruby or Python. 

So an Application Programming Interface provides the method for connecting your site to a 3rd party web service (like youtube, dropbox, flickr etc)

An API defines what you can get from a web server, and how you can get it. 

Some websites also provide javascript a API, so you can access data directly from a webpage using AJAX. This way, you won't need to add any server-side programming to your web server to get the goodies. 

API keys are common place, so that API owners can identify you. Sites often have limits on calls to the API in a day (or they might charge you after a certain number of requests), and they can revoke API keys if you flaunt these rules. Some sites like Flickr have a slimmed down version of their API that doesn't require an API key - but on Flickr if you want the whole API experience you'll need an API key. 

Flickr is cool as although their feed comes back as XML, you can just add a query string ?format=json, and it comes back as JSON. The JSON doesn't come back that pretty, so he recommends to use the JSONview Chrome extension. 

#####Security limitations of AJAX... 

Mean that a web browser can't normally request data from a different server on another domain. I.e. a page on our client site shouldn't normally be able to request data from somewhere like Flickr using AJAX. 

Web developers have figured out a way around this problem: 

Web browsers do let you link to other types of files, like images, CSS and javaScript files that are on other servers. 

So our website can link to a javaScript file on Flickr, and our browser will allow Flickr to send this javaScript file through to us.

The trick is that Flickr is really sending us all of the photo data, but wrapped up in a javaScript file. This is accomplished using JSONP - JSON with padding. 

JSONP is not really an AJAX request per-se - it involves adding a script tag that loads a 'javascript file' from another server. 

The JSONP process can be tricky, but jQuery handles all of the messy details. For us, it will look like a normal AJAX request, using $.getJSON()

So JSONP:

* is a method for requesting data from another web server by bypassing a web browser's 'same origin' policy
* is a way of sending data in a JavaScript file

####JSONP example

	$(document).ready(function() {
		$('button').click(function(){
			
			$('button').removeClass('selected');
			$(this).addClass('selected');
			
			// The ?jsoncallback=? query string tells Flickr that we are making a JSONP request. Many websites use this same convention ?jsoncallback=? query string
			var $flickrAPI = 'http://api.flickr.com/services/feeds/photos_public.gne?jsoncallback=?';
			
			var $animal = $(this).text();
			
			// Remember that jQuery expects data argument to be in the form of javaScript object
			var $flickrOptions = {
				// We got the tags option from the Flickr API documentation
				tags: $animal,
				format: 'json'
			};
			
			// data represents the JSON data returned by jQuery
			// jQuery parsed the returned JSON string from the server, so the data is actual javaScript at this point
			
			function $displayPhotos(data) {
				var photoHMTL = '<ul>';
				// data.items contains the images info
				$.each(data.items, function(i, photo){
					photoHTML += '<li>';
					photoHTML += '<a href="' + photo.link + '" class="image">';
					photoHTML += '<img src="' +  photo.media.m + '"></a></li>'; 
				});
				photoHTML += '</ul>';
				$('#photos').html(photoHTML);
			}
		
			$.getJSON($flickerAPI, $flickrOptions, $displayPhotos);
		});
	});

	// N.b. - we passed variables we'd set into the getJSON function, but some devs do it all in the getJSON function itself. E.g. 

	$.getJSON('http://api.flickr.com/services/feeds/photos_public.gne?jsoncallback=?', 
		  	{
		  		tags: animal,
				format: 'json'
		  	}, 
		  	function(data){
		  		// Do something
		 	}
		 	);


Or could change things so that I searched Flickr based on what a user typed into a form... 
		
	$(document).ready(function() {
  
	var flickerAPI = "http://api.flickr.com/services/feeds/photos_public.gne?jsoncallback=?";
	
	$('form').submit(function (evt) {
    	var $submitButton = $('#submit');
    	var $searchField = $('#search');
    	evt.preventDefault();
    	$searchField.prop("disabled",true);
    	$submitButton.attr("disabled", true).val("searching....");
    	var animal = $searchField.val();
    	$('#photos').html('');
    	$.getJSON(flickerAPI, {
        	tags: animal,
        	format: "json"
      	},
    	function(data){
      		var photoHTML = '';
      		if (data.items.length > 0) {
        	$.each(data.items,function(i,photo) {
          		photoHTML += '<li class="grid-25 tablet-grid-50">';
          		photoHTML += '<a href="' + photo.link + '" class="image">';
          		photoHTML += '<img src="' + photo.media.m + '"></a></li>';
        	}); // end each
      	} else {
        	photoHTML = "<p>No photos found that match: " + animal + ".</p>"
      	}
      	$('#photos').html(photoHTML);
      	$searchField.prop("disabled", false);
      	$submitButton.attr("disabled", false).val("Search");
    	}); // end getJSON
    }); // end click
	}); // end ready