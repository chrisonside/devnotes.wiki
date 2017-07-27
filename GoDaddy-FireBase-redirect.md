
The canonical (primary) format for will’s site is www.willreidy.com

Firebase automatically changes the http to https (I think)

To get willreidy.com to redirect to www.willreidy.com, I set up a further redirect in firebase. In setting up this redirect, I also had to authorise this at the godaddy end - this involved adding the text record that Firebase spat out (when I created the redirect) to the TXT (Text) records in Godaddy (the TXT value for this redirect was google-site-verification=EX7A5R..etc.). I’d previously set up a TXT record for www.willreidy.com (TXT record being firebase=will-website)

It took a little time to propagate after making the changes, but if you now look in incognito mode in chrome: 
willreidy.com will redirect to https://www.willreidy.com
(also http://www.willreidy.com will direct to https://www.willreidy.com) 

Nic has it the other way round, with the www domain redirecting to http://nic.....com - it’s personal preference. 

Note - when you do a speed test, if you run the speed test on the domain that’s not your canonical one, you will get the messages about there being a redirect which is slowing things slightly.

