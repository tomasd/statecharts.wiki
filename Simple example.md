# Example usage

Imports:
```clojure
(require [re-frame.core :as re-frame]
         [statecharts.re-frame :as re-frame-sc]
         [statecharts.core :as sc])
         
 (defn assoc-page [page]
   (re-frame-sc/ctx-assoc-db-in [:page] page))
   
(defn farg=? [expected-page]
 (fn [ctx [_ page]]
   (= page expected-page)))


```

## Anonymous pages
Define anonymous pages. 
```clojure
(def anonymous-pages
  {:type        :xor
   :init        :login-screen
   :states      {:login-screen {:enter [(assoc-page :page/login-screen)]}}
   :transitions [{:event :login}]})
```

There is only 1 anonymous page in this state: `login-screen`. This is also initial state. Uppon enter into this state, `:page/login-screen` is assoced into re-frame database.

## Authenticated pages
```clojure
(def authenticated-pages
  {:type        :xor
   :init        :index
   :states      {:dashboard  {:enter [(assoc-page :page/dashboard)]}
                 :users-list {:enter [(assoc-page :page/users-list)]}}
   :transitions [{:event  :logout
                  :target (path/parent 2 [:anonymous])}
                 {:event     :goto-page
                  :condition (farg=? :dashboard)
                  :target    :dashboard}
                 {:event     :show-users
                  :condition (farg=? :users-list)
                  :target    :users-list}]})
```
This state machine is of type `:xor`. `:xor` defines that machine is in one of the specified states. There exists also type `:and`, where machine is in all defined substates. This is useful for orthogonal machines like websocket connection and current page.

There are 2 authenticated pages defined in this state machine:
* Dashboard
* Users list

Each page sets correct value into the database uppon enter. You can use this value for showing current page view in re-frame. 

There are also 2 events registered for authenticated pages:
* `logout`
* `goto-page`

`goto-page` is defined multiple times, each time with different condition. In these example we are checking 1st argument of the re-frame event (e.g. `:condition (farg=? :users-list)`).

You can define transition's target as:
* keyword - direct substate e.g. `:dashboard`
* vector - absolute path to state, starting from root state e.g. `[:authenticated :dashboard]`
* `statecharts.path/child` - relative path to state, starting from this state e.g. `(path/child [:dashboard])`
* `statecharts.path/parent` - like child but starting from parent state e.g. `(path/parent [:dashboard])` 

## Top level states
```clojure
(re-frame/reg-event-fx
  :load-user-data
  (fn [_ _]
    ; check current user with current cookies
    (ajax/post "/get-user"
               (fn [data]
                 (if (some? data)
                   (re-frame/dispatch [:login-successful data])
                   (re-frame/dispatch [:login-failed]))))))
```
Register `re-frame` handler checking for current user data. User is for instance in cookes and ajax call will return current user.

```clojure
(def statechart
  (sc/make {:type   :xor
            :init   :undefined
            :states {:undefined     {:enter       [(fn [ctx]
                                                     ; make ajax call, by calling :load-user-data event-fx handler
                                                     ; on success dispatch re-frame event :login-successful
                                                     ; on failure dispatch re-frame event :login-failed
                                                     (re-frame-sc/dispatch ctx [:load-user-data]))]
                                     :transitions [{:event   :login-successful
                                                    :execute [(fn [ctx [_ user]]
                                                                (re-frame-sc/assoc-db-in [:user] user))]
                                                    :target  (path/parent [:authenticated])}
                                                   {:event  :login-failed
                                                    :target (path/parent [:anonymous])}]}
                     :anonymous     anonymous-pages
                     :authenticated authenticated-pages}}))
```
This is top level statechart. It should be processed with `statecharts.core/make`, which will do some basic processing like indexing and so...

This example is `:xor` machine with 3 substates:
* `:undefined` - initial state fires `:load-user-data`. This state is not used after `:login-successful`/`:login/failed` events. These events are processed and assoc values into db.
* `:anonymous` - for anonymous user
* `:authenticated` - for authenticated user

## Re-frame initializaion
```clojure
                  
(re-frame/reg-event-fx
  :initialize-db
  (fn [_ _]
    (-> {:db                    db/default-db}
        (re-frame-sc/initialize statechart))))
```

`statecharts.re-frame/initialize` will register all transitions as `re-frame` event handlers.


## Example react application
```clojure
(re-frame/reg-sub
  :current-page
  (fn [db _]
    (:page db)))

(defn application []
  (case @(re-frame/subscribe [:current-page])
    :page/login-screen
    [login-screen]

    :page/dashboard
    [dashboard]

    :page/users-list
    [users-list]))
```

Statecharts will adjust/cleanup database correctly. In rect/reagent we need just to display DB.
