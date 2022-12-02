# Navigating a matrix: Omniscience

### the problem this page addresses

* When we get to derived properties of models, we will want a formula for a property P' of model M' to have whatever information it needs to compute a value for property P';
* the good news is that the various Cell-generating macros expand with an anaphoric variable `me`, akin to `this` or `self` in JS and Smalltalk. In our abstract example above, `me` would be bound to M'; and
* below we talk about how to navigate the matrix tree _from_ M' _to_ any other M*.

### navigation resources

Navigation is easy because of the information available to a formula:

* `me`, the model with the property the formula is computing;
* every model, other than the matrix root, has a property `.par` that is its sole parent node in the tree;
* every model has a property `.kids` that holds a vector of zero or more children.

### navigation

So now a formula can use any property of any model in the matrix, with the caveat that cycles are detected at run time and throw an error listing the cyclic path of properties/models consulted.

n.b. We anticipate eventually a use case where cycles are required. When such a use case arises, we can look at implementing an escape mechanism, such as a cycle handler function option on navigation utilities discussed below.

Some direct navigators you might use:

| Navigator | Behavior |
| --- | --- |
| (mx-par X) | returns the parent of X |
| (kids X) | returns the children of X |
| (prevsib X) | returns the sibling preceding X in their parent's list of kids |
| (nextsib X) | returns the sibling following X in their parent's list of kids |

Matrix also provides a tree search utility called `fget`, `f` for "family":

| function | fget |
| --- | --- |
|Syntax| (fget _what_ _where_ _options*_)
|Example| (fget :trashcan :me? false :up? true :inside? false)

Required inputs:

| Parameter | Mnemonic | Description |
| --- | --- | --- |
| what |    "what is sought?" |  the name or type of the sought node, or a test function |
| where |    "where do we look?" | the starting node of the search |

Options with their defaults:

| Option | Default | Description |
| --- | --- | --- |
|:me?| false| should we consider the start node?
|:inside? | false  | should we search descendants of the starting node?
|:up?  |   true |   should we search recursively up to ancesters, starting with parent of "where"?
|:wocd? |  true |   should we NOT form reactive dependency on the "kids" nodes as wesearch them?

Some handy macros/fns that leverage `fget`:
(fmu :x) => search up for :x from captured 'me biding: (fget :x me :me? false :inside? false)

More to come RSN.