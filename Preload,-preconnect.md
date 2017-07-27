### Preload, Preconnect

As per the new foundry site, we are using: 

	<!-- Preemptively open up connections for external assets -->
	<link rel="preconnect" href="//fonts.googleapis.com">
	
	<link rel="preconnect" href="//fonts.gstatic.com" crossorigin>
	
	<!-- Fire off masthead download nice and early. -->
	
	<link rel="preload" href="/assets/bg_hero_mobile.jpg" as="image" media="(max-width: 400px)">
	
	<link rel="preload" href="/assets/thefoundry_bg_hero.jpg" as="image" media="(min-width: 401px)">
 
 
Preload is a new web standard to improve performance. It allows devs to define custom loading login. It's basically a way to tell a browser to start fetching a certain resource that we need early on in the page load. So rather than the page loading and then later on the bg image rendering, we can achieve a smoother perceived load time by asking to load the image as soon as possible (we can then use this in our CSS).
 
Reconnect - `By initiating early "preconnects", the browser can set up the necessary sockets ahead of time and eliminate the costly DNS, TCP, and TLS roundtrips from the critical path of the actual request.`<http://bit.ly/2gARUu6> - E.g if we know we are going to have to connect to a font service like google fonts
 
 
### Font face observer
<https://github.com/bramstein/fontfaceobserver>

This isn't a case of lazy loading fonts, but rather a case of stopping the font-load blocking the rendering of text on your site. 

Usually when you are using a google web font, no text will be rendered until the font has been fetched. 

So using this loader/monitor plugin means that it will go and fetch your font, but allow you to display text in the meantime. When it has the font a Promise is resolved, and a property is added to the browser's sessionStorage property:

	sessionStorage.fontsLoaded = true;
	
This is better than other approaches which required a cookie to be set on the browser, as those cookies would need to be white listed. 

The result of using fontObserver is that there will be a flash as the google font kicks in - however, perceived load time is increased a lot because text will appear in the meantime whilst the font is being fetched. 

### Defer Vs async

<http://www.growingwiththeweb.com/2014/02/async-vs-defer-attributes.html>

`<script defer>`

defer downloads the file during HTML parsing and will only execute it after the parser has completed. defer scripts are also guaranteed to execute in the order that they appear in the document.```

### Inline critical CSS & then lazy load the rest..

<https://www.giftofspeed.com/defer-loading-css/>

So to speed up PLT, inline your critical CSS, then once the page has rendered, you can add your non-critical CSS. 