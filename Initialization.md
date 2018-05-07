# Re-frame problems - Initialization

Let's have a page screen, which can be accessed from other screens by these 2 events:

* `[:goto-page :my-page]`
* `[:filter-by-date '2010-01-01']`

This can be screen with list of users which can be either just displayed or filtered by date (links from other pages).

When page is accessed, URL (html history) should be edited to reflect current filter.

## Solution 1: React lifecycle

You can trigger initialization events from React lifecycle methods componentDidMount/componentDidUpdate.

In React 16, you can use just one method getDerivedStateFromProps.

```clojure
(defn users-page []
    (reagent/create-class 
    {:component-did-mount 
    (fn []
      (re-frame/dispatch [:set-users-url]) )
     
     :component-did-update
     (fn []
        (re-frame/dispatch [:set-users-url]) )
            
     :reagent-render 
     ....
    }))
```

Looks ok, but we now users page is not pure React component, which has also some drawbacks. 

Let's have a hypotetical page with tabs on it, which adjusts url by appending end segment:

```clojure
(defn user-page []
    (reagent/create-class
    {:component-did-mount 
     (fn []
       (re-frame/dispatch [:set-user-url]) )
      
     :component-did-update
     (fn []
       (re-frame/dispatch [:set-user-url]) )
     :reagent-render
     (fn []
       [:div [first-name @(re-frame/subscribe [:current-user])]
         [:div "Current time" @(re-frame/subscribe [:current-time])]
         [user-detail-tabs]])}))
     
(defn tab [current-tab label] 
    (reagent/create-class
    {:component-did-mount 
     (fn [this]
       (re-frame/dispatch [:set-user-tab-url current-tab]))
     :reagent-render
      ...}))     
     
(defn user-detail-tabs []
    [:ul
      [:li [tab :detail "Detail"]
      [:li [tab :settings "Settings"]]]])
```

If user clicks on "Settings" tab, url is changed by event `[:set-user-tab-url :settings]`. 

But we can see also deref on `[:current-time]` subscription in `user-page`, which means `component-did-update`
will be called on `user-page`. 
That means URL will change back by event `[:set-user-url]`.

This is hypotetical case, but the lessons learned is that 
React components with side effects in lifecycle methods does not compose well.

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

We can use initial transient state `Reset filter` for resetting the filter, if user enters the `Users page` byt 
`[:goto-page :users-page]` event.

![Page initialization with statecharts](problems/page_initialization.png)

If either `filter-by-date` or `filter-by-role` is triggered, then `Reset filter` state is skipped and `Loading` state 
is the first state entered. Initial state (in this case `Reset filter`) is not entered implicitly if other state is 
defined explicitly as a target of the transition.

As user is now in `Users page` state, events defined inside this state have precedence over events defined 
outside (they shadow them). We can use this shadowing for redefining the event behavior without reseting the filter 
(e.g. `filter-by-date` from within `Users page` is used instead of the one from `Current page`).

As you can see `Loading` state has additional callback set for enter phase. Everytime `Loading` state is entered, 
`load users` procedure is called (in re-frame it's usually fx call). 