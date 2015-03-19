From the Clojure Cookbook:

### Building Functions with Polymorphic Behavior

Using ``condp`` in Clojure:

```clojure
(defn area [shape]
  (condp = (:type shape)
    :triangle (* (:base shape) (:height shape) (/ 1 2))
    :rectangle (* (:length shape) (:width shape))))

=> (area {:type :triangle :base 2 :height 4})
4N
=> (area {:type :rectangle :length 2 :width 4})
8
```

How would we do this in LFE?

```lisp

```