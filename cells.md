### _Synopsis_
Speaking loosely, a _cell_ is a reactive property of a Matrix _model_. A model is a CLJ map with `meta` suitably provisioned to support MX reactive/dataflow behavior. Cells may optionally be expressed as functions of other cells.

A simple example involving just one model, where:
* `make` produces the model map;
* `cI` produces an "I"nput cell we will be able to alter imperatively;
* `cF` produces a "F"ormulaic cell; and
* `mget` and `mswap!` provide the expected functionality, integrated with the MX engine:

```clojure
(let [md (md/make
               :height 2 ;; meters
               :weight (cI 80) ;; kg
               :bmi (cF (/ (mget me :weight)
                          (Math/pow (mget me :height) 2)))
               :weight-status (cF (let [bmi (mget me :bmi)]
                                    (cond
                                      (< bmi 18.5) :underweight
                                      (<= 18.5 bmi 24.9) :healthy
                                      (<= 25.0 bmi 29.9) :overweight
                                      :else :obese))))]
      (is (= (mget md :bmi) 20.0))
      (is (= (mget md :weight-status) :healthy))
      (mswap! md :weight + 20)
      (is (= (mget md :bmi) 25.0))
      (is (= (mget md :weight-status) :overweight)))
```

n.b. Cycles in such dependencies are detected at run time and throw an exception, but see our "Possibilities" appendix.

Implementation-wise, a cell is a data structure, another CLJ map, associated with a property of a model instance. When a cell changes, dependent cells are recalculated, recursively propagating until the state tree is consistent. Think "spreadsheet". 

Unlike a spreadsheet cell, MX cells can be assigned "watch" functions. These fire as soon as a cell sees a new value, and are expected to act _outside_ the MX reactive flow. However, if wrapped in a `with-change` macro, watch functions _can_ mutate other input cells.

That describes the core cell behavior. Next we look at specific cell options and consider how each refines cell behavior.

### Input cell options
RSN



## Appendix: Possibilities
We collect here open items, or ideas worth exploring. The evolution of Cells has almost invariably been driven by actual application requirements, so not all possible features will be implemented when conceived in a vacuum. Instead, we record them here just to let folks know we have them on radar.

### Cyclic cells
What if we want to write some rules such that A <- B <- A?

Currently that throws an exception at run time, but we can conceive supporting a _circuit breaker_ option on a cell, which would be a function to decide a value should evaluation circle back to the same cell. This is a great case, btw, of something with a non-obvious implementation, so we want to wait for an authentic use case before acting.