#'this' code examples

	function Custom() {

        // Declaring variables like this.variablename (rather than by using the keyword var) makes the variables available to all the child prototypes of the Custom method.
        this.mpu = $('.mpu-section');
        this.lightbox = $('.lightbox-section');
        this.poppedBubbles = 0;
        this.bg = $('.bubble-wrapper--bg');
        $('body').on('adExpandedFullscreen', this.showLightBox.bind(this));
        
        // I'm not declaring all the variables and listeners in this demo code, there were loads more in the actual code.
    }
	
	// Then the child prototype
	Custom.prototype.startBubbles = function(elem, time) {

        elem.animate({'top':'-2000px'},time, 'linear', (function(){
            this.resetBubbles(elem, time);
        }).bind(this));
    };
		
		// So in this example I needed to bind 'this' to my annonymous function - if I didn't, than rather than 'this' referring to the Custom function as hoped, it would refer to the invoking object, which is this case would have been .bubble-wrapper--bg (you can't tell that from this code, as there were a few functions that ran before we got to this startBubbles prototype).
		// So to bind 'this' to my annonymous function, to make it syntactically correct, I inserted a ( before the annonymous function, and then appended the bind after the annonymous function, but within the closing ). It's very common to use this technique to bind 'this' to an annoymous function.  
      
    };