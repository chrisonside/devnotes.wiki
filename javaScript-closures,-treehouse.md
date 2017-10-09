# Understanding Closures in JavaScript - Treehouse

Often comes up in interviews

All about problem associated with the global scope in JavaScript.

Say you had this example:

	var count = 0;

	function countDogs() {
		count += 1;
		console.log('there are ' + count + 'dogs')
	}

	function countCats() {
		count += 1;
		console.log('there are ' + count + 'dogs')
	}

This could be a disaster and is a serious bug, as they'd be sharing the same global variable.

To maintain separate states for our two counters, we could create two different variables, var dogCount and var catCounts. But if this was a big programme, you'd spend way too long coming up with bloated unique variations of variable names, unfeasible! Closures help solve these problems. 

#Closure

>A closure is a function with its own private store of variables, that no other function knows about or can access

You can create any number of closures, and all of them can have variables inside that have the same name - that's the beauty of closures, because their variables are hidden from all other functions. 

A closure looks like: 

	function outerFunction() {

		// private variables within the outer function scope
		var someCount = 0;
		
		// An inner function that can modify or log out any of the private variables
		function innerFunction() {
			someCount++;
			console.log('Called ' + someCount + ' times');
		} 
		
		// Finally the inner function is returned
		return innerFunction;

	}
	
>Every time the outer function is called, a new private scope is created. **This is the critical concept of closures!!** 

	var counter1 = outerFunction();
	var counter2 = outerFunction();
	counter1(); // Called 1 times
	counter2(); // Called 1 times
	
And the inner function returned can read and modify any private variables for this new private scope (this new scope is separate from any closures the outer function has created previously)

#### You can also return the function directly

	function makeCounter(noun) {
		
		var count = 0;
		
		return function () {
			count += 1;
			return count + '' + noun;
		}

	}
	
	var countDogs = makeCounter('dogs');
	countDogs(); // 1 dogs
	countDogs(); // 2 dogs
	countDogs(); // 3 dogs
	
	// A new private scope is created, so count begins again
	var countCats = makeCounter('cats');
	countCats(); // 1 cats
	countCats(); // 2 cats
	countCats(); // 3 cats
	
	
### Real World usages for Closures

They are used all over the place, such as: 

1). Distributing JavaScript Modules

JS libraries like jQuery, Underscore.js etc. use closures to prevent variable conflicts.

**The module pattern (which we use at work) is used for distributing javascript modules, and this is based around closures.**

2). For loops... 

So in this predicament:

	//html
	<button>first</button>
	<button>second</button>
	<button>third</button>

	var buttons = document.getElementsByTagName('button');
	
	for(var i = 0; i < buttons.length; i += 1) {
		var button = buttons[i];
		var buttonName = button.innerHTML;
		button.addEventListener('click', function(){
			console.log(buttonName);
		});
	}
	
	// Result would be a console log of 'Third', whichever button you clicked
	
There are issues with the code above: 

* As we aren't using ES6's let and const, we are in the realms of function scope (as opposed to block scope). 
* And so var button and var buttonName are being declared in the global scope
* That's bad practice for one, but it also means that everytime the event handler tries to log out the buttonName, it'll reach out into the global scope, and will grab the latest version of whatever the buttonName variable is up to. 
* The end result being that each of your buttons will log out the same thing when clicked ('third'), even if they have different innerHTML..

The solution would be a closure: 

	var buttons = document.getElementsByTagName('button');
	
	// Our closure..
	// This function is invoked with a button name parameter every time the loop below runs, encapsulating the button name as a private variable in the closure
	
	function createHandler(name) {
		return function() {
			console.log(name);
		}
	}
	
	for(var i = 0; i < buttons.length; i += 1) {
		var button = buttons[i];
		var buttonName = button.innerHTML;
		button.addEventListener('click', createHandler(buttonName));
	}
	
	// Now the result would be a console log of 'First', 'Second', 'Third'

Take home from above is that inner functions in closures can use private variables which have been passed into the outer function, as well as those private variables created within the outer function.

### ES6, let, const

The issue above that we fixed with closures, has been fixed with ES6. 

If we used the keyword let instead of var for this line: 

	let buttonName = button.innerHTML;
	
then each click handler would receive its own copy of button name as the loop progressed, negating the need for closures. 