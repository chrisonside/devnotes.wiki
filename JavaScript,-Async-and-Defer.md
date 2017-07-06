Sometimes you find that scripts are called with both keywords `async defer`.

The defer attribute may be specified even if the async attribute is specified, to cause legacy Web browsers that only support defer (and not async) to fall back to the defer behaviour instead of the synchronous blocking behaviour that is the default.

Whatever the order of keywords, when defer and async are both specified, async overrides defer - so modern browsers will chose async.