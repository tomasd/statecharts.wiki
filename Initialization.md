# Re-frame problems - Initialization

Let's have a page screen, which can be accessed from other screens by these 2 events:

* `[:goto-page :my-page]`
* `[:filter-by-date '2010-01-01']`

This can be screen with list of users which can be either just displayed or filtered by date (links from other pages).

When page is accessed, URL (html history) should be edited to reflect current filter.

## Solution 1: React lifecycle

You can trigger initialization events from React lifecycle method componentDidMount.

TODO: Add pros/cons

## Solution 2: Middleware

Just put re-frame middleware into each event handler registration which will change URL according to the filter.

```clojure
(re-frame/reg-event-db :goto-page [change-url-from-user-filter] (fn [db _] 
	(reset-user-filter db)))
	
(re-frame/reg-event-db :filter-by-date [change-url-from-user-filter] (fn [db [_ date]] 
	(-> db
		(reset-user-filter)
		(assoc-in [:user-filter :date] date))))
```

This is clean solution unless, someone needs to 3rd event `:filter-by-user-role`:

```clojure
(re-frame/reg-event-db :filter-by-user-role (fn [db [_ user-role]] 
	(-> db
		(reset-user-filter)
		(assoc-in [:user-filter :role] user-role))))
```

As usual, programmer have forgotten to add middleware as this is event which changes screens. Fix is easy, but someone have
to take care of.

But what about the situation if user is already on the page and you just want to adjust the filter with date/user-role 
without resetting the filter? Some `if` here and there and problem is solved. But does it scale? Who knows...

## Solution 3: Statecharts

We can user initial transient state `Reset filter` for resetting the filter, if user enters the page with `goto-page` event.

![Page initialization with statecharts](problems/page_initialization.png)

If either `filter-by-date` or `filter-by-role` is triggered, then `Reset filter` state is skipped and `Loading` state 
is the first state entered. Initial state is not entered implicitly if other state is defined explicitly uppon entering 
the state.

As user is now in `Users page` state, events defined inside this state have precedence over events defined 
outside (they shadow them). We can use this shadowing for redefining the event behavior without reseting the filter.