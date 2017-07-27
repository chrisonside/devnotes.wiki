Answer from <http://stackoverflow.com/questions/2035645/when-is-javascript-synchronous>

JavaScript is single threaded and has a synchronous execution model. Single threaded means that one command is being executed at a time. Synchronous means one at a time i.e. one line of code is being executed at time in order the code appears. So in JavaScript one thing is happening at a time.

Execution Context

The JavaScript engine interacts with other engines in the browser. In the JavaScript execution stack there is global context at the bottom and then when we invoke functions the JavaScript engine creates new execution contexts for respective functions. When the called function exits its execution context is popped from the stack, and then next execution context is popped and so on...

For example

	function abc() {
		console.log('abc');
	}


	function xyz() {
		abc()
		console.log('xyz');
	}

	var one = 1;
	xyz();

In the above code a global execution context will be created and in this context var one will be stored and its value will be 1... when the xyz() invocation is called then a new execution context will be created and if we had defined any variable in xyz function those variables would be stored in the execution context of xyz(). In the xyz function we invoke abc() and then the abc() execution context is created and put on the execution stack... Now when abc() finishes its context is popped from stack, then the xyz() context is popped from stack and then global context will be popped...

#####Now about asynchronous callbacks

Asynchronous means more than one at a time.

**Just like the execution stack there is the Event Queue**. When we want to be notified about some event in the JavaScript engine we can listen to that event, and that event is placed on the queue. For example an Ajax request event, or HTTP request event.

**Whenever the execution stack is empty, like shown in above code example, the JavaScript engine periodically looks at the event queue and sees if there is any event to be notified about**. For example in the queue there were two events, an ajax request and a HTTP request. It also looks to see if there is a function which needs to be run on that event trigger... So the JavaScript engine is notified about the event and knows the respective function to execute on that event... So the JavaScript engine invokes the handler function, in the example case, e.g. AjaxHandler() will be invoked and like always when a function is invoked its execution context is placed on the execution context and now the function execution finishes and the event ajax request is also removed from the event queue... When AjaxHandler() finishes the execution stack is empty so the engine again looks at the event queue and runs the event handler function of HTTP request which was next in queue. **It is important to remember that the event queue is processed only when execution stack is empty**.

For example see the code below explaining the execution stack and event queue handling by Javascript engine.

	function waitfunction() {
    	var a = 5000 + new Date().getTime();
    	while (new Date() < a){}
    	console.log('waitfunction() context will be popped after this line');
    }

	function clickHandler() {
    	console.log('click event handler...');   
	}

	document.addEventListener('click', clickHandler);

	waitfunction(); //a new context for this function is created and placed on the execution stack
	console.log('global context will be popped after this line');

	<html>
    	<head>

	    </head>
    	<body>
        	<script src="program.js"></script>
    	</body>
	</html>
	
Now run the webpage and click on the page, and see the output on console. The output will be

wait() context will be popped after this line
global context will be emptied after this line
click event handler...
The JavaScript engine is running the code synchronously as explained in the execution context portion, the browser is asynchronously putting things in event queue. So the functions which take a very long time to complete can interrupt event handling. Things happening in a browser like events are handled this way by JavaScript, if there is a listener supposed to run, the engine will run it when the execution stack is empty. And events are processed in the order they happen, so the asynchronous part is about what is happening outside the engine i.e. what should the engine do when those outside events happen.

So JavaScript is always synchronous.