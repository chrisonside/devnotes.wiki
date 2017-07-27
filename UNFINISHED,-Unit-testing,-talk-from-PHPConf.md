# Unit testing talk

* Make testing enjoyable
* Make it useful - eliminate bugs and make your life easier, reduce pre-release stress
* You don’t start with 100% coverage, or become a testing expert overnight. 
* Aim for 100% coverage long term. But start small and practice.
* Aim is to get to genuine TDD. 

### Automated testing gives you:
* control
* discover bugs you didn’t know existed
* more confidence in your code - leads to writing more features, and less bugs

## 4 step process to unit testing

1. Write tests when you see a bug
2. Write tests when you improve code
3. Write tests as you write new code
4. Write tests before you write code

e.g. if you’ve found a bug - find where the bug occurs, and write a test case to reproduce the bug
`Fail -> Fix -> Pass`
Express the intent of your code through the tests

Unit tests help you prevent future breaks, and help you understand code when you’re looking back through the tests. So unit tests are a viable alternative to comments. It’s the same effort as comments.

It also helps other devs, as when they are doing work your tests will let them know if they’ve messed up your code.

>More tests = easy to write = never fall too far

Write less code as your tests should be very clear and focused

You’ll know when each piece of code passes, so you won’t have to test that later when debugging

Whenever you go to test something using a var_dump, write a unit test. 

Don’t waste time with scenarios that don’t need testing
e.g. $total = 5;
$this->asssertNotNull($total);
Whilst you’d expect a database to fail, if you’re manually setting a variable value in your code, don’t do the above and write an unnecessary test. 

How many cases should you write?
Cycloclimatic complexity


$this->assertJsonStringEqualsJsonString(‘
	{
		“data”: [
			
			{
				“slug”: “fallout4”,
				“name”: “Fallout 4”
			}	
	
		]
	}
’, $response);

###Recap:
* Testing takes practice
* Write tests when you see a bug
* Write tests when you improve code
* Write tests as you write new code
* Write tests before you write code
* Text unexpected scenarios

>Testing = pre-emptive debugging

