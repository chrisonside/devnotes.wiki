https://www.toptal.com/javascript/writing-testable-code-in-javascript

###Keep business logic and display logic separate

E.g. Don't write an annonymous function on a DOM event listener which does all the work for running business logic and displaying results on the page. As you'd then have to simulate DOM events to test your annonymous function, making it hard to test. 

Much better to write a named function and pass it to the event handler. Now you can write tests for named functions directly without having to fake DOM events happening. 

Applys to more than just DOM events triggered by the user. Loads of APIs (both browser and in Node) are designed around firing and listening to events or waiting for other types of async work to complete. 

>A rule of thumb is that if you are writing a lot of anonymous callback functions, your code may not be easy to test. 

<https://www.toptal.com/javascript/writing-testable-code-in-javascript>
Example given was: (he was using jQuery..)

	/* testable; we can directly run fetchThings to see if it makes an AJAX request without having to trigger DOM events, and we can run showThings directly to see that it displays data in the DOM without doing an AJAX request */

	$('button').on('click', () => fetchThings(showThings));

	function fetchThings(callback) {
    	$.getJSON('/path/to/data').then(callback);
	}

	function showThings(data) {
		$('#my-list').html('results: ' + data.join(', '));
	}
	
So it looks like he's decoupling all his functions - `making each one do one thing and do it well`....

###Give each function a single purpose

Single purpose functions are the way forward.

Makes it way easier to see that each function does its part correctly. 

>In functional programming, the act of stringing several single-purpose functions together is called `composition`. 

###Use promises or callbacks with Async code

In his example above, his code runs an AJAX request, which does most of its work asynchronously. So we can't actually run the function and test it did everything we expected, as we can't know when it's finished running.

	function fetchThings(callback) {
    	$.getJSON('/path/to/data').then(callback);
	}
	
Common ways to solve are: 

1. Pass a callback function as a parameter to the function that runs asynchronously. Then in your unit tests you just run assertions in the callback you pass. 

2. Or great way to organise asynchronous code is with Promise API. If you're working with jQuery's async functions like their AJAX functions, they return a Promise object already. 

See <https://www.toptal.com/javascript/writing-testable-code-in-javascript> for code examples

###Avoid side effects

Try and make your functions pure. 

>Write functions that take arguments and return a value based solely on those arguments. 

If your function depends on any external state (e.g. on the contents of a file, or properties of a class instance) and you have to set up that state before testing your function, requires way more setup and trust (that any other code getting run isn't altering that same state).

Likewise, avoid functions that alter external state (like logging to the console, writing to a file, or saving values to a database) while the function runs. Otherwise you could have knock-on effects that affect your ability to test other code with confidence.

In general, best to keep side effects as close to edges of your code as possible, with minimal surface area. 

>In case of classes and object instances, a class method’s side effects should be limited to the state of the class instance being tested.

####Don't mutate Parameters

In JavaScript, `arrays and objects` are passed by reference rather than value, and `they are mutable`.

So if you pass an object or array as a parameter into a function, both your code and the function you passed the object or array into, have the ability to alter the same instance of that array or object in memory. 

So be very careful about functions that your code calls altering your objects. 

A side effect of having places in your code where objects/arrays can get altered, is that ie becomes harder to keep track of what the object should look like, making it harder to test. 

There are various ways to make your functions (that take objects or arrays passed into them) act on those objects as though they were read only. 

e.g. rather than mutate the object itself, create a new object in your code and add values to it based on your needs: 

	// rather than mutate the object passed into our function, create and send back a new object instead
	function upperCaseLocation(customerInfo) {
	return {
		name: customerInfo.name,
		location: customerInfo.location.toUpperCase(),
		age: customerInfo.age	
	}
}

####Use Dependency Injection

It's hard to test a function if it depends on an external state e.g. if inside your function it depended on connecting to a database.

So a common pattern for reducing a function's use of external state is dependency injection - simply passing all of a function's external needs a function parameters. 

A main benefit of this approach is that you can pass mock objects from your unit tests that won't cause any side effects (in our example, updating database rows) - you can just assert that your mock object was acted on in the expected way. 

	function updateRow(rowId, data, databaseConnector) {
		databaseConnector.update(rowId, data);
	}
	
The function above is much better than faffing about with a genuine dataBaseConnector in the function, which would be very hard to test e.g. `myGlobalDatabaseConnector.update(rowId, data)`

####Write tests before starting your code

This is called TDD. 

This forces you to think about the API you are exposing, from the perspective of a developer consuming it. 

Also forces you to keep things clean and simple - only writing enough code to meet the contract being enforced by your tests.

##Overall

If you keep your code as simple and functional as possible, you can keep your test coverage high, and overall code complexity low.


##Next article - How testing and functional programming go hand in hand...

JavaScript supports (and can mix and match) all of funtional programming, imperative programming and OO programming.

This article focuses on `functional programming`, which:
 
>encourages you to build your app out of tiny, reusable, composable functions that do one specific thing and return the same value for the same input every single time. 

<https://www.sitepoint.com/testing-functional-javascript/>

>Testing is about making sure the code in your app does what you expect it to, and keeps doing what you expect it to do when you make changes so you have a working product when you're done.

* You write a test that defines your expected functionality under a defined set of circumstances
* Run that test against the code
* If the result isn't what the test says it should be, you get a warning - you'll keep getting that warning until you've fixed the code.

###3 broad types of testing

* Unit tests - `validate the functionality of isolated code`
* Integration tests - `verify the flow of data and the interaction of components`
* Functional tests - `look at the behaviour of the overall application`

Don't get distracted by the fact there's a type of testing called functional testing. The approach you use for functional testing of the overall behaviour of an app won't really change whether you're using functional programming techniques or not in your JavaScript. `Where functional programming really helps out is when you're building your unit tests`. <https://www.sitepoint.com/testing-functional-javascript/>

###Get into the habit of TDD

I.e. write your unit test before writing the function you plan to test. 

It's a very efficient way to code, and encourages you to break down the functionality of your app before you start writing code and helps you determine what you want from each section of code. 

So write the test first -> then the code to produce that result. 

As per the previous article in this Markdown article, this article talks about having to ocassionally use inconvenient techniques such as mocking the behaviour of an external database - whilst these can't always be avoided, it's usually possible to isolate the places in the code where they are required so that the rest of the code can be tested more easily. 

Functional programming allows you to deal with the following independently: 

* the data
* the behaviour

`Because you build your app by creating a set of independent functions that each work in isolation and don't rely on external state`. Your code becomes self-documenting, tying together small clearly defined functions that behave in consistent and understandable ways.

###Pure functions - the foundation of functional programming

Functional programming encourages you to build your app out of tiny, reusable, composable functions that do one specific thing and return the same value for the same input every single time. A function like this is called a `pure function`.

Pure functions:
 
* Don't rely on external state or external variables
* Don't cause side effects or alter external variables
* Always return the same result for the same input

Writing in pure functions (the bedrock of functional programming) makes it easier to unit test. 

>The more of your test you can unit test, the more comfortably you can count on your ability to refactor the code in the future without breaking essential functionality.

>Writing tests for a pure function is easy, because every single input has a consistent output. All you have to do is set the expectations and run them against the code. There’s no context that needs to be established, there are no inter-functional dependencies to keep track of, there’s no changing state outside of the function that needs to be simulated, and there are no variable external data sources to be mocked out. <https://www.sitepoint.com/testing-functional-javascript/>

Various testing frameworks - this article looked at Jasmine and how you might use it with TDD to develop a pure function in the browser. 

I looked at a 3rd article though, that was a TDD setup with Mocha...

#TDD setup with Node, ES6, Gulp and Mocha

<http://www.adamcowley.co.uk/javascript/quick-test-driven-development-setup-with-node-es6-and-gulp/>


 
 
