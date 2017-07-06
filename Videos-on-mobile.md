On the Cetaphil site we had a large video on the home page which would play automatically, almost like a background type video but more prominent. 

I didn’t want people on mobiles to be forced into a 1.5MB download automatically, so on mobile devices I wanted to pause the video and offer them a play/pause button. On desktop it’d just be autoplay as per usual. I wanted to add this code as we’ve done well to reduce the rest of the site’s weight, so would be a shame to force all mobile users (who might not be on wifi) to download a huge video upon page load!

Bearing in mind that iOS9 and below force fullscreen videos (even on a Chrome browser - it's all about the IOS version, not the browser, when it comes to videos):

* So on desktop, the video on Cetaphil now plays automatically inline
* But for >=iOS10 and also Android (Chrome and Firefox), we pause the video and give them our custom play button that allows them to play the video inline (so preventing a huge forced download). 
* And then for <iOS10 they get the default iOS play button instead, which would trigger full screen plays.

Apparently over 80% iOS users are now on iOS10, so pretty soon all the above stuff will be obsolete anyways. `Progressive enhancement :+1:`

Also worth noting that the Vimeo API seems to have issues with embedded videos on mobile (confirmed on their forum), so we used the plain old html video tag for Cetaphil.

Here's the primary JS function that handled things: 
 
	function pauseVideoOnMobile(iosVer) {
		
		/* This function is aimed at users on a mobile device running Android or iOS10+, 
		and is designed to give them the choice as to whether they download the playsinline video */
		
		if (window.matchMedia("(max-width: 767px)").matches) {
			if (!isNaN(iosVer) && iosVer < 10) {
				// If we are on <=IOS 9, playsinline will not work in either Safari or Chrome 		
				// So just let IOS show default playbutton to trigger video fullscreen
				return;
			} else {	
				/* For >=IOS10 and Android (both chrome & firefox), playsinline will work (as on desktop browsers).
				However we want to spare the user the video download on mobile unless they requested it */
				htmlVideo[0].pause();
				// Get buttons ready for action
				htmlPlay.addClass('iosGt10');
				htmlPause.addClass('iosGt10');
				htmlPause.fadeOut(50, function(){
					htmlPlay.fadeIn(100);
				});
				// Pause the video
				var videoPlaying = false;

				// Handle video controls and buttons appearing
				htmlPlay.on('click', function() {
					if(videoPlaying) {
						return;
					} else {
						htmlVideo[0].play();
						videoPlaying = true;
						htmlPlay.fadeOut(250, function(){
							htmlPause.fadeIn(250);
						});
					}
				});

				htmlPause.on('click', function() {
					if(!videoPlaying) {
						return;
					} else {
						htmlVideo[0].pause();
						videoPlaying = false;
						htmlPause.fadeOut(250, function(){
							htmlPlay.fadeIn(250);
						});
					}
				});
			}
		} else {
			/* If this function has been called due to a screen resize & we are 
			now on tablet width or above, just play the video */
			htmlVideo[0].play();
			videoPlaying = true;
			/* Note that the play and pause buttons are hidden via the SASS */
		}
	}