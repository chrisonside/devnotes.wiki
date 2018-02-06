# JavaScript hoisting

This relates to how the JavaScript Interpreter works when it comes to JavaScript Hoisting...

>Hoisting is the JavaScript interpreter's action of moving all variable and function declarations to the top of the current scope. However, only the actual declarations are hoisted. Any assignments are left where they are. <https://www.sitepoint.com/back-to-basics-javascript-hoisting/>

### Variable declarations get hoisted

So first thing is to differentiate between `declaring a variable`:

	var blah;

And `initializing a variable`: 

	var blah = ‘value’; 
	// or after declaring it (var blah;) 
	blah = 12345;

**All variable declarations are hoisted (lifted and declared) to the top of the function (if defined in a function), or the top of the global context, if outside a function.**

### What is not hoisted

It is important to know that ***only variable declarations are hoisted to the top, not variable initialization/assignments*** (when the variable is assigned a value). So:
 
* variable assignment is not hoisted
* neither is function assignment.


So if you had the folllowing, only the var myFunction part would be hoisted:

	var myFunction = function () {}.

### Pecking order

Function declaration overrides variable declaration when they are hoisted. 

So if you had a situation where both the variable and the function you're delcaring are named myName​:

	​var myName; 
	​function myName () {
		console.log ("Rich");
	}

​The function declaration would override the variable name​

	console.log(typeof myName); // function

However, function declaration doesn’t override variable assignment.

	// This variable assignment (initialization) overrides the function declaration.
	var myName = "Richard"; 

	function myName () {
		console.log ("Rich");
	}

	console.log(typeof myName); // string

**In strict mode, an error will occur if you assign a variable a value without first declaring the variable. Always declare your variables.**

## The way the JavaScript interpreter works…

[javascriptissexy.com article on hoisting](http://javascript.info/tutorial/initialization http://javascriptissexy.com/javascript-variable-scope-and-hoisting-explained/)

In JavaScript, all local variables and functions are properties of the special internal object, LexicalEnvironment.

The top level LexicalEnvironment in browser is the window - a global object.

Before a script is executed, there is a Pre-processing stage - variables instantiation.

So the javaScript interpretor scans your main code flow looking for these things in the following order, creating window properties as it finds things:

1). `function declarations - function blah(){…}`. If it finds any function declarations, it creates a function from it and puts it into a property in the window object. So you’d now have it stored as window.blah. **Function Declarations become ready to use functions after the pre-processing stage**. So a side effect is that you can call the function before it is declared: 
	
	blah(); 
	function blah() {…}

2). `var declarations`. The interpreter scans for var declarations and creates more window properties. Assignments are not executed at this stage - all variables start off as undefined - this goes for function expressions too.

So the below would result in:

	window = { blah: function, a: undefined, g: undefined }

	var a = 123;

	function blah(arg) { alert(‘function declaration working’); }

	var g = function(arg) { alert(‘function expression working’); }

##### Assignments only happen when the execution reaches them

	// So if we ran these commands before the code below:
	alert(a in window) // true, because window.a exists  
	alert(a) // undefined, as assignment happens below  
	alert(blah) // function, because it’s a function declaration   
	alert(g) // undefined, as assignment happens below

	var a = 5;

	function blah() {...}

	var g = function() {...}

	// After the assignments, a becomes 5 and g becomes a function

##### What about if you forget the var keyword when declaring a variable

The interpreter won’t see it at the variable instantiation stage....

	alert(a in window) 
	// error, a is not defined (i.e. there is no window.a)
	a = 5

	// However, now the assignment has happened (a = 5), a becomes the regular variable window.a as if it were declared.

So omitting the var keyword, means that in the variable instantiation stage, the variable is not declared. However, once the script executes and the variable is assigned a value, the javascript interpreter looks up the scope chain until it finds the variable in question, and if it doesn’t find a match, it hits the global scope and creates a variable (i.e. window.a in the case above) http://stackoverflow.com/questions/1470488/what-is-the-purpose-of-the-var-keyword-and-when-to-use-it-or-omit-it

### Function variables

>When functions actually run, on every function call, the new LexicalEnvironment is created and populated with arguments, variables and nested function declarations.

This LexicalEnvironment object is used internally to read and write variables. But unlike window, the LexicalEnvironment of a function is not available for direct access (hence function scope I think).

When the javaScript interpreter is preparing the start function code execution, before it runs the first line, an empty LexicalEnvironment is created and populated with arguments, local variables and nested functions (similar to the window LexicalEnvironment).

	function sayHi(name) { 
		// Before first line is run, a LexicalEnvironment is created. 
		// LexicalEnvironment = {
			name: ‘chris’, 
			phrase: undefined
		} 
		// Naturally arguments have a starting value, whereas variables are undefined 
	
		var phrase = ‘Hi, ’ + name; 
		alert(phrase); 
	
	} 
	
	sayHi(‘chris’)

Then the function code runs, and assignments are executed. The LexicalEnvironment’s corresponding property changes as a result.

So using the example above, it becomes: 

	// LexicalEnvironment = {name: ‘chris’, phrase: undefined} 		var phrase = ‘Hi, ’ + name; 
	// LexicalEnvironment = {name: ‘chris’, phrase: ‘Hi, chris’} 		alert(phrase); // This last line searches the phrase property in LexicalEnvironment and outputs its value.

At the end of a function execution, the LexicalEnvironment is usually binned with all its contents, because the variables are no longer needed.