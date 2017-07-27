# Token matching

Notes taken from <https://css-tricks.com/serious-form-security/>

1. Generate a token, a secret code

This token is part of our 'session', so it will be stored server side.

	From <https://www.w3schools.com/php/php_sessions.asp>
	A session is a way to store information (in variables) to be used across multiple pages.

	Unlike a cookie, the information is not stored on the users computer.

2. Also apply that token as a hidden input on the form itself (when the form is first generated in the browser)

So now the token exists both on the client side and the server side, and we can match them when the form gets submitted and make sure they're the same. I.e. we're ensuring that any submission is our form and not some 3rd party script firing stuff at us from a different server.

So we'll:

1. Start a session
2. Create function to build a token, apply the token to our session, & then return the token for our use.

	session_start();
	
	function generateFormToken($form) {
		
		// Generate token from a unique value
		$token = md5(uniqid(microtime(), true));
		
		// Take that generated token and write it to the session variable (to check against hidden field when form is submitted)
		$_SESSION[$form.'_token'] = $token;
		
		return $token;
	}
	
3. Now you have that function, just before you build the form in the markup, can the function to create the value

		<?php 
			// Generate a new token for the $_SESSION super global
			$newToken = generateFormToken('form1'); 
		?>

4. And now you can use the token as a hidden input into the form itself
		
		<input type="hidden" name="token" value="<?php echo $newToken ?>"

5. Create a function to cross reference token values when the form is submitted

		function veryifyFormToken($form) {
			// Check if a session is started and a token transmitted, otherwise return error
			if(!isset($_SESSION[$form.'_token'])){ 
				return false;
    		}
    
    		// Now check if the form is sent with a token in it
    		if(!isset($_POST['token'])) {
				return false;
    		}
    
			// Now compare the tokens against each other - if they are not the same, return an error
    		if ($_SESSION[$form.'_token'] !== $_POST['token']) {
				return false;
    		}
    
			// Otherwise all good, they both exist and are the same, return true! 
    		return true
    	}
    	
This post <https://css-tricks.com/serious-form-security/> talks about added measures you can make, such as when we detect foul play, logging the error for our own reference, by writing to a text file on the server.

You could also build a whitelist of acceptable post names and then check each incoming one, just in case hackers tried to post values to us that don't have names from inputs in our own form. 

### Cleaning values

Once you've checked that the tokens match and that the form inputs are legit, you might for example want to then send an email (e.g. a confirmation email) that includes the values submitted.

But taken the inputs exactly as entered and sending them on is a security risk. E.g. JavaScript could be entered into a text field an then sent over email and potentially ran when the email is opened.

For simple fields like "Name" there is no reason to use any special tags, so we strip them completely using strip_tags()

For textures where there might be the occasional reason to use some tags, use htmlentities() function to covert them safely. 

	$message .= "Name: " . strip_tags($_POST['req-name']) . "\n";

	$message .= "NEW Content: " . htmlentities($_POST['newText']) . "\n";

That articles also talks about better cleaning through declaring ENT_NOQUOTES and "UTF-8" as well, and running stripslashes. 

