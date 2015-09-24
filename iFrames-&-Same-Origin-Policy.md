#iFrames & Same Origin Policy

An iframe is a 'hole' in your page that displays another web page inside of it. The contents of the iframe is not in any shape or form part of your parent page.

For security reasons, you can't access the DOM of an iframe if the iframe is from a different domain to the parent (and where you have no control over that iframe's domain) - otherwise there's a huge security risk as you could just manipulate other peoples' content to say what you wanted it to say. 

<http://stackoverflow.com/a/6495816>

However, if the file in the iFrame is from the same domain as the parent, then it is possible to access the DOM of the document in the iframe from the parent. 

Also, there is a technique to interact with cross-domain iframes if you have control over both domains, whereby you can pass messages between the parent and iframe. So you'd write code in the parent which sends out the message, and you'd code the iframe content to listen out for those messages and do things accordingly). This technique is mentioned here <http://www.quora.com/Is-it-possible-to-manipulate-the-DOM-in-iframe-also-how-to-communicate-with-iframe> and outlined in more detail here <http://stackoverflow.com/a/25098153>

This cross-domain iframe interaction is only possible if you have control over both domains. We discussed it as a potential for display ads that might get served on our Time Inc sites. However, this would be pretty complex, as it'd involve the web dev teams of those sites sanctioning (and potentially themselves inserting) code on their site that would post messages for our iframe to listen out for. Ed thinks there might be a DoubleClick solution that allows you to run code on the host - we'd have to look into that in more detail if we push ahead with this ad idea (where a dog inside the iframe looks in a particular direction depending on where the user's mouse is on the overall parent page). 

#Additional notes on iframes

Don't worry about class names in your DOM clashing with class names in an iFrame you're including in your page - as the iFrame has a separate DOM, it's impossible for the class names to clash. 