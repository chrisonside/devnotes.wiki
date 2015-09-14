#New Site Generator

It's fine to add the correct URL retrospectively (if the PM's don't know it when you start creating your site). It's just a case of remembering to update certain config files before pushing it live. Don't worry about having the wrong URL initially messing up the Jenkins builds - Jenkins doesn't use the URL.

When it comes to adding the info the new site generator asks for in the command line: 

	Site Name - sitename-goeshere
`DON'T put the ipc-sites bit before your sitename-goeshere` (so don't have ipc-sites-sitename-goeshere) - if you do, it'll mess things up as it'll try and call your jenkins build ipc-sites-ipc-sites-sitename-goeshere. 

If you do make the mistake above, carry on with setting the new project up, but enter your password incorrectly which will abort the jenkins job creation.  And then instead go and create the jenkins job manually: 

* Dashboard -> New Item -> State what you want your project to be called (e.g. ipc-sites-superdrug-herohunters-2015) -> Copy existing item (e.g. ipc-sites-michaelkors-jetset6)

* Then on the next screen you have to change several values (which otherwise relate to Michael Kors stuff - the various github repo mentions - remember to include .git at the end where required - so https://digital-github.bfb1.services.ipcdigital.co.uk/creative-media-digital/superdrug-hero-hunters-2015.git)

* Then click save

* Finally, you'd need to go back through your project to delete all the instances of ipc-sites-ipc-sites-sitename-goeshere