The DOM window object provides access to browser's history through the history object. 

You can move back and forth through the user's history, as if the user has pressed the forward or back button: 

	window.history.back();
	window.history.forward();
	
You can look at the number of pages in their history stack, and if you wanted, move accordingly.

	var numberOfEntries = window.history.length;
	window.history.go(numberOfEntries);
	

### Adding and modifying history entries
	
And with HTML5, you can now manipulate the contents of the history stack.

	history.pushState(); // Add history entry
	history.replaceState(); // Modify history entry
	
history.replaceState() operates exactly like history.pushState() except that replaceState() modifies the current history entry instead of creating a new one. (this doesn't prevent the creation of a new entry in the global browser history though).

Say if you were on http://www.chrisreidy.com/home.html and used history.pushState() like the following:

	var stateObject = {
		state: 'blah'
	};
	history.pushState(stateObject, "Article one", "article-one.html");
	
pushState() accepts 3 parameters:
	
	1. The state object which is associated with the new history entry you're creating
	2. title for the state to which you're moving (ignored by some browsers - it's fine to pass an empty string)
	3. URL (can be absolute or relative). New URL must be of the same origin as the current URL.
	
pushState is similar to window.location = '#blah', in that both create and activate another history entry, but historyAPI is more flexible and powerful (e.g. associating data with your new history entry)

This would: 
	
	* Update the URL bar
	* But it won't cause the browser to load that page or even check if the page exists
	* So the content for the new page won't load automatically - you need to handle this by listening for the popstate event
	
A popstate event is dispatched to the window every time the active history entry changes. 

If user now goes to another page, e.g. bbc.co.uk, and then clicks back:
	
	* The URL bar will still be updated
	* The page will get a popstate event whose state object contains a copy of the stateObject we passed in the pushState action.
	* The content displayed will be the home.html content, unless you're updating the content manually by listening for the popstate event.
	
If user clicks back again (to take them back to home.html)
	
	* The URL changes back to home.html
	* The document gets another popstate event, this time with a null state object
	
####Reading the current state
When your page loads, it might have a non-null state object. 

* This can happen if the page sets a state object (using window.pushState() or window.replaceState()) and then the user restarts their browser

In this case when the page reloads, the page will receive an unload event but no popstate event. But in this case, you can read the history.state property instead, which will return the state object you would have received if a popstate had fired. 

	var currentState = history.state; 	

	