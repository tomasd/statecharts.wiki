# Re-frame problems - Reinitialization

Let's have a create form dialog displaying this form:

![Create user form](problems/create_user.png)

By clicking on "Create" button, `[:create-user name]` event is triggered and user can be redirected to 
user detail page.

But by clicking on "Create and add another" user basically stays on the same page and we need to clear the form.

## Solution 1: Local state

Let`s put form state into local component state. 

```clojure
(defn create-user-form []
  (let [state (reagent/atom {:name ""})]
    (fn []
      [:form
       [:input {:type      :text
                :value     (:name @state)
                :on-change #(swap! state assoc :name (-> % .-target .-value))}]
       
       [:button {:on-click #(re-frame/dispatch [:create-user (:name @state)])}
        "Create"]
       
       [:button {:on-click #(do (re-frame/dispatch [:create-user (:name @state)])
                                (reset! state {:name ""}))}
        "Create and add another"]])))
```

User clicks on "Create and add another", `create-user` is triggered.

But what if `create-user` fails on validation or error in AJAX call? We have already cleared the data. And there's 
no access to local component state from event handler. 

It's rather hard to come up with simple solution using local component state.

## Solution 2: Re-frame db

Problem is much easier if we put form state into re-frame db:

```clojure
(re-frame/reg-event-db
  :create-user
  (fn [db [_ name create-another?]]
    {:http-xhrio {...
                  :on-success (if create-another?
                                [:create-user/reset-form]
                                [:goto-user-detail])}}))
(defn create-user-form []
  (let [state (re-frame/subscribe [:create-user-form])]
    [:form
     [:input {:type      :text
              :value     (:name @state)
              :on-change #(re-frame/dispatch [:create-user/set-name (-> % .-target .-value)])}]

     [:button {:on-click #(re-frame/dispatch [:create-user (:name @state) false])}
      "Create"]

     [:button {:on-click #(do (re-frame/dispatch [:create-user (:name @state) true])
                              (reset! state {:name ""}))}
      "Create and add another"]]))
```

Then there's a place where we can clear the form in event handler and component reflects the change.

There are still problems as already stated on [[Initialization]] and [[Cleanup]] pages.
 
## Solution 3: Statecharts

As statecharts have explicit enter/exit hooks it's easy to reset the form when it needs to be reset:

![Statecharts reinitialization](problems/create_user_sc.png)

`Create user` state defines `enter` hook which will reset the form in re-frame db and `exit` hook which will remove form values from
the db. 