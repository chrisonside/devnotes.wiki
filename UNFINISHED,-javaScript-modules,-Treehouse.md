Treehouse - the Module Pattern in JavaScript

###Avoid cluttering

You don't want to clutter the global namespace, by having your variables (some of which might be functions) available in the global namespace. 

The reason cluttering is an issue:

* So much is happening in the browser these days - you might load bootstrap, jquery, and other javaScript libraries for instance - if you have to navigate a bunch of variables that clutter the global namespace, it can be catastrophic if the variables you create clash with variables from another library.

1. The most basic module pattern can solve this. A `self executing anonymous function`:

So rather than:

	function foo() {
		console.log('foobar');
	}
	foo();
	// Whereby you could also call foo() in the console
	
You'd have:

	(function(){
		function foo() {
			console.log('foobar');
		}
		
		foo();
	}());

So you are wrapping the function in closures, the `()` part of the }()) as then you can call it. 

You need to wrap the function in closures, as the function itself without a name, would return undefined. But wrapping it in parentheses, says: 
* treat this whole thing as an expression which is evaluated immediately, and does not necessarily require naming or assignment.

If you look in the browser, you'd see that the annonymous self-executing function has run, however you wouldn't be able to call the foo() function - i.e. the global namespace is not cluttered with my variable. If you tried running `foo` now, it would come back saying `UnCaught>ReferenceError: foo is not defined`

