# Arrow function syntax

ES6 syntax

Used because it's concise. 

Also solves certain JavaScript gotchas surrounding scope when used in callbacks. 

And arrow functions do not have a `this` value defined, means you don't have to worry about `this` so much in your coding.

## Before ES6

Before ES6, we generally declared functions in one of two ways:

* Function declaration - function sayName() {}
* Function expression - var sayName = function() {}

>Rewriting a function declaration to a function expression, is similar to writing an arrow function. 

So in the Treehouse examples they changed function declarations to function expressions first, and then changed the function expression to an arrow function. 

Say you had: 
	
	const name = 'Chris';

	function sayName() {
		const message = 'My name is ' + name;
		console.log(message);
	}
	
	sayName();
	
You could make it a function expression first: 

	const sayName = function() {
		const message = 'My name is ' + name;
		console.log(message);
	}
	
And then make it an arrow function, by removing the keyword function, and adding an arrow after the parentheses:

	const sayName = () => {
		const message = 'My name is ' + name;
		console.log(message);
	} 
	
### Arrow functions don't have a `this` value defined

In the following pretty common example, you'd need to assign `this` to a variable (self), because whenever you create a old school function a new `this` value is defined. 

	function Person() {
		this.age = 0;
		var self = this;
	
		setInterval(function() {
			self.age ++;
		}, 1000);
	}
	
But Arrow functions don't have a `this` value defined, making your code more straightforward: 

	function Person() {
		this.age = 0;
		
		setInterval(() => {
			this.age ++;
		}, 1000);
	}

### Adding arguments to arrow functions

Single argument:

	const square = (x) => {
		return x * x;
	}
	
Multiple arguments: 

	const multiply = (x, y) => {
		return x * y;
	}
	
### Making arrow functions even more concise

If there is only a single argument, you can remove the parentheses (you can't do this if there is more than one argument or no arguments):

	const square = x => {
		return x * x;
	}

If there is only one line of code, you don't need the return keyword, and you don't need the curly braces. This can really clean up your code to be more concise, but only use this when there just is one line of code in your function:

	const square = x => x * x;
	
Another example this time with more than one argument:

	const multiply = (x, y) => x * y;

And another:

	const sayBye = () => console.log('bye');
