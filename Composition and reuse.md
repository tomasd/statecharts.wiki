# Re-frame problems - Composition and reuse

One of the problems I did have with reframe was how to compose things with event handlers. Event handlers has rather 
flat structure and each one is dealing with specific part of the re-frame DB. I was missing the bigger picture just 
looking at event handlers. Statecharts seems to be composable. You can reuse statechart patterns by creating and 
parameterizing them with functions.

Let's look at some patterns which may be useful:

## Page

Single page applications usually consists of several different screens. Only 1 screen is displayed at the same time. 
Screen have a unique URL so by reloading the page user sees the same page again.

Page pattern is compound state with state for each screen. It has transition for each screen. 

We can start with this example consisting of 3 pages:

![Page pattern](problems/patterns_page.png)

```clojure
(require '[statecharts.re-frame :as scr])

{:type        :xor
 
 ; initial state will be considered by URL, event is 
 ; triggered within load-page-from-url 
 ; e.g. (scr/dispatch [:goto-page :home-page])
 :init        :decide-by-url       
 :states      {:decide-by-url {:enter [(load-page-from-url)]} 
               :home-page     {:enter [(scr/ctx-assoc-db-in [:current-page] :home-page)]}
               :users-page    {:enter [(scr/ctx-assoc-db-in [:current-page] :users-page)]}
               :settings-page {:enter [(scr/ctx-assoc-db-in [:current-page] :settings-page)]}}
 
 :transitions [{:event     :goto-page
                :condition (fn [ctx [_ page]]
                             (= page :home-page))
                :target    :home-page}
               {:event     :goto-page
                :condition (fn [ctx [_ page]]
                             (= page :users-page))
                :target    :users-page}
               {:event     :goto-page
                :condition (fn [ctx [_ page]]
                             (= page :settings-page))
                :target    :settings-page}]}
```

But we can easily parameterize it and possibly reuse in different places:
```clojure
; factory function for statechart
(defn pages [{:keys [load-page-from-url
                     pages
                     event]
              :or   {event :goto-page}}]
  {:type        :xor
   :init        :decide-by-url
   :states      (reduce-kv
                  (fn [states page-id page]
                    (let [page (update page :enter (fnil conj [])
                                       (scr/ctx-assoc-db-in [:current-page] page-id))]
                      (assoc pages page-id page)))
                  {:decide-by-url {:enter [(load-page-from-url)]}}
                  pages)
   :transitions (->> pages
                     (mapv (fn [[page-id page]]
                             {:event     event
                              :condition (fn [ctx [_ page]]
                                           (= page page-id))
                              :target    page-id})))})

; instance with 3 pages
(pages {:pages {:home-page {...}
                :users-page {...}
                :settings-page {...}}})
```
## Detail

Detail pattern displays data about some entity. On entering the state data is loaded by AJAX call, on leave they are 
cleaned-up:

![Detail pattern](problems/patterns_detail.png)

```clojure
{:type   :xor
 :exit   [(scr/ctx-dissoc-db-in [:user-page])]
 :init   :loading
 :states {:loading {:enter       [(fn [ctx [_ user-id]]
                                    (scr/fx ctx :load-user-fx {:user-id (scr/get-in-db [:user-page :params :user-id])
                                                               :success [:user-loaded]}))]
                    :transitions [{:event   :user-loaded
                                   :execute [(fn [ctx [_ user]]
                                               (scr/assoc-db-in ctx [:user-page :data] user))]
                                   :target  :loaded}]}
          :loaded  {}}}
```

At first `loading` state is entered. This will trigger AJAX call through `:load-user-fx`. On success `[:user-loaded]` 
event is triggered which will transition into `:loaded` state.

## List

List pattern manages dataset. Dataset is paged (or you can use infinite scroll) and filtered. It can be combined with 
detail pattern.

![List pattern](problems/patterns_list.png)


```clojure
{:type   :xor
 :init   :reset-filter
 :states {:reset-filter {:enter       [(scr/ctx-assoc-db-in [:users-page :filter] {:query  {:name ""}
                                                                                   :offset 0
                                                                                   :limit  10})]
                         :transitions [{:target :loading-data}]}
          :loading-data {:enter       [(fn [ctx _]
                                         (let [{:keys [query offset limit]} (scr/get-db-in ctx [:users-page :filter])]
                                           (scr/fx ctx :load-users {:query   query
                                                                    :offset  offset
                                                                    :limit   limit
                                                                    :success [:data-loaded-success]})))]
                         :transitions [{:event   :data-loaded-success
                                        :execute [(fn [ctx [_ users]]
                                                    (scr/assoc-db-in ctx [:users-page :data] users))]
                                        :target  :data-loaded}]}
          :data-loaded  {:transitions [{:event   :next-page
                                        :execute [(scr/ctx-update-db-in [:users-page :filter :offset] + 10)]
                                        :target  :loading-data}
                                       {:event   :prev-page
                                        :execute [(scr/ctx-update-db-in [:users-page :filter :offset] - 10)]
                                        :target  :loading-data}
                                       {:event  :reload-page
                                        :target :loading-data}]}}}
```

At first `reset-filter` state is entered. It will setup the filter (query, offset and limit) and then transition 
implicitly into `loading-data`. 

`loading-data` triggers fx `:load-users` which on success triggers event which will transition state into `:data-loaded`
state.

Finally in `data-loaded` state statechart will react to `next-page`, `prev-page` and `reload-page` events.

## Form

Forms are everywhere in the application so reuse will boost your productivity.

Form factory function call can look like this:
```clojure
(form
  {:path      [:create-user-form]
   :validator {:name [st/required]
               :year [st/required st/number]}
   :reset     (constantly {:name ""
                           :year "2018"})
   :on-submit (fn [ctx form-value errors]
                (let [{:keys [name year]} form-value]
                  (scr/fx ctx :submit-user {:name name
                                            :year year})))})
```

Here we have defined validator (in this case [struct](http://funcool.github.io/struct/latest/)), form reset function 
and submit handler. We have also `path` parameter which we can use for routing events to the correct instance of the 
form statechart.

```clojure
(defn form [{:keys [path validator reset on-submit]}]
  (let [form-path  path
        value-path (conj form-path :value)
        errors-path     (conj form-path :errors)
        ]
    (-> {:enter       [(fn [ctx event]
                         (scr/assoc-db-in ctx value-path (reset ctx event)))]
         :exit        [(scr/ctx-dissoc-db-in form-path)]
         :transitions (-> [{:event     :form/set-value
                            :condition (fn [ctx [_ path]]
                                         (= path form-path))
                            :execute   [(fn [ctx [_ _ field-path value]]
                                          (let [ctx        (scr/assoc-db-in ctx (into value-path field-path) value)
                                                form-value (scr/get-db-in ctx value-path)
                                                [errors _] (st/validate form-value validator)]
                                            (-> ctx
                                                (scr/assoc-db-in errors-path errors))))]}
                           {:event     :form/submit
                            :condition (fn [ctx [_ path]]
                                         (= path form-path))
                            :execute   [(fn [ctx _]
                                          (on-submit ctx (scr/get-db-in ctx value-path)))]}])})))
```

For simplicity there's only `:form/set-value` event for changing form, but it's easily extensible for different actions.
`:form/set-value` changes form value and validates it. Both values are then written to appropriate paths.

If user submits form with `:form/submit` `on-submit` handler can be called with current form value and errors to decide 
what to do next.

It's also useful to have subscriptions for the form:

```clojure
(re-frame/reg-sub
  :form/field-value
  (fn [db [_ form-path field-path]]
    (get-in db (-> form-path
                   (conj :value)
                   field-path))))

(re-frame/reg-sub
  :form/field-errors
  (fn [db [_ form-path field-path]]
    (get-in db (-> form-path
                   (conj :errors)
                   field-path))))
```

This is simple but powerful pattern which can be reused all over the application.