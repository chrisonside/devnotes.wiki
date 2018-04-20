###Nov 16 notes on content hub template


Can use gulp or NPM. NPM might take longer as have to configure it all. Gulp is now working - just use the command `sudo killall fseventsd` to kill all tasks before running Gulp.

If I use NPM scripts, I'll have to revisit the sourcemap stuff as that's not currently working. It might be that the source map stuff has to come after the uglify calls. 

####Design pattern

Writing this in standalone modules. 
Using commonJS
And browersify to bundle it all together
Easier to write it in jQuery on this occasion

I'll need `browserify shim`, as I'm using various JS libraries that aren't compatible with commonJS. This shim will transform them into commonJS.

The alternative is to download versions of these libraries that have commonJS modules, such as NPM jQuery (like Hanna did for PWA). But then not all of the libraries I wanted to use have commonJS module versions, so it's easier (for me and other devs looking at my code) if I have one approach (one browserify shim config file that's our point of truth). 

Update - I'm using Webpack instead of Browserify

####JS libraries to use on this one

jQuery
lazySizes
Flikity (for the gallery overlay)
HTML5 Shiv
Masonry
EventEmitter2

####EventEmitter

<https://github.com/asyncly/EventEmitter2>

So you just include the library, and then in JS modules where you want to listen for events, you require the eventEmitter.

This plugin allows you to listen for events in multiple modules at the same time for instance. So you could have an event fired on the article page when the user scrolls to a certain point, and then have your Analytics js module and Images js module both listening for that event. It keeps your modules decoupled and clean. 

<http://softwareengineering.stackexchange.com/questions/230180/event-driven-programming>


#####Videos

Hanna has already written switch code between Vimeo and youTube, in the previous content hub project. Use this. 

####Contentful

I'll be using both PHP and JS to speak to Contentful. 

* PHP to render pages (e.g. home page or article page)
* JS for lazy loading the article teasers as you scroll on the home page. 

So on the article pages for instance, it'll be purely be loading the article itself, plus at the bottom of the page we'll have a next article button featuring an image, link and title.

####PWA

Read up on this in the PWA project. But we can use sw precache, which generates the service worker for you. 

* We can cache the CSS, JS, and a few important images on the home page - this will speed up the perceived load time loads when they return to the page. 
* Also you can provide an offline page for fallback - in this templates case, something simple like a holding page talking about the site and then a JS code snippet to try the connection again every 5 minutes.
* Also we'll add a manifest JSON near the end of the project to set up theme colours, home page icons, entry points to the app etc. 

####Critical CSS and aysnc/lazy loading the other CSS

Helps a lot with perceived load time. Nic set up his critical CSS manually rather than using any tool for it. 

So use following code, which says that: 

* If there's no cookie set to say that the full CSS has already been cached previously by this user's browser..
* Then give them the critical CSS only
* And then asynchronously go and fetch the other CSS (allowing the rest of the document to load in the meantime)
* Once the non-critical CSS has loaded, it get's inserted and a cookie dropped to say that the browser has that CSS file
* Next time the user visits that page, they won't need to go through that process, as we'll see the cookie and just serve the full CSS page straight away.

N.b. I should also look at lazy loading in the fonts too - whilst this will cause a font flash, it won't block the page load waiting for the fonts to show up. Fonts can take a long time - people abandon your site due to speed, not due to font flashes. 


```{% block stylesheets %}

			{#
				If cookie is set and if stylesheet is in browser cache, load it the traditional way
			#}

			{% if app.request.cookies.has('fullCSS') %}

				<link rel="stylesheet" href="/css/main.css">

			{% else %}

			{# Inline /css/critical.css #}
			<link rel="stylesheet" href="../../web/css/critical.css" inline >
			<link rel="preload" href="/css/main.css" as="style" onload="this.rel='stylesheet'">
			<script id="loadcss">
			function onloadCSS(e,t){function n(){!a&&t&&(a=!0,t.call(e))}var a;e.addEventListener&&e.addEventListener("load",n),e.attachEvent&&e.attachEvent("onload",n),"isApplicationInstalled"in navigator&&"onloadcssdefined"in e&&e.onloadcssdefined(n)}!function(e){if(e.loadCSS){var t=loadCSS.relpreload={};if(t.support=function(){try{return e.document.createElement("link").relList.supports("preload")}catch(t){return!1}},t.poly=function(){for(var t=e.document.getElementsByTagName("link"),n=0;n<t.length;n++){var a=t[n];"preload"===a.rel&&"style"===a.getAttribute("as")&&(e.loadCSS(a.href,a),a.rel=null)}},!t.support()){t.poly();var n=e.setInterval(t.poly,300);e.addEventListener&&e.addEventListener("load",function(){e.clearInterval(n)}),e.attachEvent&&e.attachEvent("onload",function(){e.clearInterval(n)})}}}(this),function(e){"use strict";var t=function(t,n,a){function o(e){return d.body?e():void setTimeout(function(){o(e)})}function r(){i.addEventListener&&i.removeEventListener("load",r),i.media=a||"all"}var l,d=e.document,i=d.createElement("link");if(n)l=n;else{var s=(d.body||d.getElementsByTagName("head")[0]).childNodes;l=s[s.length-1]}var c=d.styleSheets;i.rel="stylesheet",i.href=t,i.media="only x",o(function(){l.parentNode.insertBefore(i,n?l:l.nextSibling)});var f=function(e){for(var t=i.href,n=c.length;n--;)if(c[n].href===t)return e();setTimeout(function(){f(e)})};return i.addEventListener&&i.addEventListener("load",r),i.onloadcssdefined=f,f(r),i};"undefined"!=typeof exports?exports.loadCSS=t:e.loadCSS=t}("undefined"!=typeof global?global:this);
				var stylesheet = loadCSS( "/css/main.css" );
				onloadCSS( stylesheet, function() {
    				var expires = new Date(+new Date + (7 * 24 * 60 * 60 * 1000)).toUTCString();
            		document.cookie = 'fullCSS=true; expires=' + expires;
				});
			</script>
			<noscript>
				<link rel="stylesheet" href="/css/main.css">
			</noscript>

			{% endif %}
			<link href="https://fonts.googleapis.com/css?family=Playfair+Display:400,700|Roboto" rel="stylesheet">

		{% endblock %} ```
		
		
###Other notes... 

####No tags, just categories

####Home page
- Load in first 6 articles or so 
- Infinite scroll and then ajax in the next batch
- If they click filter, wipe out everything you’ve got in the ajax container section and then you have to ajax in more from that category
- If they click on a story, go to a new page
- How can we infinite scroll efficiently? And how will people share the URL (with the filters in there?)
- We will have to have a sticky footer with privacy and cookies notification too (in case they don’t reach the bottom of the page
- Issue with infinite scroll is if you click onto an article and then back to home, you have lost your place and start again in the infinite scroll. Basecamp have come up with a solution for this though. 


####Article page
- Everything stays the same, just aesthetic changes. No current carousel on the fly where the DOM is massive and slow to load. Just prev and next buttons that take you to new pages. 
- Hanna has created in PWA a src set snippet
- Put a card in the article as opposed to a 100% width image or video. We contained it onto a card on the Cetaphil (at 960px), but 1200px would be fine.


####Coding stuff
- If I fork the existing content hub project there is some stuff I can use. However I probably want to use browserify (its currently written with the module pattern). 
- I could use the CMS/API solution Nic mentioned
- I could apply some basic PWA stuff like the pre-cache
- I could also apply the critical CSS technique

 









