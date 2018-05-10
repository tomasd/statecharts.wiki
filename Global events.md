# Re-frame problems - Global handlers

Re-frame event register is global and flat. All registered events are accessible in all possible screens and application
states. It's hard to tell when event can be triggered by only seeying event handler's code.

## Partial Solution 1: Modules

Let's use clojure(script) modules to group functionality instead of having all handlers in one ```events.cljs``` module. 
The problem is not solved, but by having much smaller modules, you can easier reason about them.

![Split global handlers](problems/split_module.png)

You can still trigger any event in any application state.

## Solution 2: Statecharts

Move event handlers as transitions into statecharts. Application can be only in one distinct defined state. This state can consist
of several hierarchical or parallel substates.

![Public and private pages](problems/public_private_pages.png)

In statechart above, you can see that application consists of 2 parallel states (application is in the same time in both states):

* `User status`
* `Current page`

`User status` is initialized into `Check status in DB`. This is a transient state. It only checks the user in DB and triggers either 
`User logged in` or `User logged out` events. 

`Current page` is intitializaed into `Public pages` which is internally initialized into `Home page`. `Public pages` are 
available for anonymous users, `Private pages` for authenticated users.


After user status is checked in DB, login/logout events are triggered. For instance `User logged in` transitions user status
into `Authenticated user` and current page into `Private pages`.

As you can see in each step, exact events are defined, and only these events are processed. Invalid events can be either
ignored or asserted for no existence (e.g. alert can be displayed for the user...).