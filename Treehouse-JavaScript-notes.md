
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

Strings are objects - that have properties for example. E.g. you can check the value of its length property. 

	var phrase = 'Hi';
	phrase.length;
	// Properties are dynamic and can change (e.g. if you changed the phrase to have more than two letters, the length would update too).
	
The MDN sometimes uses acurate but overly complex language to explain things: 

	string.prototype.toLowerCase();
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

`You can call a function expression in exactly the same way as a function declaration. alertRandom(); `

Function declarations vs function expressions <https://javascriptweblog.wordpress.com/2010/07/06/function-declarations-vs-function-expressions/>

##Functions break the top to bottom flow of your code.

The javaScript interpretor (of the browser) jumps around your javaScript when you use functions. 

	var alertRandom = function() {
		 var randomNumber = Math.floor( Math.random() * 6 ) + 1;
		 alert(randomNumber); 
	};
	
	alertRandom();
	// JavaScript interpretor will jump up the page to now execute the function (and when it gets there, it has to jump off to execute some built in javaScript functions too!)
	
Functions are used all the time in javaScript programmes, and it's very common to have one function call another function, which calls another function, and so on. In this case, `as each funtion completes, it returns to the function that called it.` `That is why lots of devs like to organise their functions at the top of their scripts - grouping them together makes the code easy to organise and read.` 

##Getting information from a function
It's very very common to `return a value from a function' as opposed to just doing something in a function (like printing a random number). If you return a value from a number, there are all sorts of options open to you as to what to do with that value (the flexibility is great).

So you use the `return` keyword.

`When the browser's JavaScript interpretor comes across the return keyword, it leaves the function, and provides the value following the keyword`

	var getRandomNumber = function() {
		 var randomNumber = Math.floor( Math.random() * 6 ) + 1;
		 return randomNumber; 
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

JavaScript provides separate scopes for each function, so `each function acts like it's own individual universe`. This is helpful as it stops variables clashing! (e.g. if you had two variables called width in different functions, they wouldn't clash).

On the other hand, `any variables you create in a script that aren't contained in a function, are considered to have 'global scope' and be part of the bigger global universe`. 

* All functions can access the global scope, in that all functions can change the value of a variable from the global scope.
* `**But it's generally a bad idea to access global variables in your functions**. It makes tracking down errors harder, and makes your functions dependent on global variables in other parts of a script`.
* Similarly, `it means you can't really reuse your functions in other scripts, as they aren't independent and easily reusable`, as they depend on global variables from elsewhere in a particular script. 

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

`When it comes to considering what condition I need to make my code run the right amount of times, I found it's easier to input very small numbers into your code (like 1 or 2) and see what the outcomes and conditions should be. Then you can work up from here` (say if you wanted your code to repeat 27 times, you could just apply the same principles that you'd worked out would work for 1 or 2).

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
`It's very common for programmers to use variables which hold true or false values - these are known as flags (used to determine the state of a particular condition)` - I use these myself when it comes to sliders, setting the isSliderInUse variable to have a value of true when an arrow is pressed, and only setting it back to false after the movement is completed, thereby preventing people double tapping an arrow and breaking the slider code. 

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
		// This outputDiv variable isn't holding any old value (like a string, boolean or integer) - it's holding a very special thing, an object which holds a reference to a particular spot on a webpage - i.e. *******a NODE*******, and it represents the tag in the page.
		
		// Like other objects in a web browser, this DOM object/Node has it's own methods and properties. innerHTML being one of its properties
		
		outputDiv.innerHTML = message; 
		
	}
	
	
#OBJECTS - a key data structure

Huge subject - javaScript is often referred to as a Object Oriented / Object based programming language.

`Almost everything in javascript = functions, arrays, strings, numbers, & booleans for example, are either an object, or can be treated as an object.`

Simplest way to think of an object - something that has: 

* properties
* methods

###Properties  
Are like a variable that belongs to the object. 

###Methods  
Something the object can do, or that can be done to the object. 

For example, the array object has properties like [1,2,3].length, and the array object also has lots of methods as above, like push, shift etc. 

`One of the great things about objects (compared to arrays) is that you can use clear key names so that people know what the data values relate to`. 

####You can also create your own objects

It's a big part of more advanced javaScript to create your own objects. 

####Focus for now though is one particular use of objects - to store and access data

So far looked at two ways of storing data, variables and arrays. 

But `javaScript objects let you store data in property/value (or key/value) pairs`. Think of a key/property name like a variable name, and a value like the value of that variable.

`So think of an object as a single item that holds multiple variables`.

####How to create an object

Start by assigning an `object literal` to a variable. 

	var student = { };
	
{ } - these represent an object. (don't get mixed up with the square brackets which represent an array).

For the key value pairs, the key acts like a variable, so the normal rules apply for naming them (can't start with numbers, don't need quotes round them etc): 

	var student = {
		name: "Dave"
	};

The value part can be any of the data types we've covered, so a string, boolean, integer, even an array. You can even put another object as a property of an object.

	var student = {
		name: "Dave",
		grades: [20,23,25,29]
	};

To make easy to read, put each new property value pair on a new line and indent them. And put a space after the colon. Pick a style and stick to it. 

	var person = {
		name: 'Sarah',
		age: 35,
		student: true,
		skills: ['JavaScript', 'HTML', 'CSS']
	};

`So javaScript objects let you store multiple pieces of information in a single variable - so in this way they are similar to arrays. However, arrays use a number (an index) to access an array items, whereas objects use a key to access their properties`. 

####Two ways to access object properties

1). You can use the brackets method (less common):

	person['name'];  
	e.g. alert( person['name'] ); 

2). However a more common and easier way is 'dot notation':

	person.name  
	e.g. alert( person.name );

You `can also set/update a property's value this way`: 

	person = {
		name: 'Chris',
		age: 35
	}
	
	person.name = 'Bob';  
	(you could also have done person['name'] = 'Bob')
	
You can `also create new properties on the fly` this way: 

	person = {
		name: 'Chris',
		age: 35
	}
	
	person.country = 'England';
	// This line adds a country property to the object, but also assigns that property a value. 
	

One way to think of an object (like the person object - so an object used to store multiple properties and values) is like a kind of package for variables - think of properties as a collection of variables contained inside the object. 

`This helps keep related data grouped together in one easily accessible unit - therefore simplifying the handling of data - you can pass an object (and all of it's properties) as a single argument to a function for example (particularly helpful if you want to return a lot of information from a function - remember the return keyword in javaScript only lets you return one thing, but by returning an object full of information, you can create a function that returns one thing, but that's full of lots of information)`. 

JS Fiddle on `accessing and updating` properties: <http://jsfiddle.net/chrisonside/t385xcee/>

####You can also access properties and methods of the values

For example person.skills.length and person.skills[0] - `since the value of skills in this object is an object itself (an array), we can access properties of that object too`. 

We can also access methods of values too, e.g. person.skills.join(', ')

	var person = {
		name: 'Sarah',
		age: 35,
		student: true,
		skills: ['JavaScript', 'HTML', 'CSS']
	};

	function print(message) {
		var div = document.getElementById('output');
    	div.innerHTML = message;
	}

	var message = '<p>Hello, my name is ' + person.name + '.</p>';
	message += '<p>I am ' + person.age + ' years old</p>';
	person.name = 'Jordan';
	message += '<p>But I wish my name was ' + person.name + '.</p>';
	message += '<p>I have ' + person.skills.length + ' programming skills, and my favourite is ' + person.skills[0] + '.</p>';
	message += '<p>My skills listed are' + person.skills.join(', ') + '.</p>';
	print(message);
	
##'for in' - Looping through an object's properties

Because array values have a numeric index, a for loop provides an easy way to access each item in the array. 

`But for objects, you can access each property in an object using a special type of loop only available to objects - the for in loop, which loops through each property in an object.`

	var person = {
		name: 'Sarah',
		age: 35,
	};
	
	for ( var key in person ) {
		console.log(key);
	}
	// So far we are only accessing the key names, so this would output name & age
	
* So the format is `for ( var key in object ) { }`
* key is just a variable name, a bit like a placeholder in a function. So you can change this to anything you want. e.g. 
	
		for ( var propName in student ){
			console.log(propName);
		}

* for, var and in are keywords though - they can't be changed. The var keyword is optional though (MDN includes it in their documentation).

**`To actually access the values of the properties, you can only use bracket notation inside a for in loop, dot notation won't work` - if you tried in the following example to have person.propName, the javascript interpreter would literally look for a property called propName. So it has to be bracket notation. **

	var person = {
		name: 'Sarah',
		age: 35,
	};
	
	for ( var propName in person ) {
		console.log( person[propName] );
	}
	
If you wanted, you could console log the property names and their values: 

	var person = {
		name: 'chris',
		age: 35
	};
	
	for( prop in person ) {
		console.log( prop, ': ', person[prop] );
	}
	// Note that a cool feature of javascript console is that it lets you print out multiple strings, just be adding commas followed by the next string you want to print.  
	
	
##Mixing and matching arrays and objects

It's very common to combine the two by creating an array of objects. 

`Objects are great as the descriptive key names make it easy for anyone viewing the object to know what the data is`. So we could update our array from earlier to include objects inside the array: 

	var quizInfo = [
			['What is the capital of China?', 'beijing'],
    		['What is the capital of England?', 'london'],
    		['What is the capital of the USA?', 'washington'],
    		['What is the capital of France?', 'paris']
	];
	
Would become: 

	var quizInfo = [
		{
			question: 'What is the capital of China?',
			answer: 'beijing'
		},
		{
			question: 'What is the capital of England?',
			answer: 'london'
		},
		// and so on
	];

Now, whereas with the array when we were looping through the questions and wanted to access data, we'd have something along the lines of:

	question = quizInfo[i][0];
	answer = quizInfo[i][1];
	
Now (using the objects within an array approach), we can simplify this & and make the code more readable by getting rid of the second array notation, by adding a property name instead.

	question = quizInfo[i].question;
	answer = quizInfo[i].answer;
	
`So whilst multi dimensional arrays work fine, having objects within arrays just makes your code easier to read.`  

Note that if your objects don't have many properties, it's fine to put them on one line, if it makes it more readable: 

var quizInfo = [
		{ question: 'What is the capital of China?', answer: 'beijing'},
		{ question: 'What is the capital of England?', answer: 'london'},
	];
	
##So recap
	// array literal
	var array = [];

	// object literal
	var object = {};

#JavaScript Object Notation - JSON

So JavaScript objects: 

* provide a structured way to store data
* give you one location to store a lot of information
* let you organise that information as easy to access key value pairs

**`Because objects provide such a great way to store and access data, they've become the model for one of the most popular data exchange formats on the web - JSON`.**

JSON is commonly used in combination with AJAX, to exchange data between a server and a web browser.  

E.g. using AJAX, a browser could: 

* request a list of the latest photos uploaded on the Flickr website
* the `information for those images is sent in JSON format, which can easily be converted to a javaScript object` and used to display those images on a webpage 

Other examples:

Web servers also exchange information with each other using the JSON format. For example you could build a programme in PHP, that sits on your web server an talks to Twitter - if you use  web server to request that Twitter sends you the latest tweets that feature your hash tag. The data Twitter sends your web server is in JSON format. 

There are even databases that use JSON to send and receive data, to update and read from a database. MongoDB for instance. 

Treehouse uses it to store data about users - <https://teamtreehouse.com/christopherreidy.json>

Good plugin is JSON view for Chrome - lets you read JSON easily. 

##Note - JSON is not the same as a JavaScript object

JSON looks just like a JavaScript Object Literal - however, it isn't exactly the same...

`JSON is really just a string` that is a series of characters - so letters, numbers, symbols, inside of quote marks. 

Web servers are awesome at sending strings of text around the internet - after all, that's all HTML is (a string of tags and words).  

So JSON is a string that's formatted just like a JavaScript Object Literal - but why? Because `once a web browser gets a hold of that string, it can easily convert it to a pure JavaScript object - and you can then use your own programming to work with that pure JavaScript object`.

In order to `convert a JSON string into a JavaScript object`, the pure JavaScript approach to this is using the `JSON.parse(jsonString);` - there might be alternatives for different libraries and frameworks, but this is the pure javascript way. 

#JS Fiddle for searching student records

<http://jsfiddle.net/chrisonside/mm4nmbq9/2/>


#jQuery

Relates to the interactive layer

So you have

* mark-up - HTML
* presentation - CSS
* Behaviour and interactivity - JavaScript/jQuery

Mid 2000s, several pieces of JavaScript software, know as javascript libraries, emerged - jQuery being one of them - to simplify the adding of interactivity for web dev.

`jQuery is just like any other function - you call it using the dollar sign, then pass it parameters (selecting which element to target), then the selected elements get returned. You can then add any of the jQuery methods on them to add interactivity and behaviour.` *JQUERY DOES THIS BY MANIPULATING THE DOM*  

####Unobtrusive javaScript

Unobtrusive javaScript is all about putting user first and making website function regardless of the user's device, browser or connection. 

<http://blog.teamtreehouse.com/unobtrusive-javascript-important>
It is the separation of behaviour from markup or structure. Just like the CSS gurus of old taught us there should be a separation of layout from markup, there should be a separation of behaviour from markup. That’s HTML for the content and structure of the document, CSS for the layout and style, and Unobtrusive JavaScript for behaviour and interactivity. 

`It boils down to this: your site, and it’s content, should still be accessible when JavaScript is unavailable – the only way to guarantee this is by employing Unobtrusive JavaScript techniques.`

####jQuery

* helps you obtain the goal of unobtrusive javaScript according to this video...
* is a piece of software/a javascript library - so basically a collection of javascript code. jquery is javascript. 

So you can use jquery like a function - jQuery() - shorthand is $()

If you feed the jquery function with a string of the selector you want to add behaviour to - `what the jQuery function returns, is the jQuery representation of those matched elements`.  

`Because it's a jQuery representation of those matched elements, you can call additional jQuery methods on them to add interactivity and behaviour.`

Good to refer to the <api.jquery.com> documentation as you work. 

jQuery employs principle of least surprise - so if you know one method called hide(), you can take a guess that there's another method called show()

####Completion functions

Quite like this phrase. Loads of methods have an optional completion function parameter. For example you could have $( '.book' ).show( 'slow'); or you could add a completion function:

$( '.book' ).show( 'slow', function() {
	// What goes here will happen after book selector has shown
});

####Method chaining

jQuery helps you reduce repetition in your code with method chaining. 

So adding methods after each other to affect the same selected elements. 

Chaining works because most jQuery methods return the element selected - so the hide method for example will return the selected element. 

	$( '.book' ).hide(); // Will return the selected book element.
	
And so as most of the jQuery methods return the selected element, you can then chain another method and it will get to work on that selected element. 

jQuery chain able functions run from left to right. Subsequent chained methods won't run until the first chained method is complete (and has returned the selected element to work on)

	$('.div').hide(2000).show(2000);
	
##The DOM

When the browser reads the html file, it creates a tree like structure of nodes - the DOM tree / Document Object Model. 

A node is a branching point that reveals more nodes. E.g. html (reveals head and body, body reveals container div, container div reveals h1, p, etc)

The DOM can be interrogated in your code to find out more info about the page. 

`But as well as interrogating the DOM, it can be manipulated`

E.g. manipulated as in html elements being added or removed - you use javaScript for this. Historically browsers didn't agree as to how to manipulate the DOM, but frameworks like jQuery helped smooth over any inconsistencies. 

`Whilst most modern browsers now agree on the DOM implementation, the javaScript can often be lengthy - people use jQuery for ease of use and backwards compatibility`. 

##Working in inspect element

cmd shift j

The document object can be accessed in the console by using the document variable - every browser has this defined:

	document
	
Everything in the html document hangs off this document object. E.g. this would bring back an array of all of the children in the head of the document (so all the script tags and meta tags in the head etc) 

	document
	document.head.children

You can access an element in that array by passing in an index. E.g. this time on the body 

	document.body.children[0];
	
This is a very brittle way to programme though, as you don't know that element will always be first in the DOM (you might make mark up changes).

Main takeaway is that everything in the DOM can be accessed programatically.  

####Traversing the DOM

The process where you can move around the DOM from one element to another is called traversal.

So we did it just now, going from the document to the document.head.children to the document.head.children[0]. 

But modern browsers allow you to select elements in a less brittle way: 

	document.getElementByClassName('targetDiv');
	// You don't need a . before targetDiv, as you've already said you want to get a class name. 
	
You can of course run this command in the console, just as you can in your javascript.

You can also use an index if you like: 

	document.getElementByClassName('targetDiv')[0];

If you're calling elements by ID or class name, there are various javascript methods to use but they vary slightly (especially across older browsers) - therefore jQuery is best as it's simple and works across all older browsers, simply calling elements by their CSS selectors, whether that be an ID or class.  

`So you can manipulate the DOM using javascript, but it's easier to do using jQquery`.


##Key components of the jQuery API

`DOM Manipulation methods`:

* Add/remove HTML elements
* Update/read HTML element attributes (e.g. check if an element has a class or not)
* Transform HTML elements (e.g. hide or show elements or cause some sort of transformation effects to happen. `Manipulation over time`)

`Traversing the DOM methods`: 

* Moving from parent element to its children
* Moving from child element to its parent
* Moving from sibling to sibling elements

`Event methods`:

* Keyboard and Mouse events

##jQuery APU documentation

Note that in the jQuery API documentation, some methods are duplicated in the various `documentation categories` - so addClass for instance appears in both the Attributes and CSS documentation categories. 

`Dimensions` is a handy category as there are methods for getting and setting the CSS dimensions for the various properties (handy when doing custom animations).

`Effects` is also a useful category. So this covers `manipulation over time`.

`Events` - so when a user interacts with a thing. E.g. user clicks mouse, or presses key, or resizes window. 

`There are also special events which are triggered by the browser itself when something happens`.

`Offset` - this category is to help figure out the offset of a particular element, whether from the top or left, or from a parent or from the document element as a whole etc. Lots of methods available. You can both query and animate the offset in some circumstances.

`Traversing` - all the methods you want to traverse the DOM and then also to manipulate the DOM while you are traversing. 

`Selectors` - very useful, shows you lots of selectors, some of which you'd only use for behaviour (you'd be unlikely to use them in your CSS). You can also learn a bit about CSS by looking at this section. 

When coding jquery, consider first what you're doing - `am I traversing the DOM or also manipulating it? Am I adding events? etc.`

#Document ready - ready() method in jQuery
When it comes to using jQuery, you want it ready once the DOM hierarchy has been fully constructed. So we use the ready() method for this.

N.b. This is better than the load event, which is when the page (including images and so on) is loaded. But we want jQuery ready for action once the DOM tree has been constructed by the browser. 

So we'd have something like: 
	
	function myCode() {
		$('.warning').hide().show('slow');
	}

	$(document).ready(myCode); 
	// The reason we don't call myCode with parentheses here, is that we don't want to call the function ourselves, rather we want jQuery to run the code when it's ready to. 
	
That's a key point I think, as to why you sometimes call functions with () and sometimes not - it makes sense that if you include the () you'd call the function right away, whereas not having parentheses gives more control, and means the function is only called when our programme wants it to be called. 
	
Would also work if you used a function expression: 

	var myCode = function() {
		$('.warning').hide().show('slow');
	}

	$(document).ready(myCode); 
	
Or you could use an anonymous function, very common in jQuery.

	$(document).ready(function() {
		$('.warning').hide().show('slow');
	});
	
If you are calling jQuery at the very bottom of your mark-up (before closing body tag), you don't really need the ready() function, as you can assume the DOM tree has been constructed up to this point already. So if you want to dive straight in with your jQuery and start manipulating nodes above where you call jQuery, you can do this without requiring the ready() function. 

And it's best practice to include jQuery at the foot of a page, to improve user experience. 

It's common to use the CDN version too, as users will download it quicker from the servers around the world, also they might already have that version cached from that CDN already, if they've visited your webpage before and it's the same version. 

####jQuery documentation notes

So for the ready() method for example, it gives an example of: 

	$( document ).ready( handler )

If you scroll up the documentation, it provides info as to what that handler could be - in this case a function, which executes after the DOM is ready. 

Handler − a function that executes each time the event is triggered.

Note that a Click Handler is slightly different - it is also a function that executes each time something happens, but in this case, specifically after a click event - $('button').click(); - If you wanted, you could have another handler (e.g. an anonymous function) inside of that click handler. 

#Four P's of problem solving

####Preparation

* get jQuery in the project. 
* Set main aim and solution

####Plan

* Pseudo code for how to do it


####Perform
e.g. of the first three P's in action:

	// Problem to solve: Prevent spoilerphobes from seeing spoilers
	// Solution: Hide spoilers and reveal them through user interaction


	// 1. Hide spoiler
	$('.spoiler span').hide();

	// 2. Add a button
	$('.spoiler').append('<button>Reveal Spoiler</button>');

	// 3. When button pressed
	$('.spoiler button').click(function() {
		// Show spoiler
		$('.spoiler span').show();
		// Get rid of button
		// When using a handler (in this case the annoymous function) within a click handler function like this, you can use a special VARIABLE called this, which refers to THIS OBJECT that something is happening to.
		$(this).remove();
	});

####Perfect 
Say if you wanted more precision, and there were for instance different nodes with the class name spoiler, you could update the code. That way you would only be targeting the specific spoiler clicked on.

	$('.spoiler span').hide();

	$('.spoiler').append('<button>Reveal Spoiler</button>');

	$('.spoiler button').click(function() {
		$(this).parents('.spoiler').children('span').show();
		$(this).remove();
	});
	
###Note
Remember, with chaining, a jQuery element is returned. 

In the case of hide(), it returns all the selected elements that match that CSS selector. 

But in the case of prev() and next(), it returns the sibling either previous or next to the element you are selecting. 

So rather than this: 
	
	$(this).parents('.spoiler').children('span').show();

I could have done it this way instead: 
	
	$(this).prev().show();

Prev() would return the sibling to the selected element, then I could show that sibling. 

I prefer my way though, as it allowed for other elements to be inserted into the DOM retrospectively. 

#jQuery lightbox example

	// Problem: Currently user clicking on image in gallery takes them through to dead-end image page
	// Solution: Create a lightbox, where the background fades and the large image appears in overlay
	
	// Rather than having the overlay mark up in the DOM already (and then just showing that div when required), it's more user friendly and best practice to append that mark-up using javascript. 
	// Reason being that you don't want to add any additional mark-up that's unnecessary. Therefore if people don't have jQuery or javascript turned on, you're not forcing them to download stuff they don't need.
	// We can do this because jQuery allows you to create a DOM element that isn't part of the DOM yet, and still use it in your jQuery code.
	
	var $overlay = $('<div id="overlay"></div>');
	// N.b. var overlay = '<div id="overlay"></div>' would have just been a string, but we want a jQuery object. 
	
	var $image = $("<img>");
	var $caption = $("<p></p>");

	//Add an image to overlay
	$overlay.append($image);

	//Add a caption to overlay
	$overlay.append($caption);

	//Add overlay
	$("body").append($overlay);
	// Note that we had display: none on the overlay in our CSS

	//Capture the click event on a link to an image
	$("#imageGallery a").click(function(event){
	
		event.preventDefault();
		var imageLocation = $(this).attr("href");
		// Update overlay with the image linked in the link
		$image.attr("src", imageLocation);
		
		// Show the overlay.
		$overlay.show();
		
		// Get child's title attribute and set caption
		var captionText = $(this).children("img").attr("title");
		$caption.text(captionText);
	});

	// When overlay is clicked
	$overlay.click(function(){
		//Hide the overlay
		$overlay.hide();
	});

#Mobile friendly nav dropdown

	//Problem: The nav looks gross in smaller browser widths and on small devices
	//Solution: Hide the text links and swap them out with a more appropriate navigation

	//Create a select and append to #menu
	var $select = $("<select></select>");
	$("#menu").append($select);

	//Cycle over menu links
	$("#menu a").each(function(){
		var $anchor = $(this);
		//Create an option
		var $option = $("<option></option>");

		//Deal with selected options depending on current page
		if($anchor.parent().hasClass("selected")) {
    		$option.prop("selected", true);
    	}
    
    	//option's value is the href
    	$option.val($anchor.attr("href"));
    	//option's text is the text of link
    	$option.text($anchor.text());
    	//append option to select
    	$select.append($option);
    });
    
    //Bind change listener to the select
    $select.change(function(){
    //Go to select's location
    window.location = $select.val();
    // Note that the value of the select reflects the value of the option inside that is selected
    });
    
    // We use media queries in the CSS to say when to show and hide the large nav and the mobile friendly dropdown.
    
#Form Validation

	
	// Problem: Hints are showing even when the form is valid
	// Solution: Hide and show them at appropriate times

	// Set variables to make code more readable
	var $password = $('#password');
	var $confirmPassword = $('#confirm_password');

	// Hide hints to start with
	$('form span').hide();

	// Set up simple validation functions that return boolean values
	function isPasswordValid() {
		return $password.val().length > 8;
	}

	function arePasswordsMatching() {
		return $password.val() === $confirmPassword.val();
	}

	function canSubmit() {
		// Only activate the button if both the above returned values are true
	return isPasswordValid() && arePasswordsMatching();
	}

	// Set up event handler functions
	function passwordEvent() {
		if(isPasswordValid()) {
			$password.next().hide();
		} else {
			$password.next().show();
		}
	}

	function confirmPasswordEvent() {
		if(arePasswordsMatching()) {
			$confirmPassword.next().hide();
		} else {
			$confirmPassword.next().show();
		}
	}

	function enableSubmitEvent() {
		$('#submit').prop('disabled', !canSubmit());
		// Nice technique here - so rather than say 'disabled', true/false, you are working out if the canSubmit() function returns true or false and then setting the opposite for the disabled property.
	}

	// Set up listeners and call appropriate event functions
	$password.focus(passwordEvent).keyup(passwordEvent).keyup(confirmPasswordEvent).keyup(enableSubmitEvent);
	$confirmPassword.focus(confirmPasswordEvent).keyup(confirmPasswordEvent).keyup(enableSubmitEvent);
	
	// Initialise the submit button being disabled
	enableSubmitEvent();
	

#Drawing application, where you can create new colors

// Cache the initial color (one of our color list items will already have the selected class in the mark up)
var color = $('.selected').css('background-color');
// Then grab the canvas element, and grab a drawing context using the javaScript getContext method
var $canvas = $('canvas');
var context = $canvas[0].getContext('2d');
// Set a global variable of lastEvent so that we can use this at various points in our script
var lastEvent;
// Set a flag
var mouseDown = false;

// When clicking on control list items (the three dots)
// N.b. delegating the click, as we want it to apply to dynamically added (to the DOM) elements. 
	
	$(".controls").on("click", "li", function(){
		//Deselect sibling elements
		$(this).siblings().removeClass("selected");
		//Select clicked element
		$(this).addClass("selected");
		//cache current color
		color = $(this).css("background-color");
	});
  
	//When "New Color" is pressed
	$("#revealColorSelect").click(function(){
		//Show color select or hide the color select
		changeColor();
		$("#colorSelect").toggle();
	});

	//update the new color span
	function changeColor() {
		var r = $("#red").val();
		var g = $("#green").val();
		var b = $("#blue").val();
		$("#newColor").css("background-color", "rgb(" + r + "," + g +", " + b + ")");
	}
	
	//When color sliders change
	$("input[type=range]").change(changeColor);

	//When "Add Color" is pressed
	$("#addNewColor").click(function(){
		//Append the color to the controls ul
		var $newColor = $("<li></li>");
		$newColor.css("background-color", $("#newColor").css("background-color"));
		$(".controls ul").append($newColor);
		//Select the new color
		$newColor.click();
	});

	//On mouse events on the canvas
	$canvas.mousedown(function(e){
		lastEvent = e;
		mouseDown = true;
	}).mousemove(function(e){
		//Draw lines
		if(mouseDown) {
    		context.beginPath();
    		context.moveTo(lastEvent.offsetX, lastEvent.offsetY);
    		context.lineTo(e.offsetX, e.offsetY);
    		context.strokeStyle = color;
    		context.stroke();
    		lastEvent = e;
    	}
    }).mouseup(function(){
    	mouseDown = false;
    }).mouseleave(function(){
    	$canvas.mouseup();
    });


#JQuery plugins

Millions out there - some do specific things (e.g. a slider), whilst other plugins are a whole suit of tools which solve a whole range of web application problems (e.g. <https://jqueryui.com/>). 

key things to consider are: 

* Find one that does what you need
* Don't include too many - each will weigh down your code
* Find one with good documentation
* That is actively maintained & developed - you can often see plugin activity in github
* That is responsive friendly
* That plays nice with mobiles

##Plugin patterns

Most plugins follow the same pattern, which makes it easy to incorporate them into your site.

* A JavaScript file (every plugin will have this)
* A CSS file (most will have a CSS file)
* Images (e.g. icons for buttons - lots of plugins have a few images too)

<http://git.blivesta.com/animsition/>
<https://github.com/blivesta/animsition> - github, online site for sharing projects and managing code using the file version control system known as git.  

In this project, the author keeps the javaScript files & CSS files that do the magic, in the src folder. However, he puts the files that he is distributing, in the `dist` folder, i.e. the distribution folder, just like in our ad repo. 

**Note that each plugin author arranges their files in github in different ways, so the above is not always the case at all**

####Downloading the plugin files

* If we `download zip` - we can examine the complete project in our finder. 
* Treehouse guy recommends then changing the dist folder name to the name of the plugin, and making it a flat file - so taking the CSS and JavaScript files out of their folders and putting them into the now renamed dist folder (e.g. now called animsition). 
* Then, he drags this folder into his project, into the js folder. 
* Note that he doesn't try and integrate the js or CSS for animsition into his project's existing JS and CSS files - it's best practice to keep all of the files for a plugin together in a single folder - so keep both the CSS and JS files for Animsition, in the Animsition folder, which now sits in your project's js folder. 
* He keeps the full fat js files to begin with, so he can understand how the plugins work. Then when it comes to production, he deletes them and only includes the minimised versions. 

####jQuery plugin pattern

######1.Attach files

* Remember to include jquery in your project too (at bottom of page is best practice) or nothing will work! (e.g. use a CDN). 
* You need to call jQuery prior to your plugin script tags reference
* You'll also need to reference the CSS file (for the plugin) in your project (e.g. in the head section) - you should include this reference before the reference to your main CSS file, as that way you can override the plugin's default styling with your own styling - also, if the author ever does important CSS updates, you can include their updated CSS file, and not worry about overwriting any CSS changes you've made. 

######2.Structure your HTML

######3.Add our programming

* Add your own JAvaScript to actually get the plugin to work (either within script tags, or more likely, via an external js file.)
* Select an element on the page using jquery (read the plugin documentation to see what element we should target)
* Call the plugin function - the easiest part, it's usually something like `$('.target-div').animsition();` - it can often be as simple as adding one line.

######4.(Optional) - customise plugins
Good plugins are powerful, in that they allow you to customise the plugin. 

Most plugins let you set/change settings, by `passing a javascript object literal when you call the plugin`. This is simply a set of name value pairs. In the case of a plugin, the `options object` is made up of option names and accompanying settings (that you want to provide for each option) - the authors will have built their plugin to examine the options object, examine the values provided, and configure the plugin accordingly.

Always start with the documentation for guidance on the options object - most plugins will let you pass a javascript object literal (and will advise on the options and settings).

	`$('.target-div').animsition({
		inClass: 'fade-in-right-lg',
		outClass: 'fade-out-right-lg',
		linkElement: 'header a',
		inDuration: 1000,
		outDuration: 500
	});
	// in this example, we read the documentation for what the loading effect (inClass they call it) and outgoing animations are, when we want the fading out to the right effect. And also, rather than go through our html markup and attach classes to every link element in our header, we saw that we could configure the link element in our javascript object literal which we pass the plugin. 
	
####Sticky js

In the case of <http://stickyjs.com/>, when you choose to fork from github, and then look through the files in github, you see that the only file necessary to download is their sticky js file. There is no CSS file or any images to download. 

Similar to the Animsition plugin, you call the plugin from your main.js file (or whatever you've called your external javascript file): 

	$('.header').sticky();

If you look under the hood in inspect element, you can see that a class gets appended to your element (think it was 'is-sticky') - so you can then add your own CSS which targets the element when it has the class is-sticky. e.g. you might want to change the color of the header and it's links when it becomes sticky. 

`Plugin programmers often add their own custom events` to jquery's event model, and you can then add your own progamming on the back of this custom event being triggered. `Sticky JS has a custom event` called `sticky-start` for instance: 

	$('.header').on('sticky-start', function(){
		$('description').html('We build <strong>amazing</strong> apps');
	});
	
	$('.header').on('sticky-end', function(){
		$('description').html('We build apps');
	});
	
####Slick js

Pretty cool slider, with great documentation. Swipe friendly (or can disable swipe). 

One thing to note here, `if you are only using a plugin on one particular page, it's fine to just call the plugin from a script tag at the bottom of that particular page (after including jquery and the plugin scripts)`, as this stops every page from having to reference the plugin in the main.js file.

With slick js, we included two CSS files from the plugin in the end - this is sometimes the case that there are multiple CSS files - the first slick CSS file handled layout and all the essentials, whereas the second referred to user interface elements, and is totally optional, as Slick js recognise that lots of designers might want to use their own UI elements, and they didn't want to clutter up the main slick CSS file unnecessarily. 

**Most jquery plugins provide 2 ways to change the appearance of whatever the plugin does.**	 
	
	* display settings, which you can change as part of the configuration object
	Other times, the plugins look and feel is dictated by the CSS file
	
Not all plugin documentation (Slick for example) says how CSS changes will affect layout, so you have to experiment sometimes - change one CSS property at a time in this case, so you can work out what does what (use inspect element to make it easier). E.g. Slick added it's navigation dots via generated content (`:before` in this case). Add your additions to your main.css file (rather than amending the slick CSS file) - as mentioned above, if the plugin creator updates their plugin, you want to just be able to drop the latest files into your project, rather than dropping them in and worrying about losing your CSS updates or having to weave your CSS changes into that updated slick file. 


##Sometimes, plugins don't work well together

e.g. Sticky js was being affected by Slick.js

Looking in inspect element, we see that `sticky js uses position fixed`, which `takes an element out of the flow of the page` - so it looks like out Slick.js carousel is simply lying on top of the fixed (sticky) element. 

It was simply a case of adding a z-index to the sticky header in this case. 

Usually every plugin issue can be solved using inspect element, knowledge of HTML, CSS and JavaScript. 