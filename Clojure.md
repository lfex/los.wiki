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
(defun area
  ((`#(triangle #(base ,b) #(height ,h)))
    (* b h (/ 1 2)))
  ((`#(rectangle #(length ,l) #(width ,w)))
    (* l w)))

> (area #(triangle #(base 2) #(height 4)))
4.0
> (area #(rectangle #(length 2) #(width 4)))
8
```

The criticism of the Clojure form of this (from the Cookbook) is that the function closely ties the dispatch functionality with the individual implementation of a shape's area. This is perhaps a bit less true of LFE: the pattern matching on function heads separates the code into distinct, non-mixed parts of the function; they share no function scope.

If you want to separate dispatch from implementation, you can use the Clojure ``defmulti`` and ``defmethod`` macros:

```clojure
(defmulti area
  :type)

(defmethod area :rectangle [shape]
  (* (:length shape) (:width shape)))

(defmethod area :circle [shape]
  (* (. Math PI) (:radius shape) (:radius shape)))

=> (area {:type :rectangle :length 2 :width 4})
8
=> (area {:type :circle :radius 1})
3.141592653589793
```

There are no such macros in LFE, but as stated above, the problem almost doesn't exist in LFE. If we wanted to separate these out into distinct bits of code, we could do this:

```lisp
(defun area
  ((`#(circle #(radius ,r)))
    (circ-area r))
  ((`#(rectangle #(length ,l) #(width ,w)))
    (rect-area l w)))

(defun circ-area (r)
  (* (math:pi) r r))

(defun rect-area (l w)
  (* l w))

> (area #(rectangle #(length 2) #(width 4)))
8
> (area #(circle #(radius 1)))
3.141592653589793
```

This may seem like a bit of pedantic code juggling, but it does separate dispatch from implementation (if not from data).

The Clojure Cookbook then goes on to pose the problem scenario of needed to new geometric functions. For instance, what would we do if we needed to add a ``perimeter`` function? There'd be more work spread across different parts of the code (this criticism is also applicable to the LFE version).

Clojure solves this with *protocols* and *records*:

```clojure
(defprotocol Shape
  (area [s])
  (perimeter [s]))

(defrecord Rectangle [length width]
  Shape
  (area [this] (* length width))
  (perimeter [this] (+ (* 2 length) (* 2 width))))

=> (->Rectangle 2 4)
#user.Rectangle{: length 2, :width 4}
=> (area (->Rectangle 2 4))
8
```

This is, in fact, *somewhat* similar to what LFE offers in its Erlang record implementation: you define a record with ``defrecord`` which then not only creates a data structure but also a series of functions which are used to work with the record.

What this accomplishes in Clojure is the following:
 * a contract or interface (the protocol)
 * a set of related implementations grouped together (the record)

Here's what we'd need in LFE to duplicate the functionality of Clojure code above:
 * an interface macro (does it need to have the full weight of an LFE record? iow, does it need to generate the suite of getter/setter functions?)
 * a macro for grouping