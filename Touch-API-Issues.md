#Touch API/Issues

Taken from great article - <http://www.stucox.com/blog/you-cant-detect-a-touchscreen/>

##`The browser environment is a sandbox`

I.e. your app's code can only interact with things that the browser wants us to (to stop malicious apps/websites causing damage). 

`This means that the only information about the system you can get is what the browser exposes to you, in the form of HTML, CSS and JavaScript APIs.` 

`To determine if a system supports a certain feature, we can a) see if a certain API is present, or b) see if it actually does the right thing.`

`Historically, two browser features have been used for "touchscreen detection": media queries and touch APIs. But these are far from foolproof.`

###1). Device Width Media Queries

But device width media queries are super unreliable for detecting touch screens. The thinking goes that mobiles have small screens and mobiles have touchscreens, so small equals touch. But this is completely wrong, as you now get massive tablets with touch screen, touchscreen desktops and laptops, also desktops where you can detach the large touch screen etc. Plus millions of old school mobiles that don't have touch screens. `Unfortunately, sites applying the mantra "If it’s a small screen, it’s touch; if it’s a big screen, it’s mouse-driven" are now everywhere, leaving tablet and hybrid users with a rubbish experience.`

###2). Touch APIs (as used by Modernizr, and others)

Here, if the browser supports touch events in the W3 Touch Events API Spec - `The Touch Events specification defines a set of low-level events that represent one or more points of contact with a touch-sensitive surface, and changes of those points with respect to the surface and any DOM elements displayed upon it (e.g. for touch screens) or associated with it (e.g. for drawing tablets without displays).` - then the argument is that it is a touchscreen device. 

However as Stu Cox' article points out, `the problem is, no one ever said that a non-touch device can't implement touch APIs, or at least have the event handlers in the DOM`. Chrome 24 (and some versions of Blackberry OS) had these touch APIs always on, but as it broke loads of sites where divs had already used detects like `var hasTouch = 'ontouchstart' in window;`, Chrome updated it so that it'd `only enable touch APIs if a touch capable input device is detected on start-up`.

####Other issues
Mobile device browsers have access to the actual devices via the device's operating system - however, these O/S have their own APIs which communicate with the browser to let the browser know what devices are connected. Whilst fairly reliable, you can get the occasional setting or service on a device which skews the info passed onto the browser. And if the browser can't tell for sure what device is connected, our app/website can't either. 

IE10 offered Pointer Events API on touch devices instead of the Touch Events spec, so would return false on the ontouchstart test. And Safari and Opera hadn't implemented either touch API in their desktop browsers either. `Without dedicated touch APIs, browsers just emulate mouse events... so there are loads of devices kicking about with touchscreens which you simply can't detect using this kind of detection.`

Also with detachable screens (so hybrids), a touchscreen could be connected to an otherwise non-touch laptop. `Browsers can't just add and remove APIs while an app is running – that would cause chaos – so following a change in the set of connected devices, this kind of feature detect could start to fail.`

###Test for features by seeing if the APIs actually do what they're meant to (not great)

With this method, the touchstart event only gets fired if a touch-capable device interacts with the browser. However, this requires interaction before you know the outcome, if no interaction occurs you don't know that there isn't a touchscreen, also quite a few browsers don't support the Touch Events API. 

Not a good solution. 

#`If you're trying to detect a touchscreen, you are making dangerous assumptions`

Also, you should implement mouse/keyboard interactions and touch events side by side. So even if you want to set up swipe gestures for a gallery for instance, make sure it also supports mouse and keyboard interactions. People with accessibility issues will often connect keyboards and pointing sticks to touch devices - `Users with sight impairments often connect keyboards and pointing sticks to their smartphones, and a lot of devices support both mouse and touch simultaneously`

#Hover states

Touchscreens can't convey hover states. 

Neither can keyboards. 

So avoid relying on them, other that for simple aesthetic effects. 

#Overall

Given the risks of accurate results from detection methods for touch screens:  

##When considering layout: 

* assume everyone has a touchscreen. Mouse users can use large UI controls way more easily than a touch screen user can interact with tiny ones. The same goes for hover states - remember that a huge number of people won't have a hover state. 

##When considering events and interactions:

* assume anyone might have a touchscreen. So `implement keyboard, mouse and touch interactions alongside each other, ensuring none block each other`.