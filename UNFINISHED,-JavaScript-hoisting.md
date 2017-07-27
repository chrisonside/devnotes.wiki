
Declaring a variable
var blah;

Initializing a variable
var blah = ‘value’;
or 
var blah;
blah = 12345;


JavaScript Variable Hoisting (lifting and delaring) & how the JavaScript Interpreter works.. 

All variable declarations are hoisted (lifted and declared) to the top of the function, if defined in a function, or the top of the global context, if outside a function.

It is important to know that only variable declarations are hoisted to the top, not variable initialization or assignments (when the variable is assigned a value).

So variable assignment is not hoisted, and neither is function assignment. As a reminder, this is a function assignment: var myFunction = function () {}.

Function Declaration overrides variable declaration when hoisted
 // Both the variable and the function are named myName​

​var myName; 

​function myName () {

console.log ("Rich");

}

​

​// The function declaration overrides the variable name​

console.log(typeof myName); // function

But function declaration doesn’t override variable assignment.. 


// in this example, the variable assignment overrides the function declaration 

var myName = "Richard"; // This is the variable assignment (initialization) that overrides the function declaration. 



function myName () {

console.log ("Rich");

}



console.log(typeof myName); // string

In strict mode, an error will occur if you assign a variable a value without first declaring the variable. Always declare your variables.


http://javascript.info/tutorial/initialization
http://javascriptissexy.com/javascript-variable-scope-and-hoisting-explained/

The way the JavaScript interpreter works… 

In JavaScript, all local variables and functions are properties of the special internal object, LexicalEnvironment. 

The top level LexicalEnvironment in browser is the window - a global object

Before a script is executed, there is a Pre-processing stage - variables instantiation

So the javaScript interpretor scans your main code flow looking for these things in the following order, creating window properties as it finds things:
 
1). function declarations
	function blah() {…}
If it finds any function declarations, it creates a function from it and puts it into a property in the window object. So you’d now have it stored as window.blah. Function Declarations become ready to use functions after the pre-processing stage. So a side effect is that you can call the function before it is declared: 
	blah();
	function blah() {…}

2). var declarations
	The interpreter scans for var declarations and creates more window properties. Assignments are not executed at this stage - all variables start off as undefined - this goes for function expressions too.

// The below would result in: 

window = { blah: function, a: undefined, g: undefined }

var a = 123;

function blah(arg) { alert(‘function declaration working’); }

var g = function(arg) { alert(‘function expression working’); }


****Assignments only happen when the execution reaches them****

alert(‘a’ in window) // true, because window.a exists
alert(a) // undefined, as assignment happens below
alert(blah)  // function, because it’s a function declaration
alert(g) // undefined, as assignment happens below

var a = 5;

function blah() { … }

var g = function() {…}

// After the assignments, a becomes 5 and g becomes a function


***What about if you forget the var keyword when declaring a variable***

The interpreter won’t see it at the variable instantiation stage.
alert(‘a’ in window) // False, as there is no window.a
alert(a) // error, a is not defined

a = 5

// However, now the assignment has happened (a = 5), a becomes the regular variable window.a as if it were declared. 

So omitting the var keyword, means that in the variable instantiation stage, the variable is not declared. However, once the script executes and the variable is assigned a value, the javascript interpreter looks up the scope chain until it finds the variable in question, and if it doesn’t find a match, it hits the global scope and creates a variable (i.e. window.a in the case above)
http://stackoverflow.com/questions/1470488/what-is-the-purpose-of-the-var-keyword-and-when-to-use-it-or-omit-it


Function variables 

When functions actually run, on every function call, the new LexicalEnvironment is created and populated with arguments, variables and nested function declarations.

This LexicalEnvironment object is used internally to read and write variables. But unlike window, the LexicalEnvironment of a function is not available for direct access (hence function scope I think). 

When the javaScript interpreter is preparing the start function code execution, before it runs the first line, an empty LexicalEnvironment is created and populated with arguments, local variables and nested functions (similar to the window LexicalEnvironment).  

function sayHi(name) {
	// Before first line is run, a LexicalEnvironment is created. 
	// LexicalEnvironment = {name: ‘chris’, phrase: undefined}
	// Naturally arguments have a starting value, whereas variables are undefined
	var phrase = ‘Hi, ’ + name;
	alert(phrase);
}
sayHi(‘chris’)

Then the function code runs, and assignments are executed. The LexicalEnvironment’s corresponding property changes as a result. 

So using the example above, it becomes: 
// LexicalEnvironment = {name: ‘chris’, phrase: undefined}
var phrase = ‘Hi, ’ + name;
// LexicalEnvironment = {name: ‘chris’, phrase: ‘Hi, chris’}
alert(phrase);
// This last line searches the phrase property in LexicalEnvironment and outputs its value. 

At the end of a function execution, the LexicalEnvironment is usually binned with all its contents, because the variables are no longer needed. 

Blocks do not have scope…

There’s no difference between the following two pieces of code, as var declarations will be processed before the execution in both cases. 

var i = 1;

{
	i = 5;
}

and

i = 1;
{
	var i = 5;
}

Functions are the only possibility to introduce a new scope in JavaScript (though that might change in future versions with let)

Also note that variables in JavaScript survive after a loop
for(var i = 0; i < 5; i++) { … }
alert(i) // 5, variable survives and keeps value

This is because JavaScript (pre ES6) doesn’t have block scope, just function scope. Since the initialisation of i is within one function (note that the loop itself isn’t a function), that variable is accessible anywhere else in that same function. 

JavaScript doesn't have block scope, just function scope. Since the initialization of i is within one function, that variable is accessible anywhere else in that same function.

for (var i = 1; i <= 10; i++) {

	console.log (i); // outputs 1, 2, 3, 4, 5, 6, 7, 8, 9, 10;​

};

​

​// The variable i is a global variable and it is accessible in the following function with the last value it was assigned above ​

​function aNumber () {

console.log(i);

}

​

​// The variable i in the aNumber function below is the global variable i that was changed in the for loop above. Its last value was 11, set just before the for loop exited:​

aNumber ();  // 11​

See the MDN for the "initialization parameters" of a for-loop:
An expression (including assignment expressions) or variable declaration. Typically used to initialize a counter variable. This expression may optionally declare new variables with the var keyword. These variables are not local to the loop, i.e. they are in the same scope the for loop is in. The result of this expression is discarded.

Also worth reading - answer as to whether it matters if you declare a javascript variable twice in the same scope.. 
http://stackoverflow.com/questions/21726948/declaring-a-javascript-variable-twice-in-same-scope-is-it-an-issue


setTimeout Variables are Executed in the Global Scope
Note that all functions in setTimeout are executed in the global scope. This is a tricky bit; consider this:


// The use of the "this" object inside the setTimeout function refers to the Window object, not to myObj 



var highValue = 200;

var constantVal = 2;

var myObj = {

highValue: 20,

constantVal: 5,

calculateIt: function () {

setTimeout (function () {

console.log(this.constantVal * this.highValue);

}, 2000);

}

}



// The "this" object in the setTimeout function used the global highValue and constantVal variables, because the reference to "this" in the setTimeout function refers to the global window object, not to the myObj object as we might expect. 



myObj.calculateIt(); // 400 

// This is an important point to remember.




CLOSURES

These are used throughout JavaScript, and for instance closures are used extensively in Node.js - closures are workhorses in Node.js’ asynchronous, non-blocking architecture. Closures are also frequently used in jQuery. 

Closures allow you to write expressive, creative and concise code. 

A closure is simply an inner function that has access to three scope chains - it’s own local variables, the surrounding function’s variables and parameters (although not its arguments object), and the global variables. 



function showName(firstName, lastName){
	var nameIntro = ‘Your name is ’;

	// Then a closure - this inner function has access to the outer function’s variables, including the parameters. 

	function makeFullName() {
		return nameIntro + firstName + ‘’ + lastName;
	}

	return makeFullName();

}

jQuery example

$(function() {
​
​	var selections = []; 
	
	$(".niners").click(function() { // this closure has access to the selections variable​
		selections.push (this.prop("name")); // update the selections variable in the outer function's scope​
	});
​
});

Gotchas and rules of closures

Closures have access to variables and parameters of the outer function, even if the outer function has returned. 

function celebrityName (firstName) {
    var nameIntro = "This celebrity is ";
    // this inner function has access to the outer function's variables, including the parameter​
   	function lastName (theLastName) {
        return nameIntro + firstName + " " + theLastName;
    }
    return lastName;
}
​
​var mjName = celebrityName ("Michael"); // At this juncture, the celebrityName outer function has returned.​
​
​// The closure (lastName) is called here after the outer function has returned above​
​// Yet, the closure still has access to the outer function's variables and parameter​
mjName ("Jackson"); // This celebrity is Michael Jackson 



Here is the explanation.
The celebrityName function returns a function; the function it returns is the lastName inner function.
So when we do:
var mjName = celebrityName (“Michael”);
The mjName variable now contains the lastName inner function that was returned when we called celebrityName (). And the inner function has all the variables, including the name “Michael” that was passed into the celebrityName function.
To prove that the mjName variable contains the lasName function, we can do this:
console.log (mjName);
​
​// The output is this:​
​function lastName(theLastName) {
        return nameIntro + firstName + " " + theLastName;
    }
​
So mjName is a function expression: it is a variable with a value of a function.
Now, all we have to do to call the function stored in mjName is add the parentheses () to execute the function, like this:
mjName (); //When it executes, the following line from the lastName inner function runs;
return nameIntro + firstName + ” ” + theLastName;
And this is why the output is: “This celebrity is Michael Jackson”
When we do mjName (“Jackson”);


Closures store references to the outer function’s variables - not the actual value itself. Closures can do cool things when the variable’s value in the outer function changes before the closure is called - this can be a powerful feature. SO - closures have access to the updated values of the outer function’s variables


function celebrityID () {
    var celebrityID = 999;
    // We are returning an object with some inner functions​
    // All the inner functions have access to the outer function's variables​
    return {
        getID: function ()  {
            // This inner function will return the UPDATED celebrityID variable​
            // It will return the current value of celebrityID, even after the changeTheID function changes it​
          return celebrityID;
        },
        setID: function (theNewID)  {
            // This inner function will change the outer function's variable anytime​
            celebrityID = theNewID;
        }
    }
​
}
​
​var mjID = celebrityID (); // At this juncture, the celebrityID outer function has returned.​
mjID.getID(); // 999​
mjID.setID(567); // Changes the outer function's variable​
mjID.getID(); // 567: It returns the updated celebrityId variable 


Gotcha
Because closures have access to the updated values of the outer function’s variables, they can also lead to bugs when the outer function’s variable changes with a for loop. Read http://javascriptissexy.com/understand-javascript-closures-with-ease/ for more detail
To fix this side effect (bug) in closures, you can use an Immediately Invoked Function Expression (IIFE), such as the following:





Check if variable is empty

You can just check if the variable has a truthy value or not. That means
if( value ) {
}
will evaluate to true if value is not:
	•	null
	•	undefined
	•	NaN
	•	empty string ("")
	•	0
	•	false



Check if variable is defined

if (typeof variable !== 'undefined') {…}



JavaScript version of jQuery’s $(document).ready(){…}

document.addEventListener("DOMContentLoaded", function(event) { 
  //do work
});
