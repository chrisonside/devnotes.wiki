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




