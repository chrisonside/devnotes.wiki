When you specify the scripts you want e.g. 

	var scriptFiles = ['web/js/vendor/*.js', 'web/js/main.js', 'web/js/modules/**/*.js', '!web/js/vendor/html5shiv.min.js', '!web/js/build/*.js'];


As soon as you use wildcards, then the scripts are concatenated in alphabetical order, which can screw you code.

The real trick is to write modular javascript that doesn't depend on other modules, and so can be in any order. 

But one way around it is to (rather than use wildcards) specify the actual names of the individual files in the `var scriptFiles = [] array` - then Gulp should respect the order that you list the files in.