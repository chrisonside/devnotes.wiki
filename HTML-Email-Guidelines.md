*I picked these guidelines up after reading articles on how to code robust html emails. As with anything there are different ways to approach things, but I've found these have worked for me so far.* 


## LAYOUT

### Use tables to layout your email:

I often stack tables on top of each other for the various sections of the email. (e.g. one table for the header, then another table underneath this for the intro, then another table for the smaller news stories etc).

### Avoid floats:
Some older email clients ignore floats. 

If you want to float text next to an image, separate text from the image by `putting them in separate <td> cells`.

### Generally avoid padding and margin CSS properties:

Whilst I set 'padding:0; margin:0;' on the `<body>` tag, I don't use margin or padding anywhere else due to patchy support (e.g. MS Outlook 2007/2010 doesn't support padding in paragraphs).

### Set cellpadding to zero on tables

Some versions of Outlook don't render cellpadding consistently, so set `cellpadding="0"`.   

    

##GENERAL

### I keep all my CSS styles inline:
Some email clients strip out the `<style>` tag in the head section.  
**So I put all my styles inline.** E.g.  
		
		<div style="font-family: arial, sans-serif; font-weight: normal; font-size:16px; line-height: 22px; color: #666666; text-align: center;">Text goes here</div>


The only CSS styles I put within the `<style>` tags of the `<head>` section, are when I'm coding a responsive email, as the `<style>` section can be picked up by smartphones, and so you can use `media queries`.



## PARAGRAPHS VS DIVS

I always use `<div>` tags over `<p>` tags: 

Some older email clients have pre-set rules for how they render `<p>` tags. So `<div>` tags give you more control over how things look. 

So rather than a `<p>` tag, I'll have something like: 
	
		<div style="font-family: arial, sans-serif; font-weight: normal; font-size: 16px; line-height: 22px; color: #666666; text-align: left;">Your paragraph text goes in here</div>

	


## KICKING OFF THE BODY SECTION...

I start the body section of my emails as follows (this particular example would create a 600px wide email that'd be centered in the viewing pane of the email client): 
	

		<body style="border:none; padding:0; margin:0; -webkit-text-size-adjust:none; -ms-text-size-adjust:100%;">
		<table width="100%" border="0" cellspacing="0"cellpadding="0" 	bgcolor="#ffffff">
		<tr><td align="center"><!-- this td centers the email within the viewport -->
		<table width="600" border="0" cellspacing="0" cellpadding="0" bgcolor="#ffffff" style="border: 1px solid #eaeaea;"><!-- This table sets the width of the email -->



## ALIGNING TEXT

I find that some versions of Outlook will then centre text as a default - to avoid this, I declare in the `<td>` and `<div>` tags how I want the text for that section aligned. E.g:   

		<td align="left"><div style="font-family: arial, sans-serif; font-size: 16px; text-align: left;">My text will definitely be aligned to the left now</div></td>

### Vertically Aligning Text:

I'm also a fan of using valign (which vertically aligns content), to make sure all content is sitting where I want it: E.g. `<td valign="top">`



## GUTTERS

### Horizontal Gutters: 
(e.g. to keep text away from the side of the page)

I set a `<td>` with a specific width, and `often include a transparent gif` to force the `<td>` to stay that width. Otherwise on cluttered emails you can find content spilling into your gutter. 

		<td width="30"><img src="http://f.chtah.com/i/22/1577006489/30x30new.gif" style="display: block; border: none; outline: none;" border="0" width="30" height="30" alt=""></td>




### Vertical Gutters:
For vertical gutters, you don't need to be quite so detailed or include transparent spacer gifs.
	

		<div style="height: 20px;">&nbsp;</div><!-- the &nbsp; stops the empty div from collapsing in on itself -->


You can insert gutters which spread across whole rows too:  

		<tr><td height="20"><div style="height: 20px;">&nbsp;</div></td></tr>

Avoid using `<br>` tags for spacing out your email. Some email clients render `<br>` tags larger than other email clients do. By using something like `<div style="height: 10px;">&nbsp;</div>`, you can control more accurately how tall your breaks are.

### To provide a gutter between images and text:
You can insert an extra `<td>` between them (that has a set width). 

Or another trick is to add say 20px of space (in the colour of your email background) to the edge of your image when saving it in Photoshop (saving you having to create an additional gutter `<td>` cell). 


## IMAGES

I usually use the same code pattern for images: 

		<img src="exampleimage1.jpg" style="display: block; border: none; outline: none;" border="0" width="327" height="59" alt="David Cameron">

(unless you want the image to be display: inline)

n.b. If you have an `<img>` tag followed by a closing `</td>` tag, make sure they are on the same line in your code, otherwise some email clients insert an annoying white space underneath your image: 


## OTHER

### Colouring links:
To avoid Googlemail turning your links blue, stick in an extra span tag repeating your colour choice: 
	
			<a href="http://www.bbc.co.uk" style="text-decoration: underline; color: #817c78;"><span style="color: #817c78;">click here</span></a>

### Don't use shorthand:
Older email clients don't compute shorthand. So for example use #ffffff rather than #fff.

### Web safe fonts (always provide a fallback):
The fonts that are 100% email safe are sparse – so if you do use less common fonts, test your email in lots of email clients. And always provide a fallback! 
E.g. if the font in question is a sans-serif, put this in there as a safeguard:
`<div style="font-family: 'Helvetica Neue', arial, sans-serif;">` etc…




## FINALLY – TEST YOUR EMAIL IN ALL THE MAJOR EMAIL CLIENTS.
