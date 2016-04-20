
Nail how videos are done 

Curent project:
Was going to use Vimeo API as wanted to play the video upon an event happening (when we scrolled to a certain point).
Using the Vimeo API meant calling the froogaloop js file in my view.yml - then in my video.js module, something along the lines of:  

	var video = (function() {

    	var el = $('.site-section--video');
    	var videoIframe = el.find('.video')[0];
    	var player = $f(videoIframe);
    	var isPlayerReady = false;
    	var videoPoster = el.find('.video__poster');
    	var videoDiv = el.find('.video__frame');
    	var isMuteHidden = true;

    	var setUpVimeoAPI = function() {
        	player.addEvent('ready', function() {
            	isPlayerReady = true;
            	player.addEvent('finish', onFinish);
       		});
    	}
    	
    	function playVideo() {
        	if(isPlayerReady) {
            	videoPoster.fadeOut(500);
            	videoDiv.fadeIn(500);
            	player.api('play');
        	}
    	}

    	function pauseVideo() {
        	if(isPlayerReady) {
            	player.api('pause');
            	videoPoster.fadeIn(500);
            	videoDiv.fadeOut(500);
        	}
    	}

	    function onFinish() {
        	// E.g. could reinstate placeholder pic
    	}

    	function init() {
        	setUpVimeoAPI();
        	setUpVideoButtons();
    	}

    	return {
        	init: init,
        	playVideoPublic: playVideo,
        	pauseVideoPublic: pauseVideo
    	};
    	    	
    	

However, Vimeo don't let you control the user's volume using their API, as they like the user to be able to set the volume level for their machine in general, and your video to play ball with that. 

So, in the code for Pandora, where we wanted to have the video autoplay once we'd scrolled to a certain point (which would have worked great with the API), we also wanted to start on automute, and then play the sound when the user clicked the mute button (which didn't tally with how you can use the API). 

So instead, I chose to grab the vimeo URL from the Vimeo settings for the video in question ('Access your video files' - the high def one, as per the quality used in the Michael Kors project that Ed did). Then, I can just start the video on muted, and then control the volume in my JS. And in terms of playing and pausing, I could just use the standard html video tag controls for playing and pausing. 

