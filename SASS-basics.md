#SASS

##Partials
* Used to modularise/compartmentalise code - makes it much easier to maintain code that way. 
* The underscore at the start of your partial name tells SASS that it's a partial and so should not be generated into a CSS file. 
* SASS partials are called with the `@import directive`. 
	
		_partial.scss
	 	//then
	 	@import 'partial

##Mixins
* A mixin lets you make groups of CSS declarations that you want to reuse throughout your site 
* Useful for DRY
* Use to insert CSS properties and rules
* You can pass in values to make your mixin more flexible. 
* A good use of a mixin is for vendor prefixes:
	
		@mixin border-radius($radius){
			-webkit-border-radius:$radius;
			-moz-border-radius: $radius;
			-ms-border-radius: $radius;
			border-radius: $radius;
		}
	
		.box{
			@include border-radius(10px);
		}
	
##Extend
Share CSS properties between selectors. This helps keep your SASS very DRY. 

	.message{
		border: 1px solid black;
		padding: 10px;
		color: #333;
	}

	.success{
		@extend .message;
		border-color: green;
	}

	.error{
		@extend .message;
		border-color: red;
	}

What is effectively happening is: 

	.message, .success, .error{
		border: 1px solid black;
		padding: 10px;
		color: #333;
	}
	
	.success{
		border-color: green;
	}
	
	.error{
		border-color: red;
	}
	
##Placeholder Selectors
* Introduced in SASS 3.2
* Introduced to make @extend generate more efficient output
* It's more efficient as placeholders won't show up in the generated CSS - only the selectors that extend them will be included in the CSS output. 
* This is particularly helpful if the only purpose of something is that it is there to extend (i.e. we will never use the thing itself in our markup) 

		%icon {
  			transition: background-color ease .2s;
  			margin: 0 .5em;
		}

		.error-icon {
  			@extend %icon;
  			/* error specific styles... */
		}

		.info-icon {
  			@extend %icon;
  			/* info specific styles... */
		}
	
This will generate the following CSS: 

	.error-icon, 
	.info-icon {
			transition: background-color ease .2s;
  			margin: 0 .5em;
	}
	
	.error-icon {
  		/* error specific styles... */
	}

	.info-icon {
  		/* info specific styles... */
	}
	
It's more efficient than a simple @extend, as the placeholder doesn't appear in the compiled CSS. 

##Extend vs Include
* @extend is generally better in terms of CSS output as you share CSS properties from one selector to another. 
* @include duplicates properties, which is inefficient. 
* One limitation with @extend that applies to placeholder selectors is that it doesn't work between rules in different media blocks.
	
A useful tool to see how CSS is compiled from your SASS is <http://sassmeister.com/>

Also these notes are based on: 
<http://sass-lang.com/guide>  
<http://thesassway.com/intermediate/understanding-placeholder-selectors>