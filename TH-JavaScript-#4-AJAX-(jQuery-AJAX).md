##Using jQuery AJAX methods (over the 4 step pure JavaScript process)

jQuery supplies various tools that make working with AJAX super easy (even easier than writing plain JavaScript for your AJAX calls - jQuery handles lots of the tedious housekeeping chores you'd need to code manually with JavaScript).

So loads of devs use jQuery when it comes to their AJAX requirements - it makes their AJAX requests faster and easier. 

So we'd go from the pure JavaScript way, with the four steps, to the jQuery version:

	function sendAJAX() {
		$('#ajax').load('sidebar.html');
	}
	
So `.load()` is a jQuery method, which is shorthand for requesting a chunk of HTML and inserting it into a page. So this method rolls all of the 4 pure JavaScript methods into one.  