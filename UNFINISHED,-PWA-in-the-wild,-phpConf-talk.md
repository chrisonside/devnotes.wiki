
Progressive Web apps in the wild
Rowan Merewood @rowan_m
Dev Advocate @ google

PWA as a term allows you as a user to raise your expectations for a good, modern web experience

PWA-ness -> user happiness

Baseline PWA - https://developers.google.com/web/progressive-web-apps/checklist
Site is served always and only over https
	curl -I http://stripe.com
	vs 
	curl -I https://stripe.com

	HSTS - HTTP Strict Transport Security. Tells the browsers to only interact with the domain over HTTPS. Mitigate MITM and protocol downgrade attacks
	https://hstspreload.org
	Chrome sees the HSTS and doesn’t do an external request, rather internally requests the HTTPS and then does the request. 

	$150m projected average cost of a data breach in 2020

Pages are responsive across all devices
	
Meta data provided for add to home screen
	Mobile.twitter & look at dev tools, Application->Manifest and you see the  manifest.json. 
	Criteria is name, short_name, start_url, icons (and if over https), Chrome will prompt the user automatically to add your page to their home screen!
	Additional manifest.json options = display, scope, orientation, theme_color, background_color
	#enable-imrpoved-a2hs - (doesn’t just add the home screen but also installs it as a web app I think…), which lead to a much more integrated experience in the Web app, e.g. Twitter links load in the web app. 
	Different browsers interpret the a2hs experience differently
	4 x higher interaction rate from Add to home screen - Alibaba google case study
	You can map the home screen start url to any path you want (e.g. bookings url)

The start url at least loads while offline
	Need to provide some kind of offline experience
	Service workers - JS that runs in the background on behalf of your site. 
	Allows for caching, push notifications, background sync
	Basically sitting as a proxy between your page
	Now if offline, the service worker returns the cached page and assets
	E.g. if the user was offline and clicked your home screen icon, you could show them a message saying you’re offline, but here’s some cached content.

Site works cross browser
	We will take advantage of the features your browser offers to enhance your experience. So progressive enhancement. 

Page transitions don’t feel like they block on the network
	When users interact with an element on the page, they should get IMMEDIATE feedback (like the loading circle on Facebook app) that something is happening. 
	Jakob Nielsen Response Times - the 3 important limits. 0.1second = instantaneous, 1 second response = show an indicator. 10 seconds and above = show progress (and a way to cancel out and get back)

Each page has a url (sounds simple)
	(single page apps aren’t great!)
	Pokedex.org does a single page app correctly
	Use history API
	Users should be able to paste modified url for single page app and get to correct part of page. 

Automate the baseline checks with lighthouse (chrome extension or npm and incorporate into gulp build)
Then run lighthouse reports to get a score out of 100.


Exemplary PWA - above & beyond
	Sites content indexed by Google
	Schema.org metadata provided where appropriate
	Social metadata is provided where appropriate
	Canonical URLs are provided 
	History API 
	Content doesn’t jump as page loads
	Pressing back from a detail page retains scroll position on previous list page (e.g. with infinite scroll)
	When tapped, inputs aren’t obscured by the on screen keyboard. 
	See google checklist for the rest. 
	Focus on things like first load and how it loads on 3g.
	developers.google case study for housing.com -> 30% faster page load time, 40% lower bounce rate, 38% more conversions. Also www.Flipkart.com - look at it in developer tools to see how it should all be done.
	Push notifications - be fair to the user, say how they’ll be used and not be overly aggressive. Chrome offers the app settings next to the notification so users can turn them off and banish your app. So use them sparingly. Weather.com does this really well.
	24% opt-in to notifications. 16% desktop, 27% mobile. 

m.airberlin.com did a great PWA. They did add to home screen at the optimum time (so that the page you added to home screen was your boarding pass). 


Other	
autocomplete=“” on inputs on forms. <input type=“text” autocomplete=“username” required />
Check out AMPbyexample page
The physical web - beacons
Read up on guardian 44% case study smart lock passwords 


What next?!
Web payments API
PRPL
Web Share API
Physical Web

