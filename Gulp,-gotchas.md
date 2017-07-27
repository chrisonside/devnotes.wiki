When you specify the scripts you want e.g. 

	var scriptFiles = ['web/js/vendor/*.js', 'web/js/main.js', 'web/js/modules/**/*.js', '!web/js/vendor/html5shiv.min.js', '!web/js/build/*.js'];


As soon as you use wildcards, then the scripts are concatenated in alphabetical order, which can screw you code.

The real trick is to write modular javascript that doesn't depend on other modules, and so can be in any order. 

But one way around it is to (rather than use wildcards) specify the actual names of the individual files in the `var scriptFiles = [] array` - then Gulp should respect the order that you list the files in.

## Other notes

##### import gulpLoadPlugins from 'gulp-load-plugins';
Look into this - can be used to speed things up

##### import childProcess from 'child_process';
Need to use this if you’re using Jekyll and Gulp

##### import gSequence from 'gulp-sequence';
If you run the following:
gulp.task('cache-bust', ['cache-bust-rename-js', 'cache-bust-rename-css'], function() {…
So the ‘cache-bust’ file has two dependencies (in the array) - the array tasks are run first, and they are run in parallel to each other. Then the cache-bust task is run. 

But if you want tasks to run in sequence instead, then you’d use this gulp-sequence plugin. 
E.g. `gulp.task('deploy', $.sequence('build:prod',['cache-bust', 'generate-service-worker'], 'minify-html') )`
it will run: build:prod —> then cache-bust generate-service-worker (in parallel) —> then minify.html
i.e. it’s from left to right with `sequence`

 