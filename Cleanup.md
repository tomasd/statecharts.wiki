# Re-frame problems - Cleanup

Sometimes we need to cleanup resources during navigation on the page. We may need to
reset the DB model, persist something into local storage, send unsubscription through 
websocket etc...

We can use several  techniques in reframe, but none is perfect.

## Solution 1: Lifecycle method

Trigger cleanup event in componentWillUnomunt/componentDidUpdate. Again as stated in [[Initialization]] there are 
problems with compositions and sometimes we need to create artificial components just to have lifecycle method called
in the right time.

## Solution 2: Middleware

Middleware solution was straightforward for [[Initialization]], because we have exact entry events defined.

This is not the case for cleanup. For cleanup we need to attach cleanup middleware to all other event handlers,
possibly the ones which does not exist yet.

Solution can be 