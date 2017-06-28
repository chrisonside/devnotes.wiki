#### Excluding internal traffic

To exclude traffic from inside our network, you can either:

* Add a filter via the admin panel, as per the thatchers set up
* Or you can do so from within the site's statistics page itself, where you create a segment that excludes traffic from our network

Both of these filtered methods should exclude our network traffic when it comes to events as well as page views. 

When it comes to events, I'm not sure if the filter works in real time GA statistics, or whether you can only exclude traffic when viewing in the retrospective statistics (where sometimes you'll have to wait for a little time anyway before it has enough info on events etc. to actually show you any stats)

#### Goals

When it comes to adding goals, e.g. how many people make it through to the thanks page for instance, you do this via the admin panel, as per the thatchers project

We used one of the goal templates (newsletter sign ups I think) rather than doing a custom one from scratch. Even though the name of the goal template didn't match precisely with our actual goal, it worked fine.. 

#### Testing in GA

Rather than testing click events heavily in GA, it's best to use the Chrome GA debugger plugin, and you can see from that if the events etc. are getting fired. 

It was worth checking in the GA dashboard for the email share button events though, as a message was only being displayed for a split second in the console for that one. Upon checking the GA dashboard it showed those events were clicking through just fine.

#### How the share buttons worked in Thatchers & registered in GA

Rather than including any fancy widgets (e.g. with a share count), I just used Twitter intent and Facebook sharer hrefs and a mailto link for email, with custom social svg icons.

Then in my js I had a module which initialised those icons, which meant putting click handlers on them to then open a share modal (if twitter or Facebook button had been clicked) and to fire an event off to GA. 


