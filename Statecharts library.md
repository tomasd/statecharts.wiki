# Statecharts library

## Statecharts context

Statecharts context is basically just wrapped re-frame effects map with following structure:
```clojure
{:fx {:db CURRENT_REFRAME_DB }}
```

`[:fx :db]` effect is always initialized witch current value from db (`cofx db`)

`:fx` is passed to re-frame for handling side effects.

## Handler
```clojure
(fn [ctx current-event] ctx)
```

Handler is function of 2 arguments. It can be used in state's `enter`/`exit` hooks and transitions `execute` hook. 

All hooks are always vectors of handles, so it's easy to add new processing handlers for instance for enriching state machines with decorator functions. 

## Transition event
```clojure
{:event :my-event
 :condition (fn [ctx current-event] boolean)
 :execute [handlers]
 :internal true/false
 :target PATH
}
```

All values are optional. Transition without `event` is called eventless and is always triggered as first.

`event` will match re-frame's event vector first element. 

Internal transition will not leave current state (default behavior) only just enters children states.

If `target` is not specified transition is basically kind of callback where `execute` handlers are executed for possible side-effects.

If `condition` function is specified this transition is executed only when true is returned from condition function. 
## State definition

### Simple state
```clojure
{:enter [handlers...]
 :exit [handlers...]
 :transitions [event definitions...]}
```

### Compound state
```clojure
{:type :xor
 :init INIT_STATE
 :states {INIT_STATE state
          :other-state state}
 :enter [handlers...]
 :exit [handlers...]
 :transitions [transition events definitions...]}
```

### Component state
```clojure
{:type :and
 :states {:state1 state
          :state2 state}
 :enter [handlers...]
 :exit [handlers...]
 :transitions [event definitions...]}
```

## API

### Initialization
`statecharts.core/make` - Convert clojure datastructures into statechart. Indexes states.

`statecharts.re-frame/initialize` - Initialize re-frame db with statecharts. Usage:
```clojure
(def statechart (sc/make {}))

(re-frame/reg-event-fx
  :initialize-db
  (fn [_ _]
    (-> {:db                    db/default-db}
        (re-frame-sc/initialize statechart))))
```


### Target path
`statecharts.path/this` - this

`statecharts.path/parent` - relative path from parent

`statecharts.path/child` - relative path from this

`statecharts.path/sibling` - shortcut for (sibling :other) = (parent [:other])


### Event processing
`statecharts.re-frame/dispatch` - Registers new event into re-frame fx inside `dispatch-n` effect.

`statecharts.re-frame/push-event` - Registers new event into statecharts internal queue. This event will be processed immediately within current re-frame handler.


### Re-frame db access
`statecharts.re-frame/db` - get current db from statecharts ctx.

`statecharts.re-frame/get-db-in` - get path from current db

`statecharts.re-frame/ctx-assoc-db-in` - create handler which will assoc value into db

`statecharts.re-frame/ctx-update-db-in` - create handler which will update value in db

`statecharts.re-frame/ctx-dissoc-db-in` - create handler which will dissoc value on path in db

`statecharts.re-frame/assoc-db-in` - assoc value into current db

`statecharts.re-frame/update-db-in` - update value in current db

`statecharts.re-frame/dissoc-db-in` - remove value on path from current db
