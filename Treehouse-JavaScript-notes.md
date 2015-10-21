
#Treehouse JavaScript notes

`JavaScript is made up of objects`

* Numbers are one type of object
* Strings are another type of object

You can grab return values and add them to variables. 

	var visitor = prompt('What is your name?');

You can access the variable to update the variable - in order to make your code easier to read. 

	var visitor = prompt('What is your name?');
	var message = 'Hello' + visitor + '. Welcome to Treehouse.';
	message += 'We\'re glad to see you, ';
	message += visitor;
	message += '. Drop by again soon.';
	document write(message);
	
#MDN - the Mozilla Developer Network

The MDN is a key resource for JavaScript developers when it comes to improving their grasp of JavaScript. 

MDN tells you all about methods and properties that objects have for instance. We'll use MDN to read up on strings. 

Strings are objects - that have properties for example. E.g. you can check the value of it's length property. 

	var phrase = 'Hi';
	phrase.length;
	// Properties are dynamic and can change (e.g. if you changed the phrase to have more than two letters, the length would update too).
	
The MDN sometimes uses acurate but overly complex language to explain things: 

	String.prototype.toLowerCase();
	// E.g. this actually just means string.toLowerCase();
	
So we could use this string method in our code: 

	phrase.toLowerCase();
	// Notes that this is another case of returning a value - running this method returns a string with the value of the phrase in lower case letters. 
	// However, it's worth noting that this method doesn't update the original variable. So if you do: 
	document.write(phrase);
	// It would still be 'Hi'; 	

So when we programme with JavaScript, we are often using `objects` - for example;

	* A string
	* The document
	* The browser's console
	
N.b. the document: 
`The HTML DOM Document. In the HTML DOM object model, the document object represents your web page. The document object is the owner of all other objects in your web page. If you want to access objects in an HTML page, you always start with accessing the document object.`
	
Objects have properties (which are kind of like variables for an object, which hold information about the object).

They also have methods
	
### Quick demo project

You should test regularly, ideally after each line of your code, to check it's working as expected. Don't test everything all in one go at the end, makes it much harder to debug (although Firebug helps with error messages).

	var job = prompt('What\'s your job?');

	var years = prompt('Name a number');

	var quality = prompt('Describe your programming skills');

	alert('You\'re done!');
	var story = 'If you are a ';
	story+= job + ', ';
	story+= 'then you have to have at least ' + years;
	story+= ' years experience or you\'ll only ever be an ';
	story+= quality + ' ' + job + ' for the rest of your life';
	alert(story);

##Working with numbers

	
	var secsPerMin = 60;
	var minsPerHour = 60;
	var HoursPerDay = 24;
	var daysPerYear = 365;
	var age = prompt('What\'s your age?');
	var secsPerLife = secsPerMin * minsPerHour * HoursPerDay * daysPerYear * age;
	var message = 'You\'ve been alive for ' + secsPerLife + 'seconds';
	alert(message);
	
##Be careful - when you retrive input from a user, number inputs are often retrieved as strings. 

So it's a good idea to convert strings that contain number characters into real numbers. So if a user input (e.g. in a form field, or a prompt) asks their age, deal with this in your js code. 

JavaScript has a few methods for doing  this conversion. 

	parseInt() - to convert a string that contains number characters to a whole number. So you give it a string, and it returns an integer value. 
	
	parseFloat() - to convert to a floating number. 
	
	N.b. if you pass in a string that contains number characters and letters, only the number characters get converted. 
	
	e.g. parseFloat('1.89 light years away');
	// 1.89
	
	However if the string begins with letters rather than number characters, you get NaN - the parseInt and parseFloat methods look at the start of the string for the number characters. 
	parseInt('That is so 2004');
	// NaN
	
**So if you are dealing with user inputs and want to use their inputs to do maths, always convert their inputs to real numbers using parseInt or parseFloat**

##The Math Object

You can use the math object to create random numbers. 

The Math Object can be explored on the MDN - it has all kinds of properties and methods. 
	
e.g. Math.round(); or Math.random();

Math.random is used lots to add spice and variety to JavaScript apps. Math.random selects a floating number between 0 and 1 (**but never 1**). 

In javaScript and in programming languages in general, code runs inside out - so in this example, Math.random() * 6 is evaluated first, then the Math.floor method: 

	Math.floor( Math.random() * 6 )
	// This code will always provide a random number between 0 and 5.
	// If you wanted a random number between 0 and 6, it'd be: 
	Math.floor( Math.random() * 6 ) + 1
	
	//Example code to generate random number and print out result
	var input = prompt('Please input a number');
	var topNumberPossible = parseInt(input);
	var randomNumber = Math.floor( Math.random() * topNumberPossible ) + 1;
	var message = "<p>" + randomNumber + " is a number between 1 and " + topNumberPossible + ".</p>";
	document.write(message);
	
The following code produces a random number from 1 to 6 and stores it inside a variable named dieRoll:

	var dieRoll = Math.floor( Math.random() * 6 ) + 1;
	
#Decision Making

Programmers use conditional statements to control the flow of their programmes, and make them respond differently depending on conditions inside the programme. 

The most important part of the conditional is the condition (i.e. the test) itself. 

No matter how complex your condition, the computer will always judge your condition on simply whether it is *true* or *false*.

`True and false are booleans - a third type of value (along with strings and numbers) that are vital in javaScript.`

javaScript provides all kind of comparison operators to help you see if conditions are true or false (<, >, >= etc)

Conditionals never have a ; after the closing }

	if(condition) {
		// Code will run if condition met, otherwise nothing happens and programme continues
	}
	
We can also provide code that runs only if the condition is false (this is often used by devs, as a fallback for when if conditions are not met)

	if(condition) {
		// Run this code
	} else {
		// If condition not met, run this instead
	}
	
Few oddities: 

	("3" == 3)
	// This is true surprisingly, as the javaScript interpretor converts the first 3 to an integer when there is a == symbol used (i.e. the equality operator, which makes some allowances for different types of values). 
	
	(3 < 'apple');
	// Would be true, as you can compare numbers and letters, and letters always come after numbers. 
	
	("3" === 3)
	// False. Here we use the strict equality operator, which compares the type as well as the value. 
	
`Professional javaScript programmers tend to use the strict operator more (===), as it gives them more control`. - just using the equality operator can get you into trouble. 

`It's also better to use the !==` strict not operator rather than != for the same reasons as above. 

**So err on the strict side when making comparisons.**

###Random number guessing script

Example that uses assigning a returned value to a variable, the Math object, parseInt, a conditional, and concatonation.  

	var randomNumber = Math.floor( Math.random() * 6 ) + 1;
	var guess = prompt('Pick a number between 1 and 6');
	if (parseInt(guess) === randomNumber) {
	alert('You guessed right!');
	} else {
		alert('Sorry, the number was actually ' + randomNumber + '. Bye!');
	}
	
###Boolean values

You can assign a boolean value to a variable, just like you can a string or number. This is a common way to keep track of a certain condition through a programme. 

This code demonstrates asssigning a boolean value to a variable. Though the code below seems longwinded compared to the code previous, it actually makes our programme more flexible, as it allows us to respond to multiple conditional outcomes.  

	
	var correctGuess = false;
	
	var randomNumber = Math.floor( Math.random() * 6 ) + 1;
	
	var guess = prompt('Pick a number between 1 and 6');
	
	if (parseInt(guess) === randomNumber) {
		correctGuess = true;
	}
	
	if (correctGuess) {
		alert('You guessed right!');
	} else {
		alert('Sorry, the number was actually ' + randomNumber + '. Bye!');
	}

`if (correctGuess) is shorthand for if(correctGuess === true)`

####else if clause

`javaScript allows us to have multiple outcomes using else if clauses`

	if() {
	
	} else if() {
		// No limit to the number of else if clauses you can have (that get run if the first if condition is false)
	} else if() {
		// If any of these else if conditions are met, the code executes and all subsequent else if (or fallback else) code is skipped
	} else {
		// This is an optional fallback
	}
	

#else if example, with nested if statements and booleans

	var correctGuess = false;
	var randomNumber = Math.floor(Math.random() * 6 ) + 1;
	var guess = prompt('I am thinking of a number between 1 and 6. What is it?');
 
	if ( parseInt(guess) === randomNumber) {
    correctGuess = true;
	} else if ( parseInt(guess) > randomNumber ) {
    var guessLower = prompt('Sorry that\'s wrong - the number I\'m thinking of is lower that your first guess. Try once more!');
    // Nested if statement
    if (parseInt(guessLower) === randomNumber) {
      correctGuess = true;
    }
	} else if (parseInt(guess) < randomNumber) {
    var guessHigher = prompt('Sorry that\'s wrong - the number I\'m thinking of is higher that your first guess. Try once more!');
    if(parseInt(guessHigher) === randomNumber){
      correctGuess = true;
    }
    }

	if( correctGuess ) {
    	document.write('Nice one, you 	guessed the number');
	} else {
    document.write('<p>Sorry. The number was ' + randomNumber + '.</p>');
	}

###Combining multiple tests into a single condition

This is easy using the and operator '&&' (both conditions need to be true, or the code won't run).

	( 20 < age && age < 30)

* Each condition is treated seperately. 
* Then the && operator steps in and combines the two booleans. 

Likewise, we have an or operator `||` - where one of the conditions has to be true for the code to run. 

`There's no limit to the number of && operators you can string together`

`You can also string together multiple || operators`


#Functions

JavaScript sometimes called a functional programming langauges, as functions are at it's heart. 

Simply, functions are a set of instructions that you want to run over and over again. 

They have a good example of providing instructions to assistant to get coffee. You declare the function (i.e. give instructions), and then each day, invoke the function (go and get me my coffee)

function goToCoffeeShop() {

}
// Remember, no semi-colon after a function's closing curly bracket

goToCoffeeShop();
// The () are what call the function and activate its programming

It's common for devs to put functions at the top of their file. Remember that the function won't be run immediately, rather memorised by the browser ready for later use (just as your assistant memorised your coffee instructions).

Cool thing about functions is that you can repeat that code over and over again. 

`There's another way you can create a function, called a function expression.` This is a very common technique which allows you to assign a function to a variable. 

	var alertRandom = function() {
		 var randomNumber = Math.floor( Math.random() * 6 ) + 1;
		 alert(randomNumber); 
	};
	// We end function expressions with semi colons, weird!

// Notice that with function expressions, there is no name after the function keyword - it's an annoymous function, with the name coming from the variable. 

You can call a function expression in exactly the same way as a function declaration. alertRandom(); 

Function declarations vs function expressions <https://javascriptweblog.wordpress.com/2010/07/06/function-declarations-vs-function-expressions/>

##Functions break the top to bottom flow of your code.

The javaScript interpretor (of the browser) jumps around your javaScript when you use functions. 

	var alertRandom = function() {
		 var randomNumber = Math.floor( Math.random() * 6 ) + 1;
		 alert(randomNumber); 
	};
	
	alertRandom();
	// JavaScript interpretor will jump up the page to now execute the function (and when it gets there, it has to jump off to execute some built in javaScript functions too!)
	
Functions are used all the time in javaScript programmes, and it's very common to have one function call another function, which calls another function, and so on. In this case, `as each funtion completes, it returns to the function that called it.` That is why lots of devs like to organise their functions at the top of their scripts - grouping them together makes the code easy to organise and read. 

##Getting information from a function
It's very very common to `return a value from a function' as opposed to just doing something in a function (like printing a random number). If you return a value from a number, there are all sorts of options open to you as to what to do with that value (the flexibility is great).

So you use the `return` keyword.

`When the browser's JavaScript interpretor comes across the return keyword, it leaves the function, and provides the value following the keyword!`

	var getRandomNumber = function() {
		 var randomNumber = Math.floor( Math.random() * 6 ) + 1;
		 alert(randomNumber); 
	};
	
	var dieRoll = getRandomNumber();
	// E.g. we can store the value in a variable which we can use later
	
It's super common to create functions that return a value (rather than just do something, like print an alert). E.g. you might have a function which finds total cost, taking into account VAT, discounts etc and then use that value for various tasks, like printing the price on a website, or adding to a person's online bill. 

`It's possible for a function to have more than one return statement in it, by using conditionals - but only one value will be returned. You cannot return multiple things at once!!!`

So a function can only return a single value: a variable, a string, a number, a Boolean value, and so on.

`The return keyword should really be the last thing in a function, as the JavaScript interpretor will exit immediately upon seeing this keyword.`


#####Inputting data to a function

Extremely common to give info to functions. JavaScript functions accept arguments - these are called parameters. 

Then you can use the parameter inside the function, just like any variable. 

	function goToCoffeeShop(drink) {
		alert(drink + 'is on the way!');
	}
	
Makes functions more flexible as you can pass different arguments and get different results. 

You `can pass multiple arguments to a function` - each argument is stored in a separate parameter. 

A parameter is a variable in which the function stores information (an argument) passed to it. 

Don't pass too many arguments to a function though, or it gets tedious and bloated when you call the function. Two or three arguments is usually the most passed to any one function. 

N.b. a neat trick you can do with the console - once the browser loads javascript, you can call any function in that javaScript file directly in the console. 

`As programmes become more complex, you end up with multiple functions in your scripts. You also start using javaScript that others have written, like jquery!`

##Scope

JavaScript provides separate scopes for each function, so each function acts like it's own individual universe. This is helpful as it stops variables clashing! (e.g. if you had two variables called width in different functions, they wouldn't clash).

On the other hand, any variables you create in a script that aren't contained in a function, are considered to have 'global scope' and be part of the bigger global universe. 

* All functions can access the global scope, in that all functions can change the value of a variable from the global scope.
* **But it's generally a bad idea to access global variables in your functions**. It makes tracking down errors harder, and makes your functions dependent on global variables in other parts of a script.
* Similarly, it means you can't really reuse your functions in other scripts, as they aren't independent and easily reusable, as they depend on global variables from elsewhere in a particular script. 

It's vital to remember: 

* `Always remember to use the var keyword when creating a variable within a function` - otherwise your function is reaching out into the global scope and you might inadvertently overwrite a global variable with the same name. 


####Programming defensively and custom error messages. 

`A good dev looks out for ways their code will break. So we will input a custom error message when testing our function.`

A custom error message will ensure that an error is displayed in the console and the programme stops - this is called programming defensively. 

	function getRandomNumber (lower, upper) {
	if ( isNaN(lower) || isNan(upper) ) {
		throw new Error('Both arguments must be numbers');
	}
	
	// Otherwise keep running the programme, and return a random number between the two parameters.
	return Math.floor(Math.random() * (upper - lower + 1)) + lower;
	
	}

	// Call the function	console.log(getRandomNumber(2,23));
		

#Loops, Arrays and Objects

Loops - convenient/powerful way to repeat the same actions a certain number of times, or until a certain condition is true.

Arrays - a way to store multiple pieces of information

Objects - `another way of storing information, by assigning different properties and property values to a variable. You will frequently use objects to exchange data between websites using Ajax and even for communicating with some types of databases`. 

###Loops

#while
	while(condition) {
		// execute code
	}
	
**Loops are often used alongside counters.**

	function randomNumber(upper) {
		return Math.floor( Math.random() * upper ) + 1;
	}
	
	var counter = 0;
	while (counter < 10) {
		var randNum = randomNumber(6);
		document.write(randNum + '');
		counter+= 1;
	}
	

* `You need something in the loop to change` (i.e. some way of breaking out of the loop), such as a variable changing inside the loop (a counter in the example above) - `else you'll get stuck in an infinite/endless loop` - a very bad thing! (and can crash webpages)

* You can also use the `break` keyword to exit a loop. 

The beauty of using a loop, is that it's very flexible - if I wanted 100 random numbers, I could just change the while to be counter < 100. 

When it comes to considering what condition I need to make my code run the right amount of times, I found it's easier to input very small numbers into your code (like 1 or 2) and see what the outcomes and conditions should be. Then you can work up from here (say if you wanted your code to repeat 27 times, you could just apply the same principles that you'd worked out would work for 1 or 2).

#####Important note - how javaScript interpreter runs code

Take the code example above - the javaScript interpreter: 
* reads through the programme, memorising the function and checking for any syntax errors
* Only then does it start to run the programme, starting by creating a variable named counter and storing the value 0 in it.
* It then looks at the while loop, testing the condition. If the condition is satisfied, the interpreter enters the code block, first generating a new random number from 1-6, then writing that number to the page, then adding 1 to the counter variable. Then it goes back to the start of the while counter and checks it again... 
* It runs that code block over and over until the condition is no longer true. Then the loop ends and the programme continues - in this case, the loop is the last code in this progamme, so that script is done and the programme ends. 

#do while loops

Different as it always runs at least once. 

So it doesn't check the condition until the code block has run at least once. 

	do {
	
	} while(condition)
	
Then it the condition is true, it runs again and again until the condition is no longer true. 
	
#####When would you use a do while? 
If you wanted to prompt a user for information and make sure the user gives it to you. For example if you wanted to pop open a prompt box saying please give me your email address to the user, and then if they didn't give it to you, as your condition wasn't met, pop open the prompt box again until the correct answer is supplied. 

##Notes on flags
It's very common for programmers to use variables which hold true or false values - these are known as flags (used to determine the state of a particular condition) - I use these myself when it comes to sliders, setting the isSliderInUse variable to have a value of true when an arrow is pressed, and only setting it back to false after the movement is completed, thereby preventing people double tapping an arrow and breaking the slider code. 

#For loops

`The most popular kind of loop in javascript`

* For loops are a little more complicated than do or do while loops, but they do basically the same thing, just differently. 

* `For loops are commonly used where you want actions to run a certain number of times.`

* For loops are also a common way to work with arrays (you'll use for loops frequently to look through all the items in an array, one at a time). 

* The main reason for loops are often used over while loops, is that the `code is much more compact with for loops`

		// note that the first part of a for loop, in this case var counter = 0, only gets run once, when we start using the loop. 
		for (var counter = 0; counter < 10; counter +=1) {
		document.write(counter);
		}

* To make it easier to read for loops, most dev will set the counter as one letter only, to reduce the code. i and j are very popular.

	for( var i = 1; i <= 10; i +=) {
		document.write(i);
	}

 
##Break statements
 
In each of these loops, while, do while and for, there is some kind of exit condition, whereby when some condition is no longer true, the loop exits. 

`But you can exit a loop differently - JavaScript includes a break statement`, which when encountered in a loop, immediately exits that loop. 

So for instance you might have a while loop that runs ten times, asking someone to guess a number between one and ten, but include a break statement in there should they guess the answer correctly before the loop has to run ten times.

`The break statement works very similarly to how the return statement works in a function. Any code that appears after the break statement will never run.`

#DRY
`Don't repeat yourself` is a key fundamental of being a decent dev. And `loops` are a great way to help ensure you stick to DRY. 

`JavaScript functions are another way to embrace DRY`

A key skill of any dev is being able to refactor and improve upon code you see, to make it more efficient. 

Often, when you are refactoring code and making it more efficient, you'll use javascript functions. And you often find that those javascript functions are reusable in other scripts or projects - this modular way of thinking is very common in javaScript. 

Here's an example of code that was refactored to make it way more efficient <http://codepen.io/chrisonside/pen/mePpMJ>

#Arrays

`An array is an example of a data structure` - a way to organise and store information.

`A variable is another example of a data structure`.

An array is a very flexible way of storing information - it can store: 

* Any number of elements 
* Any combination of data types (even other arrays)
* It's also super flexible as you don't need to know in advance how many things you are going to add to it.
* And you can add and remove items on the fly as your programme runs

####Creating an array

Use the `var keyword` and `square brackets`.

	// These square brackets indicate what's called an array literal, because there's nothing in it yet, it's an empty array, like a blank piece of paper you can write your shopping list on. 
	
	var myShopping = [];

####It's fine to populate an array as you declare it
When you populate an array, you can `either do it one line`: 

	var shoppingList = ['milk', 'eggs'];
	
`Or more commonly, if it's a longer list, break this over several lines so it's easier to read`: 

	var shoppingList = [
		'milk',
		'eggs',
		'butter',
		'bacon' 
	];
	
Note that JavaScript isn't that fussy about white space or line breaks, but writing things in easy to read format is more for your and other dev benefit. 
	
#####Accessing data in an array

With single variables, it's simple to access the data, as the variable's name is a placeholder for the value inside of it. 

Obviously an array is a list of multiple values so to access a single value in that array, we use an `index value`, which is simply a number that indicates the position of that value in the list.  

So think of an array like a numbered list, where to access an item on the list you just call out its number. 

	console.log(shoppingList[0]);
	
Note that if you try and access an item that doesn't exist yet, e.g.

	console.log(shoppingList[24]);
	
Then it would come back as `undefined` in the console (JavaScripts way of telling us that there isn't anything at index 24 in this array.) 

`One of the great (and vital) things about arrays, is that you can change them programatically` - meaning you can change, add or remove array items within your programme. 

For example a shopping cart array, which starts empty. This could be an array, whereby as customers click on products, your programme adds new items to the shopping cart array.


####Adding items to an array - 3 of the most common ways

If you go to the MDN, you can read up on arrays, and you can see for instance the properties of the `Array object`, such as Array.length, and also the methods for the Array object, such as Array.from() and Array.observe()

1). You can even add an item to an array using the length property. 
	
	var numbers = [1, 2, 3, 4, 5, 6];
	
	numbers[numbers.length] = 7;
	
	// Result [1, 2, 3, 4, 5, 6, 7];
	
2). A more common/easier way to add an item to the end of an array, is the `push method`.

The push method allows you to add one or more items to the end of an array. 

MDN example: 

	var sports = ['soccer', 'baseball'];
	var total = sports.push('football', 'swimming');
	console.log(sports); // ['soccer', 'baseball', 'football', 'swimming'];
	console.log(total); // 4
	
3). To add an item to the beginning of an array - use the javaScript 'unshift method';

	var sports = ['soccer', 'baseball'];
	var total = sports.unshift('football');
	console.log(sports); // ['football', 'soccer', 'baseball'];
	console.log(total); // 3
	
##Removing items from an array

1). POP - the opposite of push, where you pop an item off the end of an array. 

`Note that pop() also retrieves the last item from an array, not just removes it:`

	var numbers = [1, 2, 3, 4, 5, 6];
	numbers.pop();
	console.log(numbers); [1, 2, 3, 4, 5];
	var last = numbers.pop();
	console.log(last); [5];

	
2). SHIFT - removes first item of an array. 

`Pop and Shift are often used for code where it's a queue of some kind, such as first in first out - known as FIFO`

##Combining Loops and Arrays

Very common to combine loops and arrays - and particularly the use of the `For Loop to iterate through an array`.

	var names = ['chris', 'sarah', 'clive'];
	for (var i = 0; i < names.length; i+=1) {
		console.log('Student name is ' + names[i]);
	}
	
Common task is to take an array and print it as a list somewhere. `Reusable function` could be: 

	function printList(array) {
		var listHtml = '<ol>';
		for(var i = 0; i < array.length; i+=1) {
			listHtml += '<li>' + array[i] + '</li>';
		}
		listHtml += '</ol>';
		print(listHtml);
	}
	
	// Then call the function
	var blah = [12, 'tennis', 'monkey'];
	printList(blah);

##Other useful array methods

There are over 24 array methods

####Join

Takes all the items in an array and returns a string separated by a supplied character. Great way to display all the items in an array in a single line. 

	var daysInWeek = ['Monday', 'Tuesday', 'Wednesday']; 	console.log(daysInWeek); 
	//["Monday", "Tuesday", "Wednesday"]
	var daysString = daysInWeek.join(', ');
	console.log(daysString);
	// Monday, Tuesday, Wednesday
	
####Concat

Concat one array to another

var currentStudents = ['chris', 'joan'];
var newStudents = ['terry', 'eve'];
var allStudents = currentStudents.concat(newStudents);


####indexOf

indexOf lets you search an array for a particular element. If that element is present, then that item's position is returned. 

	var fruits = ['apple', 'orange', 'berry'];
	var orangePosition = fruits.indexOf('orange');

`If item is not present, indexOf returns value of -1`. Very handy as you can check if an item is in an array or not. 

E.g. programme to see if an item is in stock or not. 

	var inStock = ['apples', 'pears', 'biscuits', 'tomatoes', 'rice', 'bread', 'milk'];

	var search;

	function print(message) {
		document.write( '<p>' + message + '</p>' );
	}

	// Make this an infinite loop with while (true) - so that we keep on prompting the user - however, make sure there is an exit possibility, such as with break like we do here
	while (true) {
		search = prompt("Search for a product in our store. Type 'list' to show all our products, and 'quit' to exit");

	// Just in case they enter it with a capital letter
	search = search.toLowerCase(); 

    if (search === 'quit') {
    	break;
    } else if (search === 'list') {
    	print( inStock.join(', ') );
    } else {
    	if( inStock.indexOf( search ) > -1 ){
        	print('We have ' + search + ' in store');
        } else {
        	print('Sorry, we do not have ' + search + ' in store');
        }
    }
	}
	
#Two dimensional arrays

You can store arrays within arrays

A two dimensional array is a list containing other lists. So an array containing other arrays. 

Visualise it as a spreadsheet - the overall spreadsheet being the first array name, then the rows being array items within (the columns being the values for each array item). 

If you wanted to store grades for various students for example: 

	var grades = [
		[80, 98, 45, 32],
		[23, 34, 68, 87],
		[25, 34, 56, 44]
	]

grades[0]; // Return all grades for first student in grades array. So [80, 98, 45, 32]
grades[0][3]; // Would return grade for first student in third test. So 32. 

You can create two dimensional arrays using any types of values, strings, numbers, boolean values, etc. 

	var playList = [
		['Born to run', 'The Boss'],
		['Imagine', 'John Lennon'],
		['Buffalo Stance', 'Nenah Cherry']
	];

	function print(message) {
		document.write(message);
	}

	function printList(songs) {
		var listHtml = '<ol>';
		for(var i = 0; i < songs.length; i+=1) {
			listHtml += '<li>' + songs[i][0] + ' by ' + songs[i][1] + '</li>';
		}
		listHtml += '</ol>';
		print(listHtml);
	}

	printList(playList);


#Quiz programme using two dimensional arrays

	// Quiz programme

	// Start score tally
	var score = 0;

	// Create series of questions and evaluate answers
		var quizInfo = [
			['What is the capital of China?', 'beijing'],
    		['What is the capital of England?', 'london'],
    		['What is the capital of the USA?', 'washington'],
    		['What is the capital of France?', 'paris']
	];

	function print(message) {
		document.write(message);
	}

	// For each question, use a prompt to ask the question
		for( var i = 0; i < quizInfo.length; i += 1 ) {
			var answer = prompt( quizInfo[i][0] );
    		// If the answer given is correct, add to score
    		answer = answer.toLowerCase();
    		if (answer == quizInfo[i][1]) {
    			score += 1;
    		}
		}

		// After loop complete, print to the screen how many the user got correct. And take away that number from the length array, to determine how many they got wrong.
		var incorrect = quizInfo.length - score;
		var announcement = 'You got ' + score + ' questions correct, and you got ' + incorrect + ' questions wrong.'
		print(announcement);


`Treehouse solution for this was pretty clean, worth looking at for future arrangements of code:`

	// Declare all variables you plan to use at top of code block, to make it easy for other divs to see what's going on
	
	var questions = [
		['How many states in the US?', 50],
		['How many continents are there?', 7],
		['How many legs does an insect have?', 6]
	];
	
	var correctAnswers = 0;
	var question;
	var answer;
	var response;
	var html;
	var correct = [];
	var wrong = [];
	
	function print(message) {
		// Assuming we have an element on the page with an ID of output
		var outputDiv = document.getElementById('output');
		outputDiv.innerHTML = message;
	}
	
	function buildList(arr) {
		var listHtml = '<ol>';
		for( var i = 0; i < arr.length; i += 1 ) {
			listHTML += '<li>' + arr[i] + '</li>';
		}
		listHtml += '</ol>';
		return listHtml;
	}
	
	for(var i = 0; i < questions.length; i += 1) {
		question = questions[i][0];
		answer = questions[i][0];
		// Remember the returned value from prompt is always a string
		response = parseInt(prompt(question));
		if ( response === answer ) {
			correctAnswers += 1;
			correct.push(question);
		} else {
			wrong.push(question);
		}
	}
	
	html += '<h2>You got the following questions right</h2>';
	html += buildList(correct);
	html += '<h2>You got the following questions wrong</h2>';
	html += buildList(wrong);
	print(html);

Note that `hardly any devs will ever use document.write method now, as there are way more efficient ways of manipulating the DOM`. 

The DOM is the browser's model of the page - so how it sees and displays all the html tags of a document. Using javascript you can work with the DOM, talking to the browser and telling it to add, remove or change content on the page. 

So:

	function print(message) {
		// getElementById() is a method of the document object.
		// This code tells the javaScript interpreter to look at the current web page, and locate a tag with the ID of output. Then update its content.  
		
		var outputDiv = document.getElementById('output');
		// This outputDiv variable isn't holding any old value (like a string, boolean or integer) - it's holding a very special thing, an OBJECT, which holds a reference to a particular spot on a webpage - i.e. a NODE, and it represents the tag in the page.
		
		// Like other objects in a web browser, this DOM object/Node has it's own methods and properties. innerHTML being one of its properties
		
		outputDiv.innerHTML = message; 
		
	}
	
	
#OBJECTS - a key data structure