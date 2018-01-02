This module contains a set of targets, and is usually used (maybe) in makefile.
As its name is used in makefile(with prefix "task_"), it is also indispensable
 like the target's.

Example:
```json
 {
    "type":"task",
    "name":"all",
    "default":true,
    "target":"gensold"
}
```

### default [any] (optional)
If this feild appears(or there is only one task), this task will be set default.

### target [string / array of string] (merge)
This feild indicates which targets will be generated.

[Last page](/H1KHC/GenSol/wiki/Target)

[Next page](/H1KHC/GenSol/wiki/switcher)