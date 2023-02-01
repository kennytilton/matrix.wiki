# The MX DAG Dump Utility (dag-dump)
Dumps the Cell dependency DAG starting from a given node/cell, forward/backward, driven by various parameters and callbacks. Data flows forward from a cell to its `c-users`, and originates (backward) from the `c-useds` of a cell.

## Controlling dynamic vars
| var | default | function |
| --- | ------- | -------- |
| *dag-depth* | 0 | How far we are, in number of edges, from the starting node. |
| *dag-prn-len* | 5 |  How many edges, to users or callers, to follow from one node. |

## Output callbacks
| var | default behavior | notes |
| --- | ---------------- | ----- |
| *dag-node-only-printer* | tag: \<slot name\> :of \<model name\> | "tag" is first param to `dag-dump`. |
| *dag-callers-printer*  | Recursively dumps each element of `c-callers`, tagged `:used-by`. | |
| *dag-useds-printer*  | Recursively dumps each element of `c-useds`, tagged `:using`. | |

## Internal vars
| var | default | function |
| --- | ------- | -------- |
| +dag-visited+ | `#{}` | Which DAG nodes have been dumped already. Recursive dumping outputs a brief uppercase description and no more. |

## Functions
| fn  | signature | notes |
| --- | --------- | ----- |
| dag-prn | `[& os]` | Simple println, but with auto-indentation. |

## Sample usage
```
(defn streak-detector []
  (cF+ [:obs (fn [_ _ _ _ c]
               (dag-dump :streak-detector c))]
     ... logic to identify streaks ...)
```

...sample output:
```
 :streak-detector :streak strk :users/used [1 1]
.| :used-by :streaks strk :users/used [0 1]
.|.| :USING: :STREAK/SESSION
.| :using :streak-team strk :users/used [2 1]
.|.| :used-by :trader-strk strk :users/used [1 1]
.|.|.| :used-by :trader-strks strk :users/used [0 1]
.|.|.|.| :USING: :TRADER-STREAK/SESSION
.|.|.| :USING: :POSS-TEAM/SESSION
.|.| :USED-BY: :STREAK/SESSION
.|.| :using :event strk :users/used [6 0]
.|.|.| :used-by :session-start strk :users/used [0 1]
.|.|.|.| :USING: :EVENT/SESSION
.|.|.| :used-by :trader-positions strk :users/used [0 1]
.|.|.|.| :USING: :EVENT/SESSION
.|.|.| :USED-BY: :POSS-TEAM/SESSION
.|.|.| :used-by :teams strk :users/used [0 1]
.|.|.|.| :USING: :EVENT/SESSION
.|.|.| :used-by :halt strk :users/used [0 1]
.|.|.|.| :USING: :EVENT/SESSION
```