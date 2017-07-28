#Loops & Arrays

##3 questions you always ask yourself when you're making a loop

1. What do I want to repeat? 
2. What do I want to change each time? 
3. How long should we repeat? 

e.g. if we had a createBalloon() function where we were passing it a name of someone, then co-ordinates for each person:

var mates = ['chris', 'tom', 'pete'];

fill(255,0,0);
createBalloon(mates[0], 10, 30);
createBalloon(mates[1], 13, 40);
createBalloon(mates[2], 15, 60);

1. What do I want to repeat? It'd be the createBalloon function/command
2. What do I want to change each time? It'd be the mates number reference, and the x and y coordinates
3. How long should we repeat? Until there are no more friends left 

##Which loop should I use? 
#####While
* The Loop must repeat until a certain condition is met. 
* If the condition is false at the beginning of the loop, the loop is never executed. 
* The condition may be a numeric or an alphanumeric entry

#####Do-While
* This loop will always execute the body of the loop at least once. 
* Do-while is an exit-condition loop - meaning the condition is checked at the end of the loop. 
* The do-while loop is a good choice when you are asking a question, whose answer will determine if the loop is repeated. 

#####For
* `For loops are repeated a specific number of times`, determined by the program or user. <http://www.cs.utah.edu/~germain/PPS/Topics/for_loops.html>
* The for loop counts the number of times the body will be executed. 
* The for loop is a great choice where the number of repetitions is known, or can be supplied by the user. 

#####Which one to use? 
<http://stackoverflow.com/questions/4640617/when-to-use-the-for-loop-over-the-while-loop>
If you know the number of iterations the loop should run beforehand, I would recommend the for construct. While loops are good for when the loop's terminating condition happens at some yet-to-be determined time.

<http://stackoverflow.com/questions/3875114/why-use-a-for-loop-instead-of-a-while-loop>
In your case, you don't gain much besides one less line of code in the for loop.
However, if you declare the loop like so:
	
	for(int i = 0; i < x; i++)

…you manage to keep i within the scope of the loop, instead of letting it escape to the rest of the code.

Also, in a while loop, you have the variable declaration, the condition, and the increment in 3 different places. With the for loop, it is all in one convenient, easy-to-read place.

One more important note. There is a semantic difference between the two. While loops, in general, are meant to have an indefinite number of iterations. (ie. until the file has been read...no matter how many lines are in it), and for loops should have a more definite number of iterations. (loop through all of the elements in a collection, which we can count based on the size of the collection.)

##Arrays
<http://www.w3schools.com/php/php_arrays.asp>

An array stores multiple values in one single variable. 

And you can access the values by referring to an index number. 

In PHP, there are 3 types of arrays: 
Indexed arrays
Associative arrays
Multi-dimensional rays

CARRY O N FROM HERE… 



##Declaring a variable in PHP and JavaScript

PHP - array();

##Sorting arrays
PHP has several functions that deal with sorting arrays. 

Some functions sort based on the array keys - other functions sort based on the values. 

**These sort functions act directly on the array variable itself, rather than returning a new sorted array**

Some functions maintain the correlation between the keys and values after the sort - others reset the keys numerically after the sort. 

Different functions sort things differently - e.g. from low to high, numerically, alphabetically, randomly, user defined etc. 

If any of these sort functions evaluates two members as equal, then the order is undefined (the sorting is not stable)

<http://php.net/manual/en/array.sorting.php>

##array_keys & array_values - PHP

Array_keys() and array_values() are very closely related functions: the former returns an array of all the keys in an array, and the latter returns an array of all the values in an array.
<http://www.tuxradar.com/practicalphp/5/6/9>
	
	<?php 
	$array = array('first'=>'111', 		'second'=>'222', 'third'=>'333');
	
	// get the first key: returns 			'first'
	print array_shift(array_keys($array));

	// get the last key: returns 'third'
	print array_pop(array_keys($array));
	
	// get the first value: returns '111'
	print array_shift(array_values($array));
	
	// get the last value: returns '333'
	print array_pop(array_values($array));
	?>
	
There are two other parameters which can be passed to array_keys():
* a value to match
* and whether to perform strict matching (the default for checking is the == operator, but if you specify 1 as the third parameter, the check will be done with ===). 

	<?php
    	$users[923] = 'TelRev';
    	$users[100] = 'Skellington';
    	$users[1202] = 'CapnBlack';
    	$userids = array_keys($users, "TelRev");
    	var_dump($userids);
    	// This time the $userids array will only contain one element, with a value of 923. 
	?>


##Modifying arrays
The push function is a really useful one, which basically pushes new values into an array. 