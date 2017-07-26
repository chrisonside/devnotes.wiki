##### Which AJAX method?

Nic doesn’t use Vanilla AJAX calls as the code is so verbose. And if you’re supporting <= IE8 you have to use a fallback.

jQuery is good for supporting old school browsers, although jQuery 3 (check if it was this version) doesn’t support IE8 anymore.

If Nic is doing something simple then he will often just use a shorthand AJAX method ($.get, $.post, $.getJSON, .load()). He’ll only use $.ajax if he’s doing something more complex, like passing parameters or extra stuff.

##### Error messages in AJAX:
N always echos out an error message to the user. And he would sometimes console.log (even in production) the AJAX error for other developers. Note that some tools like new relic intercept error messages for their dashboards.

##### Unfetch and using polyfills
But his number one choice currently is fetch.api (with a polyfill called unfetch).  He just cuts and pastes the ‘unfetch’ polyfill into the top of his code - this polyfill code will always be loaded in but ignored by modern browsers that don’t need it, whilst the older browsers will read that code and it’ll mean your subsequent fetch code is understood. Unfetch is a small snippet of code, meaning no huge download for the user.

Another good thing about fetch.api is that it supports promises - it is possible to promisify other AJAX methods like $.GET, $.POST etc. but you have to write these promises manually as well as polyfilling those promises. With fetch, you also need to polyfill promises but you do this at build time using a compiler like Babel. 

With polyfills, you can load them in conditionally - it depends on things like how big the polyfill code snippet is though - if it’s tiny then no need to faff about with conditional loading, just put it in the code.

Another option when it comes to polyfills is polyfills as a service. The FT’s service for instance <https://polyfill.io/v2/docs/>:

>Polyfill.io reads the User-Agent header of each request and returns polyfills that are suitable for the requesting browser. Tailor the response based on the features you're using in your app…`.

The downside of this FT approach though is that you have to always put a request into the FT server first.

Also when considering polyfills, it depends on how heavily you are using the thing that needs polyfilling - if you heavily use promises for instance, it makes sense to use a polyfill. But if you only use one promise in your code and you’re also using jQuery in your project, just use jquery’s deferred method and then no polyfill is required.

Nic says that if he’s using jQuery he doesn’t really use promises. He uses jQuery on websites but not in web apps, as in web apps he uses redux or react and jQuery seems unnecessary.