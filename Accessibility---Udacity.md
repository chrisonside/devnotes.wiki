# Key areas to consider

#### Focus

Focus relates to building things so that they're accessible with a keyboard - helps people with motor impairments, and also ensures that your UI is in shape for the next topic.. 

#### Semantics

Where we make sure we are expressing our interface in a robust way that works with a range of assistive technology. 

#### Styling & visual design

Techniques to ensure the visual UI is as flexible and usable as possible. 


# Focus 

>Focus refers to the control on the computer screen that receives input from the keyboard & from the clipboard when you paste. Focus determines where keyboard events go in the page. 

Focus is critical to users who use the keyboard (or other type of discreet input devices) for everything. It also helps power users.

Web AIM WCAG 2.0 Checklist 2.1.1 states that all page functionality is available using the keyboard, unless it's something you couldn't normally do with a keyboard, like free hand drawing etc. 

##### Tab Order

Make sure your app has a logical tab order.

##### Implicitly focusable

Built in interative HTML elements like input, button and select are implicitly focusable. Which means: 

* They are automatically inserted in the tab order
* And have also have built-in keyboard event handling

But NOT all elements are focusable. The following are not focusable and not inserted automatically into the tab order. This is by design, as there is generally no need to focus something if a user can't interact with it or provide it some sort of input.

* Header
* Paragraph
* Image

##### Forms

So you should be able to tab through forms (shift + tab to go back) and use the space bar to tick/untick checkboxes. 

### DOM Order Matters

Be careful when making CSS changes that you don't skew the tab order and confuse users with a seemingly randomly jumping around tab order.

>1.3.2 Meaningful Sequence (WebAIM WCAG 2.0 Checklist) - the reading and navigation order (determined by code order) is logical and intuitive.

Easiest way to test if your mark up makes sense visually to someone tabbing through your site, is to just do a tab check on your site. 

The other thing that can help is to use correct tag names for landmark elements, as this helps screen readers hugely e.g. `<footer></footer>` as opposed to `<div class="footer"></div>`

### Using Tabindex

Because native elements are automatically inserted into the tab order, they can be very convenient to use. But there are instances when you want to modify the tab order - e.g. if you have something offscreen that you only want to be focusable once it appears (like a modal). Or if you have something which isn't natively focused, but which you want to be tabbable to. For these cases, use the `tabindex` attribute.

`tabindex can be applied to any HTML element`. 

	tabindex="-1" 
	// Not in the natural tab order. But it can be programmatically focused via javaScript by using the HTML element's focus() method. Especially useful for offscreen content that appears onscreen in response to a user event (e.g. like a pop up confirmation modal).


	document.querySelector('#modal').focus()

E.g. when the modal appears, you might want to select the target element and call its focus method, which will direct future keyboard events to it. 

	tabindex="0" 
	// In the natural tab order. Can be programmatically focused. 

E.g. if you had an element which wasn't naturally/implicitly focusable, like a regular div that being used to create a fancy dropdown. 

	<div id="dropdown" tabindex="0">Settings</div>
	
Usually the div would be ignored, but if you add tabindex="0" it would receive focus and future keyboard events would be directed to it.

	tabindex="5" 
	// Or anything over 0, is `anti-pattern`, will jump the element to the front of the tab order, regardless of where it is in the DOM. 
	
In terms of ordering, `tabindex="2"` will be directed to before `tabindex="5"`

**But it can lead to jumbled tab order and confuse screen readers. Considered anti-pattern. Best bet is to avoid tabindex numbers over zero, and if something needs to move upwards, do so in the DOM, not via tabindex!**

### When to add focus behaviour

* Whilst it's tempting for devs considering screen reader accessibility, to wonder if adding tabindex to seemingly important page elements (e.g. like headers) might help users, but this is counter productive. 
* Normally it's only helpful to add focus behaviour to interactive controls (e.g. buttons, tabs, dropdowns, or anything the user might provide input to)
* Screenreader users have different ways to explore non-interactive content, so don't worry about that.
* Basically, if you're about to add a tabindex, stop and think, 'is this something the user is going to interact with?'. If the answer is that is 'no', apart from a few caveats (below), don't use tabindex.
