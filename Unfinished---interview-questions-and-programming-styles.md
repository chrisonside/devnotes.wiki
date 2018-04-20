// Closures



function outerFunction(input) {
	
	var privateVariableOne = 1;
	var privateVariableTwo = 2;

	function innerFunction() {
		privateVariableOne++;
		console.log(privateVariableOne * privateVariableTwo);
	}

	return innerFunction;

}

// Every time outer funtion is called, a new private scope is returned
var counter1 = outerFunction();
var counter2 = outerFunction();

counter1(); // 4
counter2(); //4




// You can return the function directly instead of naming it

function countVehicles(noun) {

	var count = 0;
	// This log will only show up once for each time the outerfunction is called and a new private scope is returned (e.g. var cars = countVehicles('cars'))
	console.log(count);

	return function() {
		count += 1;
		return count + noun;
	}
}

var cars = countVehicles('cars'); // will display the console log of 0
cars(); // 1 cars
cars(); // 2 cars

var bikes = countVehicles('bikes'); // will display the console log of 0
bikes(); // 1 bikes
bikes(); // 2 bikes





// https://medium.com/javascript-scene/master-the-javascript-interview-what-is-a-pure-function-d1c076bec976
// 	What's a pure function?
// 	Given the same input, you'll always get the same output. And no side effects will be produced.
//	Important for having deterministic, predictable code that can be easily tested
// 	Gives you 'referential transparency'
// 	Dead giveaway for an impure function is if it makes sense to call it without using its return value - for pure functions that a no-go.
//	Pure functions are the simplest, most easily reusable building blocks of code in a program - KISS

/* 	Remember, there are 3 major ways in which functions are used
	1. Mapping inputs to outputs (so these functions produce some output based on inputs). PURE FUNCTIONS fall under this category
	2. Procedures (i.e. called to perform sequence of steps, like a list of instructions for computer to follow - known as procedural programming) 
	3. For I/O - these functions exist to communicate with other parts of the system - e.g. network requests, or the screen (e.g. output something to the screen based on user input), or storage, or system logs etc.
*/

const double = x => x * 2;
double(5); // Will always ouput 5
// 	This is a pure function. Will always ouput same given the same input. And no side effects, such as logging the value to the console or saving to disk. 




//	https://medium.com/javascript-scene/10-interview-questions-every-javascript-developer-should-know-6fa6bdf5ad95
/* 	What is asynchronous programming, why important in javaScript 
	Sychronous means that:
		- bar function calls
		- and conditionals
	code is executed sequentially from top to bottom, blocking on long-running tasks such as network requests and disk I/O.

	Asynchronous programming means that the engine runs in an event loop: 
		- When a blocking operation is needed, the request is started, and the code keeps running without blocking for the result.
		- When the response is ready, and interrupt is fired
		- the interrupt causes an event handler to be run, where the control flow continues
		- so it's this way that a single program thread can handle many concurrent operations

	Note that user interfaces are asynchronous by nature, and spend most of their time waiting for user input to interupt the event loop and trigger event handlers.

	Similarly Node is async by default - the server works the same, waiting in a loop for a network request and accepting more incoming requests while the first one is being handled. 
*/

/* 	What are the Event Loop, Call Stack and Event Queue
https://hackernoon.com/understanding-js-the-event-loop-959beae3ac40
	
	This was a great article that explained the Event Loop in the context of the V8 JavaScript engine, which powers chrome and node. 

	JavaScript has a single Call Stack:
		- where it keeps track of what function is currently executing
		- and which function will be called next

	What is a stack? 
		- an array-like data structure but with limitations
		- whereby you can only add items to the back
		- and remove the last item
		- so a weird kind of array
		- example was a pile of plates - can only remove top plate or add to the stack

	About to execute a function? 
		- it is added to the Call Stack (stack of plates)
		- if that function calls another function - add another plate to the stack
		- if you ever get an error in the console, you get a long message that shows the path of execution - i.e. what the call stack looked like at that exact moment of error

	So if your function made a network request or set a timeout... 
		- Wouldn't that freeze the entire browser until it had finished executing and allowed the call stack to continue?
		- NOPE - in practice, the freezing doesn't happen, this is because of the `Event Table` and `Event Queue`

	The Event Table
		- Every time you call a setTimeout function or you do some async operation, it is added to the Event Table. (I am guessing some people run setTimeout in demo's as a quick way of simulating an async operation).
		- The Event Table is a data structure that knows that a certain function should be triggered after a certain event (such as click, mouseover or timeout (note that timeout is different to setTimeout - https://developer.mozilla.org/en-US/docs/Web/Events/timeout))
		- Once the event occurs, the Event Table sends a notice to the Event Queue.
		- That's all the Event Table does, accept entries, keep tabs on things, and clever enough to trigger certain functions and inform the Event Queue when the time comes.  

	The Event Queue 
		- This is a data structure similar to the Call Stack. 
		- Again you can add items to the back of the data structure. 
		- But you can only remove items from the front.
		- This Event Queue stores the correct order in which the functions should be exectured.
		- Needs to send them to the Call Stack - this is where the Event Loop comes in

	The Event Loop
		- Finally we reach the Event Loop... 
		- This is ALWAYS RUNNING
		- It constantly checks if the Call Stack is empty
		- Think of it like a ticking clock, every second it ticks and first checks the Call Stack:
			- If the Call Stack is empty, it looks into the Event Queue
				- Something in the Event Queue? - move it to the Call Stack
				- Nothing in the Event Queue? - Event Loop chills and does nothing (before checking straight away again)

	setTimeout(() => console.log('first'), 0)
	console.log('second')

	'second' will be logged before 'first'
	Because javaScript sees the setTimeout and decides to add it to the Event Table and continue executing. This then has to go through the Event Table, Event Queue and wait for the Event Loop to tick in order to run.

	So: 
		- The Event Table is the Chinese street captain. 
		Consuming info to it's data structure. When an event happens, trigger the correct function and let the Event Queue know

		- The Event Queue - local agency
		An array like data structure, stores the correct order in which functions need to be executed.
		Can't execute the functions though, needs a transporter to get them to the Call Stack

		- The Event Loop
		Crank/Transporter. 
		Never sleeps - constantly checking the Call Stack to see if it's empty, and if so, looks to see what's up next in the Event Queue

		- The Call Stack
		The Big Dog
		JavaScript's single call stack
		Where it keeps track of which function is running now
		And which will be added next
		It's an array like data structure - the pile of plates

	'User interfaces are asynchronous by nature, and spend most of their time waiting for user input to interrupt the event loop and trigger event handlers.'
	https://medium.com/javascript-scene/10-interview-questions-every-javascript-developer-should-know-6fa6bdf5ad95
*/



/* 	What programming paradigms (style) does JavaScript support?
	
	JavaScript is a mult-paradigm language. 
	JavaScript supports: 
		1. Imperative paradigm (programming with an explicit sequence of commands that update state)
			>Control flow in imperative programming is explicit. So commands show HOW The computation takes place, step by step. http://cs.lmu.edu/~ray/notes/paradigms/
		2. Procedural paradigm (imperative + procedure calls)
			Note - what are procedure calls?
			https://www.bbc.co.uk/education/guides/z9hykqt/revision
			Functions differ from procedures in that functions return values, unlike procedures which do not. However, parameters can be passed to both procedures and functions.
			In a program for drawing shapes, the program could ask the user what shape to draw. The instructions for drawing a square could be captured in a procedure. The algorithm for this action could be a set of tasks...
		3. OOP with prototypal inheritance
			OOP is a paradigm based on the concept of Objects. 
			In OOP, programs are designed by making them out of objects that interact with each other.
			These objects might contain data (in the form of attributes), and code, in the form of methods. 
			A key feature of objects is that an object's methods can access and often modify the attributes of the object with which they are associated (objects have a notion of 'this' or 'self').
			https://en.wikipedia.org/wiki/Object-oriented_programming
			JavaScript is a prototype-based programming language, which employs cloning from prototypes rather than inheriting from a class (contrast to class-based programming, like PHP)
			>So Prototype-based programming is a style of OO pgramming, in which behaviour reuse (inheritance) is performed via a process of reusing existing objects via delegation that serve as prototypes. Delegation is the language feature that supports prototype-based programming. https://en.wikipedia.org/wiki/Prototype-based_programming
			Prototype OO uses generalized objects, which can be cloned or extended. 
			E.g. A person object would represent the properties and functionality of people in general
			Then you could a web developer object, which would be cloned from the person object, but which would be extended to include general properties specific to web developers. You could then create loads of other instances (also objects) of the person object, or of the web developer object. 
			https://www.quora.com/What-is-an-instance-of-object-in-JavaScript
			>Objects are mutable in JavaScript, so we can augment the new instances, giving them new fields and methods. These can then act as prototypes for even newer objects. We don't need classes to make lots of similar objects... Objects inherit from objects. What could be more object oriented than that? 'Douglas Crockford'

		4. Functional programming (closures, first class function, lambdas)
			https://medium.com/javascript-scene/master-the-javascript-interview-what-is-functional-programming-7f218c68b3a0
			This article argues that every large application codebase now uses functional programming ideas. 
			> FP is the process of building software by composing pure functions, avoiding shared state, mutable data and side effects. Functional programming is declarative rather then imperative, and application state flows through pure functions. 
			This style is very different to OO programming, where application state is usually shared and colocated with methods in objects. 


	The final two (Prototypal OO and Functional Programming) are known as the two pillars of JavaScript. 
	https://medium.com/javascript-scene/the-two-pillars-of-javascript-ee6f3281e7f3

	

	Note - `control flow` is the order function calls, instructions and statements (single line of code) are executed or evaluated when a program is running. 



	
		 

		

 */