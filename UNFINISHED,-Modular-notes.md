Modular javascript

1. So you could use CommonJS & Require() function. Require is specifically for node, whereby you'd have various modules of code, and in each module file, you'd require the other modules that this module file depended on.  

2. Or you could use es6 modules instead, which uses import (rather than require)

Only use one or the other of the above approaches. Both of the above need browserify for the browser to be able to make sense of the code. Also you must specify the babel (babelify) transform, which converts the es6 stuff into es5 which will be understood by all browsers.

It makes sense to use modular 

Read up on using jQuery with npm

// Deisgn patterns

// Modular pattern
// Scoping is super easy. Allows for simple program design. KISS. Uses objects in a nice way.
// Doesn't bloat code with repetitive this and prototype declarations

// javaScript doesn't have privacy. We can emulate privacy though using immediately invoked function expressions.
// The function creates new scope and privacy

// We'll return only the parts of the code that we need - i.e. don't pollute the global scope

(function(){
	// code
})();

// We need to namespace our Module, so that we can access any methods we return

var ChrisModule = (function(){
	// code
})();

// chrisModule is now declared in the global scope. 
// The encapsulated code doens't clutter the global scope, but we can make the methods enclosed accesisble. 

// PRIVATE METHODS...

// Private methods don't exist, but we are creating a working equivalent 
// Pivate methods are anything you don't want devs, hackers or users to be able to call or see outside of the scope they are in
// E.g. if you are making server calls or posting sensitive data, we don't want to expose these functions publicly, e.g. hackers could post anything back then and take advantage of our code
// Creating closure is more sensible and protects our code (as best we can)
// It's not just about protection though - it's also about avoiding naming conflicts (which are common if you have a glut of global functions)

var ChrisModule = (function(){
	
	// Private method
	var privateMethod = function(){
		// Do something
	}

})();

// Now if someone (we didn't want) called our method from anywhere outside of our module -> error thrown. 
// Very handy (e.g. if it was a function that manipulated sensitive data and went back and forth to a server)


// RETURNING AN OBJECT LITERAL
// Typical modules return an object to the module
// The methods bound to the object are accessible to the Module's namespace
// However, an issue with object literals is the pattern can be abused






