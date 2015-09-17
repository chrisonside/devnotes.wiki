#Notes on DoubleClick ads
`All our ads go through DoubleClick Studio, whether responsive or non-responsive.` We then push the ads to:   

* DFP (Emma and Ad Ops) if it's a standard ad, with non-dynamic content and where you set specific ad dimensions.
* Or to DFA (the agency Acceleration) if it's a funky ad, like a responsive ad or a dynamic ad.

#####Note on responsive ads
We haven't released any responsive ads yet - this is currently just a proof of concept. There are a couple of '-dev-' ads in the ad repo which I can look at, but these are simply proof of concept responsive ad builds, which are still in progress. 

From John: 

	Hi Guys,

	One last thing.

	If we have to do any responsive ads there are a few examples in the ad repo under 'dev-' branches. 
	
	Also, when sending the unit across to Acceleration for them to traffic through DFA we need to ask them to set the Survery URL as the following:
	https://s0.2mdn.net/ads/richmedia/studio/appengine/508bcd5b-e31c-4402-b41a-d5298b58be45_responsive_ad.js

#####Note on dynamic ads
* These are usually requested by Gareth. 
* There's a presentation here <https://digital-github.bfb1.services.ipcdigital.co.uk/pages/creative-media-digital/ad-dynamic-data/> on dynamic ads, and the pros and cons. 
* Also if I search on 'dynamic' ads in the ad repo, you can see examples of these Dynamic ads. 
* There's also a repo with a couple of notes here <https://digital-github.bfb1.services.ipcdigital.co.uk/creative-media-digital/ad-dynamic-data> - the main helpful tool though is John's presentation.
* The dynamic ads are still created in DoubleClick studio, but they are pushed to Acceleration. 
* Gareth knows about the process so any questions ask him. 

####Adding templates to DoubleClick for Publishers (DFP)
* We very occasionally add a template to DFP for Emma's team to use. For instance the mobile trptych banner, a template that John created. 
* This template can then be populated by Emma or the traffic team
* [Here are more detailed notes on creating DFP templates](#dfp-template-notes) 

####N.b. Celtra
* These are ads that Amrit and Erlen create, for mobile devices. 
* Our designers create ads and pass the script tags to Emma



#Creating Ads

* Git pull to grab the latest branches from the ad repo

* Create a branch to work on your ad - e.g. ad-brandname-mpu-11/15

* If you're working on a new module/updating a module in dev, you'd name your branch differently to if you were working on an ad - e.g. dev-update-transitions

* The modules which John has set up can be placed into any of the ad formats (MPU, billboard etc).

* Whilst we push our branches to the ad repo, we never pull request or merge our changes. We just want our branch to be in the repo as a reference for later work. 

####index.html

* So you'd paste the html markup for each module required (from the ad read me), into your web/index.html file for this ad.

* You'd also call in require.js, jquery etc using script tags. 

* You might also have to add pixel trackers into the index.html file too (might have to make them // rather than http). 

* We have a loading section and a content section, both with their own section id's in the mark-up.

* The loading content should only be `40kb` (so don't upload a huge image into the loading section).


#####Exits
* Rather than having anchors in your index.html, you have exits. A DoubleClick exit is a click-through area in an ad. 
* Every rich media creative requires at least one exit. 
* It's best to add exits to the child files (i.e. the content section) only - the parent file is often only seen briefly as the page loads, and we want our exit to be on the page the user interacts with.
* The value you insert into the data-exit attribute value (e.g. `data-exit="exit"`) has to be the same name as that given to the enabler exit in the web/js/main.js file:

		var exits = new Exits({
			exit: function(){ Enabler.exit('Exit', ""); }
    	});

* You style with the exit class, and js-exit is the javascript hook. 
* The data-attribute for an exit can be called whatever you'd like. You might for instance have an exit on a P&G logo, so call it 'exit-pandg'.

####DoubleClick Enabler

We call the enabler.js in our index.html: 

	<script src="//s0.2mdn.net/ads/studio/Enabler.js"></script>

The DoubleClick Enabler is the core library of DoubleClick studio - the brain of the creative. All Rich Media components and API calls must go though the Enabler. If you didn't have the Enabler, your ad couldn't handle more complex features like video and expand functionality, and it wouldn't have the tracking functionality for metrics like display time, number of impressions, interactive time etc. You include the Enabler script tag in your html head: 
	 
So we now have a singleton object in the global namespace called Enabler, which we can call methods on - e.g. as above, `Enabler.exit()` or `Enabler.isInitialised()`

Nothing in your ad should auto-execute until the Enabler has initialised - this ensures everything is properly loaded and Enabler methods can be accessed - you don't want the user interacting with your ad before this happens. So in our javascript, we use the Enabler.isInitialised() method which returns true or false - if true, make the call to start your function (e.g. start loading in your image assets, call tracking methods or other modules in, and/or start the animation - basically however you want your ad to work). If false (i.e. Enabler isn't initialised yet), you make a fallback call that listens for the Enabler's INIT event). 

	// If true, start function. If false, listen for INIT.
	window.onload = function() {
		if (Enabler.isInitialized()) {
      		enablerInitHandler();
      	} else {
      		Enabler.addEventListener(studio.events.StudioEvent;INIT, enablerInitHandler);
      	}
    }

#####Polite Loading 
The Polite Load module only loads in images when they are needed. You will have uploaded all the images you require into the web/img file. If you give the images (in your markup) a class of js-polite, then if they are children of the currently loading section, the polite loading module takes the data-polite data attribute of the images and inserts that into the previously empty src="". It ensures that the user only downloads images they want to see. 

All images in our ads are polite loading on the whole. 

So DoubleClick checks that tracking is ready, that the page is ready for the advert, and then loads in the content.
  

####Main.js (used to be known as app.js)
This is where you say which modules should be called by require.js - so you'd grab the initialisation code for the module you want to use, and insert and edit that in the main.js file.

So you might call the doubleclick module (that waits for the enabler to initialise, the parent page to load, and sets up the tracking). And then call the switcher module in for switching between the loading and content sections.

Also within the main.js file, we call the custom function (which we fill out in our custom.js file).

The code we write in main.js says which modules we need. Then require.js fetches all of those javaScript modules (it doesn't need Grunt yet to do this). Grunt.js only gets involved when you're ready to publish your code and so you want to concatenate everything into one file. DoubleClick likes to have one flattened file, and Grunt automates this. 

When it comes to Grunt, you can have this running all the time (as per SASS), or you can run it once at the end when ready to publish. 

#####require.js
Require.js uses the AMD (Asynchronous Module Definition) API for JavaScript modules. It allows us to just load the js modules that are required, rather than inefficiently calling 15 script tags for javascript modules that might not even be required. 

As per John's notes in <https://digital-github.bfb1.services.ipcdigital.co.uk/creative-media-digital/ad>, some of these javascript modules have dependencies (other modules that also need to be loaded) - require.js is clever enough to go and fetch these. 

So in the amplify module code for instance, you'd start off by declaring the dependencies (other js modules which amplify relies on): 
	
	define(['autorunner', 'helpers', 'switcher'])…
 
Likewise the switcher module depends on the transitions module, and so on. 


####custom.js file
The custom.js file starts out empty - this is where you add the custom javascript for your ad.

So define which modules you'll need:
	
	define(['switcher', 'autorunner'], function (Switcher, Autorunner) {

Then in the function Custom() you define your global variables (e.g. this.articleSwitcher =… rather than var articleSwitcher =…). 
	
	// We declare variables as per this.variablename, rather than by using the keyword var, as it makes the variables available to all the child prototypes of the Custom method.

After defining your global variables, you then declare your prototypes. E.g. 
	
	Custom.prototype.rotateArticle = function () {
		this.articleSwitcher.sections.next.show();
	};


#####Helpers
Anything that helps out but doesn't need it's own module.  

#####Pictela
There is a module containing all of the Pictela initialisations and listeners. You'd need to call in the Pictela js library in order to track in Pictela. Have a look at a Pictela project as you'd have to replace doubleclick mentions with Pictela in several places. 


#####Videos
* We need to upload MP4 and WebM types of video to our ads. 
 
* These should be up to 30 seconds each ideally - no longer than a minute. 10 Meg is the max. 

* We have a poster that disappears when the video is loaded. 

* We use Media Encoder to compress MP4 - Media Encoder is an app on our Mac. John has set up a preset on my Media Encoder for compressing my videos. I just drag my MP4 file into the Media Encoder pane - if it's successfully compressed to under 10Meg that's great - if not, speak to Nish. Media Encoder automatically replaces your video in Finder with the compressed version. 

* Then to create the WebM version, use the <https://cloudconvert.com/> website. You drag the now compressed MP4 (by Media Encoder) into Cloud Convert, and select WebM format, and it will spit out the WebM video ready to use.

* Whilst no asset can be over 10Meg (and videos are the only assets that come close), it's fine to upload two videos to your ad (so the WebM video plus the MP4 video) that are 10 Meg each. 

#####SASS/CSS
* The base styling CSS is largely already set up. **The only CSS we change per campaign is the content-section.css and the loading-section.css**. 

* In the content-section.scss we always set a generic background colour.

* There is a transition mixin set up in _helpers.scss

* John positions everything absolutely on the ads

##Module notes

#####Switcher
This uses IDs to switch between several pieces of content (sections). The first section is shown on load and the rest are hidden.  

When we paste the switcher code from the ad read.me into our custom.js, we declare it as this.articleSwitcher rather than var articleSwitcher = …

#####Panels
In index.html, we set a class of section-hidden on panels until we want them to show up. It's best to position the panels absolutely over each other and then show them when needed. 

In the example John showed me, he made all the images transparent pngs and all the images were the same size (which was the size of the ad) - then as different elements appeared in the ad, it was just a case of displaying that png. 

#####Autorunner
In the example above, the time between panels switching over was determined using the Autorunner module (whereby you create a simple JS interval and run a callback function).

Note - if you're just doing things once (e.g. one switch), it's fine to use a setTimeOut rather than pulling in a whole Autorunner module. This will be more efficient, code and kb wise. 

####z-index
Unelss you specify z-index, the order images appear in your mark-up determines what goes on top of each other.

####Tiny png
Use this to crush your png images before including them in the project

####Uploading to DFP/Pictela
Get advertiser name for DFP off Ad Ops - we pair this with our DoubleClick tag. 

####Checking it in
git push origin ad-brandname-adtype-0915

Note - if you're doing a campaign that has two types of ad (e.g. MPU and billboard), and where you might be using the some of the same assets, after checking in the first ad type, you can then just check out this branch again, and make edits for the next ad type

####Retina images
We'll sometimes use these if the ad is getting served onto tablets.




##The actual work flow for updating my first ad and uploading to DoubleClick

So after cloning the project into my personal dev: 

* git checkout -b ad-dove-mpu-0315
* sass --watch sass/main.scss:web/css/main.css --style compressed
* After making the required updates, the git status showed that git had two new untracked files of node_modules/ and web/dist/. We don't ever want to check those files into git, so we edited my global git ignore file:

	creidy@dcs-dev-web-02:/sites/personaldev/creidy/ad  (ad-dove-mpu-p2-0315)$ cd
	// To get me back to the root file
	creidy@dcs-dev-web-02:~ $ ls -la
	// To list everything, including the  hidden files
	
	I then vi into `.gitignore_global` and added node_modules/ and web/dist to the list, as well as .* - to ignore all the local . files that I would never want to commit to git.

* So after pushing my updated files to github, I then wanted to upload my work to DoubleClick. 

* First step is to put all my files into the distribution file - DC requires that all our files are in one folder. 

* To do this, I'll **need to run the grunt command…**

#####Grunt
So this involves keeping my dcs-dev tunnel open, but then also opening a new terminal window and ssh-ing into the buildslave box - the buildslave box has node.js installed on it, and node.js is used by grunt. 

So that's the box, but we also need grunt in the project. We have a grunt.js file in the ad repo for that, as well as a package.json file. The package.json tells npm which dependencies the project has (i.e. which packages it needs) and then the grunt.js file allows us to configure the tasks run by grunt that are possible once we have the necessary packages. 

So we already have a grunt.js and package.json file in the ad project -  all we needed to do now was tell the project on my machine that I wanted to use grunt. I did this by running the command `npm install` - if I was setting up a brand new project altogether, it would have been `npm init`, which would have taken me through the steps to create a package.json file and so on. 

Think of npm a bit like the royal mail. If a dev wanted to build a package that he wanted distributed to others, he would make that package available on npm (a free open source service). Other devs with npm running at their end can then access those packages. 

When we run npm install, npm will then look through our project for the package.json file, see the npm mentions (i.e. the dependencies required) and go and fetch them.  

Now I can run the grunt command and it will work, as I have all the necessary packages running in my project. 

##Working in the DoubleClick studio

* Use the TimeInc UK account
* We create new advertiser as and when required. We need to send an email to traffic (Lisa) asking for an association to be made for the new advertiser. 
* Then within each advertiser listing, there are campaigns and adverts
* The ads have a specific naming convention - e.g. p1v1.2 - phase = if it's the next phase of content updates. v = client updates (e.g. v2, after the client requested an amend). 2 = our team's updates, for if we spot something and make our own tweak, independent of the client asking. 

Whilst we normally would create a new ad, for speed, you can also press 'copy' on a similar advert. Say if you had two very similar adverts, one with slightly different images - you could just copy the DoubleClick creative, and then drag images from your dist folder in your project into the DoubleClick creative pane, thus overwriting the old images. 

We have to manually select which image to use as a backup image - as sometimes it won't automatically pick our backup.jpg, for instance where the backup.jpg is 2 pixels less wide than the ad (we often do this on purpose where there is a 1px border around the ad). 
 
You can also check how the ad looks in the preview pane. You should send the preview link to the PM.

Also the 'show details' tab is cool as you can check tracking and that buttons work. Also check the exits tab - this should confirm there is an exit when you click on an exit point, but it's traffic who actually fill in the exit URL.

We then publish from our end, and email Emma to let her know the advertiser name, also that we've pushed the ad to her and the creative name. Emma then sets it up and publishes from her end too - if there is an 1x1 impression tracker supplied by the client, Emma adds it via DFP. 

####More detailed DoubleClick instructions

* 'New creative' (from files)
* Make sure advertiser and campaign name are correct, then fill in your creative name
* Format is usually either In-page or Expanding (for when you hover on an ad and it expands)
* Enter the ad size - fine to create a new size if it isn't listed
* My dist file will be ready to upload by then (make sure you empty the previous project before running grunt on buildslave to generate the new dist files)
* index.html will be selected as the primary file, but you'll need to select backup.jpg as the backup
* Also in your index file you'll need to make sure that all paths (to click trackers, or fonts) start with // rather than http - else you'll get warnings from doubleclick. If you do get warnings, make the amend, then rerun your grunt command and redrag the updated files into doubleclick. 
* For now (John was coming up with a fix), we also needed to take out non-required stuff in our doubleclick.js file (e.g. related to expanding functionality), as this was throwing up errors - otherwise DC was looking for expanding functionality elsewhere in our project, and flagging errors when it wasn't finding any). 
* In the preview, if you hit show details, you can see the exits and other details on your ad. You can test the exit works by clicking your exit on the preview ad. You can click to expand the preview viewing pane too. 
* Before publishing, you want to send a preview link to the client. At the top of the page, click on the advertiser name, then the campaign preview link. Then select the ad that you want from the drop-down, and it will update the URL (after iA) with that particular ad. Then send this link to the client.  
* When I check my branch into our github repo, I should check in everything except the dist folder - I've added dist into my global git ignore file, so this shouldn't be an issue. 
* Once the client has approved the ads, select them in DoubleClick, and click on `Approve and Submit in the QA options`. The ad's status will change to trafficked, and the ads will show up in Emma's corresponding advertiser entry in their DoubleClick. 
* I then send a basecamp message to traffic saying that the ads have been pushed to traffic and stating the creative name(s). 


##Making changes to ads
If you're making big changes to an ad, duplicate the whole ad (so that you've got a fresh ad to work on in DoubleClick).

If you're making small changes to an ad, it's fine to click into the ad, overwrite a file, and then update the ad name within that ad preview pane. So this wouldn't create a new ad in your list of ads, rather just update the existing one. Note that this ad's status would then go from 'trafficked' to 'in development' - don't worry about affecting the live adverts, they won't be affected just yet. You'd then need to click to approve and submit again, and let traffic know.

Each time we click on ads to submit and approve them, the ads are packaged up in a little ball and sent over to traffic. Traffic can then pick ads out of that ball and update their systems. But as we are sending a fresh ball over each time, we don't need to worry about our making changes at our end affecting the ads on the live site (until we've pushed them to Emma so that she can get them live).


##Videos in ads
As per the Clarins cascade, we upload videos to Doubleclick studio, not brightcove, and allow the video to be played on the native player that the user's device/browser has. When you upload videos to DC studio, DC gives it quite a complex url, which can make your mark-up tricky. So if we wanted three videos in our ad, the way around it is to declare three sources at the top of your html: 

	<source id="src-5" src="vid/makeover-5.mp4" type='video/mp4' />
    <source id="src-10" src="vid/makeover-10.mp4" type='video/mp4' />
    <source id="src-15" src="vid/makeover-15.mp4" type='video/mp4' />

Then in the video section of your mark-up, don't put a src value: 

	<video id="video1" class="video js-video" controls="controls" preload="auto" poster="img/poster.jpg">
        <source id="vid-src" src="" type='video/mp4' />
    </video>

Rather in the javascript, when a video is requested, JavaScript is used to go and grab the relevant source and inject it. 

There are all sorts of JavaScript analytics for videos which are set up in the Enabler, such as seeing when people click start, stop, get 25%, 50% through the video etc. 

##Adding custom jquery triggers
Noticed in the fifa project that John had set up a custom trigger, whereby certain code would run once the win trigger had run. This could be useful for future ads, and the technique is just as follows: 

	$('body').on('chris', function(){
			console.log('working');
		});

		$('body').trigger('chris');
		
You can call custom triggers whatever you like (you have to have the trigger after the trigger callback function. Otherwise it would trigger immediately and nothing would get run, as the callback function wouldn't have been defined yet).
  
    

#<a name="dfp-template-notes"></a>Creating a reusable template in DoubleClick for Publishers (DFP)

DFP is our ad serving platform, and we can create reusable templates in DFP if required (it's rare but does happen). If I need a login to DFP, it's best to ask Dean or Emma for a login. And Emma is the best person to ask when it comes to DFP stuff. 

So on the occasions where we have to create ad templates directly into DFP: 

* In DFP, everything is called an order. If you search on 'CMD Test' in DFP, you'll see the ad formats which we've created/tested.
* If you think of the DFP orders as equivalent to 'Advertisers' in DoubleClick Studio, and inside each order you have lots of line items (i.e. equivalent of 'Campaigns'), and inside that you have lots of creatives (equivalent of 'ads').
* So for example John created a template called `Mobile Tryptch Banner` that gets used sometimes.
* If you create a template from scratch, you'd set user options for when people use your template (such as which background colour they want etc). You can use the standard DFP placeholders in your html, such as `<a href="%%CLICK_URL_UNESC%%"…`
* You use inline styling in the template.
* You can also use raw javaScript, but you can't use jquery.
 

##Chat with Lee re: serving ads
When traffic set up the systems to serve ads we build, they will typically serve these same ads to desktops and to tablets together. So your ad (e.g. the Surf lightbox I built) should work fine when viewed on both large desktop, small desktop, and tablet dimensions without breaking. 

Traffic would also serve responsive ads separately to smaller devices - this could well be the same code you wrote for the desktop/tablets, but it of course needs to look great on mobile devices. 

##Chat with Emma re: ads

* The same adverts get served to desktop and tablets, no differentation is made. So make sure the ad scales well onto tablets. 
* When it comes to ads expanding, this is something I set up at my end, also when it falls back to an MPU, this is something I set up at my end (see Surf for example of this). 
* Mobile ads are only served to the mobile websites which we run (e.g. Now Magazine and a bunch of other magazines have separate desktop and mobile websites, rather than responsive websites!). So just make sure that mobile ads look good at all mobile-like screen sizes. 
* Emma is setting up a test page in Studio/DFP to check that we can serve Doubleclick Studio creatives to mobiles - if not, we might have to call Acceleration. 
* With the Surf mobile ad, it was just a takeover - so takes over the whole screen (targetted to each site visitor just once), but when they click the cross, it disappears, as opposed to falling back to an ad slot (as happened with the Surf desktop/tablet ad).
* Mobile ads - test on safari on IOS (iphone, itouch, ipad). Also Android devices (which use the Android browser, like Chrome, based on Webkit - or if they are Google android devices, they will use Chrome for Android).
* Emma wants me to set up a test page in DoubleClick studio which she can test with, to see if the mobile ad expands fine via DFP. 

#Video issues with browserstack & dev
* Firefox won't show videos in personal dev
* In Browserstack, IE9,10,11 won't show the video (IE9 = placeholder pic, IE10 = invalid source, IE11 = doesn't show anything). 
