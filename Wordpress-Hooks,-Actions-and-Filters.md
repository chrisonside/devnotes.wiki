A few notes based on [this blog about WordPress hooks](https://code.tutsplus.com/articles/the-beginners-guide-to-wordpress-actions-and-filters--wp-27373)

Wordpress hooks give us the ability to do the following to Wordpress, via an `API in our themes, plugins, and other custom development efforts`

* customize
* extend
* enhance

>Hooks enable us to literally hook into parts of the Wordpress Page lifecycle to retrieve, insert or modify data, or they allow us to take certain actions behind the scenes.

Note that you can't throw in hooks at random execution points - there are times that certain hooks fire and therefore optimal times to take advantage of that.

## The WordPress page life cycle

Basically a combo of the events that take place between the browser requesting a page and a server returning that page.

>Whilst Wordpress is running its series of (database) queries and preparing to render data back to the browser, it's looking at all of the custom hooks (i.e. the actions and filters) that have been written and is passing data through those filters before returning data to the browser.<https://code.tutsplus.com/articles/the-beginners-guide-to-wordpress-actions-and-filters--wp-27373>

## Actions vs Filters

##### Actions

`Actions are events in the Wordpress page lifecycle (WPPLC), that indicate something has happened` - and actions are certain points during the WPPLC in which you can introduce your own functionality.

So you could listen for when certain things occur, such as:
 
* e.g. certain resources have loaded
* certain facilities are available
* some things yet to load

... and then make something happen as a result. 

[A guide to in-built Wordpress actions and the order they fire](http://codex.wordpress.org/Plugin_API/Action_Reference). 

[The beginner tutorial](<https://code.tutsplus.com/articles/the-beginners-guide-to-wordpress-actions-and-filters--wp-27373>) talked about using the `pre_get_posts` hook for instance, as opposed to the `init` hook, if you wanted to so something just before getting the posts.

##### Filters

Filters also happen during the WPPLC. They are all about manipulating data retrieval.

>Filters are functions that WordPress passes data through during certain points of the page lifecycle. They are primarily responsible for intercepting, managing and returning data before rendering it to the browser, or saving data from the browser to the database. <https://code.tutsplus.com/articles/the-beginners-guide-to-wordpress-actions-and-filters--wp-27373>

Example given was if a user requested a post, whilst standard WPPLC is to query database and return that post, we might have a filter that takes action on that data (before being returned to the browser), such as appending a sentance about the author at the end of the content. To do this, you'd register a custom function  with a filter that will append that sentance.

List of in-built WordPress filters - <http://codex.wordpress.org/Plugin_API/Filter_Reference>

### When to use which hook

>Use actions when you want to add something to the existing page such as stylesheets, JavaScript dependencies, or send an email when an event has happened

>Use filters when you want to manipulate data coming out of the database prior to going to the browser, or coming from the browser prior to going into the database.