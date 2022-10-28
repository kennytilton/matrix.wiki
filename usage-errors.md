# Usage errors

> Many developers prefer diving into a new technology to the alternative, viz., wading through documentation and even examples. _[Raises hand. ed.]_ This section is for us. So dive in, hit an exception, and follow the exception text suggestion to learn more here.

Matrix internals can detect some common developer mistakes, generally simple oversights while developing. When it does so, an exception is thrown offering a lot of information about the Matrix elements involved. Here we expand on that information with a deeper discussion of the underlying issues.

### MXAPI_ILLEGAL_MUTATE_NOSUCHSLOT 
In brief: no slot of the given name exists in the given instance.

How the exception text is generated:
```
MXAPI_ILLEGAL_MUTATE_NOSUCHSLOT> mswap!/mset!/md-reset! was attempted to non-existent slot \"" slot "\".
...> FYI: known slots are" (keys @me))
```

#### Discussion
This probably arises just from a developer typo in the slot name, but possibly a case of a slot offered in prototype fashion to some instance, but not this one. Or perhaps the developer thinks the Matrix prototype model allows assignment to new properties after the call to `make`; that is not the case. 

### MXAPI_ILLEGAL_MUTATE_NONCELL No cell has been associated with that slot of this instance
```
MXAPI_ILLEGAL_MUTATE_NONCELL> invalid mswap!/mset!/md-reset! to the property '" slot "', which is not mediated by any cell.
...> if such post-make mutation is in fact required, wrap the initial argument to model.core/make in 'cI'. eg: (make... :answer (cI 42)).
...> look for MXAPI_ILLEGAL_MUTATE_NONCELL in the Errors documentation for  more details.
...> FYI: intended new value is [" new-value "]; initial value was [" (get @me slot :no-such-slot) "].
...> FYI: instance is of type " (type-cljc me)
...> FYI: full instance is " @me
...> FYI: instance meta is " (meta me)
```

### MXAPI_ILLEGAL_MUTATE_NONINPUT_CELL The cell associated with this property of this instance not declared as `input?` 
```
MXAPI_ILLEGAL_MUTATE_NONINPUT_CELL> invalid mswap!/mset!/md-reset! to the property '" (c-slot-name c) "', which is not mediated by an input cell.
..> if such post-make mutation is in fact required, wrap the initial argument to model.core/make in 'cI', 'cFn' or 'cF+n'. eg: (make... :answer (cFn <computation>)).
..> look for MXAPI_ILLEGAL_MUTATE_NONINPUT_CELL in the Matrix Errors documentation for  more details.
..> FYI: intended new value is [" new-value "]
..> FYI: the non-input cell is " @c 
..> FYI: instance is of type " (type-cljc me)
..> FYI: full instance is " @me
..> FYI: instance meta is " (meta me)
```

