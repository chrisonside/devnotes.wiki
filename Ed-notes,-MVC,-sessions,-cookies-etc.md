#Ed notes

##On MVC

Model is the data - so the larder contents, or the people. 

Controller is the class in the action, which gets called when a particular route is hit. 

View is the indexSuccess page, or a partial that contains html. 

Make your view as dumb as possible

The view should be as close as possible to a flat HTML file

Whilst on our team we mix html and php in the view - for instance, we usually have to do foreach loops in the view - on a large scale website it would be more common to use template engines like Twig or Moustache. If you use a template engine like Twig, the reason to do so is to have a super easy to read/maintain html file (the template engine then replaces the twig tags with the real content).

##Sessions and Cookies

The key thing to remember is that HTTP is stateless - as soon as the server returns a page, the connection is severed. The server won't remember the client after that, hence the need for sessions and cookies. 

You wouldn't want any important information being stored on a cookie, as the cookie is stored on the browser, and so could be accessed by the user, edited, and used to get other people's info on the server next time you made a request. 

So the way around it is to create sessions at the server level. All of the important information (id number, name, etc) are stored on the session. Say someone logs into Internet Banking, rather than each time they want a new page asking them to log in again, when they log in the first time, a new session would be set up. A temporary hash tag number (for instance) might be generated and added to a cookie (which is attached when the server sends back the web page) - this temporary hash tag number in the cookie would correspond to the session, but in isolation would not mean much (so users couldn't get into that cookie and do anything untoward). But each time the user made a further request, the server would recognise that cookie and relate it to the open session, so no need to enter the password again. 

You can set timeouts on sessions and cookies - e.g. on internet banking, when it logs you out and closes your session after 5 minutes. 

#####Serving tailored content
Large enterprises like Amazon will likely have a database entry for each individual user. When a request comes in, if the user is logged in (a session is open), the Amazon app will be clever enough to see which page you'd been looking at, then look in your session for your ID entry in the database, and make a record in the database of the type of things you've been looking at recently. Then it can tailor which content to serve you, next time you make a request and it realises it's talking to you. 

##Databases
Relational Databases - everything is in tables, and so you need to plan ahead. If you had a product table which had columns called id, model, type, characteristics, and you suddenly decided that you also wanted a price column, you'd need to add that to the whole table (rather than to just one product).

With noSQL databases, you just add a new document per database entry - as these are individual entries, not bound by tables or related to other pieces of content, you have more freedom. MongoDB is an example of a noSQL database.  

The Relational part of Relational Databases comes from the fact that the tables are interlinked. So an entry in the product table might be a category table. 

###Project
Now I've got my basic LAMP stack set up, use the command line to create tables using SQL - come up with a pretend commerce project for instance, that forces me to consider how to structure my tables. Then create the tables and insert values. Then create a very basic html page, that pulls stuff back from my database and puts them out on the page, including some of the database values (e.g. product price). I could use something like phpMyAdmin (a folder of files that I download and drop onto my Mac) as the visual interface for all this, but for this task it'll be more beneficial (practice wise) to use the command line. 

It'd also be cool to set up a noSQL database, and then pull stuff from that too. 