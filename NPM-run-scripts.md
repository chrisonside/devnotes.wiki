Rather than using Gulp or Grunt task runners to automate tasks, you can use npm run scripts instead.

Npm scripts are pretty use­ful because they let you group together and run log­i­cally related com­mands. e.g. lin­ters, mini­fiers etc.

<http://blog.npmjs.org/post/118810260230/building-a-simple-command-line-tool-with-npm>

So rather than running all of our dev tasks in Gulp, we are doing them directly in `package.json`, with no need for Gulp. 

We are defining strings in package.json which will be run in the command line when we invoke the script. 

So it's bash syntax that we're using (to define what will be run in the command line when we invoke those scripts)

If you have npm modules installed as dependencies or dev dependencies, their commands are available to you. 

And your various strings in your package.json file can be referenced by each other too.