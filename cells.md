Speaking loosely, a _cell_ is a reactive property of a Matrix _model_. A model is a CLJ map with `meta` suitably provision to support MX reactive/dataflow behavior. Cells may optionally be expressed as functions of other cells. Cycles in such dependencies are detected at run time and throw an exception, but see our "possibilities" appendix.

In fact, a cell is a data structure, another CLJ map, specific to a property of a model instance.

## Appendix: Possibilities
We collect here open items, or ideas worth exploring. The evolution of Cells has almost invariably been driven by actual application requirements, so not all possible features will be implemented when conceived in a vacuum. Instead, we record them here just to let folks know we have them on radar.

### Cyclic cells
What if we want to write some rules such that A <- B <- A?

Currently that throws an exception at run time, but we can conceive supporting a _circuit breaker_ option on a cell, which would be a function to decide a value should evaluation circle back to the same cell. This is a great case, btw, of something with a non-obvious implementation, so we want to wait for an authentic use case before acting.