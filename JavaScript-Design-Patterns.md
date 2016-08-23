#JavaScript Design Patterns

Based on this article - <https://scotch.io/bar-talk/4-javascript-design-patterns-you-should-know>

###Module Pattern

A very common pattern for keeping pieces of code encapsulated and independent of other components. A great way to structure your code. 

Along the lines of OO languages, modules can be seen as JavaScript 'classes'. With this pattern we get encapsulation, and a pattern that allows for public and private access levels. 

You create the private universe/scope via IIFE (immediately invoked function expresssions) - i.e. `a close that protects variables and methods`.

This closure returns an object, rather than a function. Code outside of our closure can't access the private variables as it's not in the same scope.

(function(){

	// Private variables and functions are declared here
	
	return {
		// Your public variables and/or functions are declared here, and returned as part of the object
	}

})();

Example of module pattern:

	var loginWithPassword = (function(){
	
		var password = '123456';
		
		var enterPassword = function() {
			var element = document.getElementById('password-box');
			element.innerHTML = password;
		}
		
		return {
			callEnterPassword : function() {
				enterPassword();
				console.log('password entered');
			}
		};
	
	})();


So callEnterPassword is bound to the returned object and can be referenced in the loginWithPassWord namespace. `If something is not bound to the returned object, you can't reference it`. 

Then if you run: 

	loginWithPassword.callEnterPassword(); // Runs enter password function and logs 'password entered'
	
	console.log( loginWithPassword.password ) // undefined


###Revealing Module Pattern

This is a variation on the module pattern. 

`Purpose is to maintain encapsulation and reveal certain variables and methods returned in an object literal.`

	var showNums = (function(){

		var privateNum = 100;
	
		var privateMethod = function() {
			console.log('Inside a private function');
			privateNum++;
		}
	
		var methodToExpose = function() {
			console.log('Happy for this to get exposed');
		}
	
		var otherMethodToExpose = function() {
			privateMethod();
		}

		return {
			first: methodToExpose,
			second: otherMethodToExpose
		}

	}();

Now if you run:

	showNums.first(); 'Happy for this to get exposed'
	showNums.second(); 'Inside a private function'
	showNums.methodToExpose(); // Undefined
	
Note that despite being able to call showNums.first(), `showNums.methodToExpose` returns undefined (i.e. you are unable to reference the private methods. A disadvantage of this is unit testing challenges, and the fact that public behaviours are non-overridable. )

	

