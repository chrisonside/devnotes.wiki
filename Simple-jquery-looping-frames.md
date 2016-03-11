    var counter = 0;
    var frames = $('.frame');
    var numberFrames = (frames.length - 1);

     // Wait for five seconds, then start frame rotations
    setTimeout(function(){
       rotateFrames();
    }, 5000);

    function rotateFrames() {

        // If we are on the last frame
        if(counter == numberFrames) {
            // Fade out current frame
            $(frames[counter]).fadeOut(200, function() {
                // Fade frame one back in
                $(frames[0]).fadeIn(200, function() {
                    setTimeout(function(){
                        // Start counter from scratch again.
                        counter = 0;
                        rotateFrames();
                    }, 5000);
                });

            });
        }

        // If we are not on the last frame...
        $(frames[counter]).fadeOut(200, function() {
            $(this).next().fadeIn(200, function() {
                // After fade in and out, wait five secs then go again
                setTimeout(function(){
                    counter++;
                    rotateFrames();
                }, 5000);
            });
        });

    }