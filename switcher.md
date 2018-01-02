### switcher [Object / array of objects] (optional)

This is a special part of module in order to overcome the difference of
 different platform.

An example (used in GenSol):
```json
{
    "type":"linker",
    "executableName":"g++",
    "outputFlag":"-o",
    "linkFlag":[
        "-std=c++11",
        "-static-libgcc"
    ],
    "switcher":{
        "expression":"uname | sed \"s/[_0-9].*//\"",
        "case": [
            {
                "name":"mingw",
                "linkFlag": [
                    "-lboost_program_options-mt",
                    "-lboost_system-mt",
                    "-lboost_filesystem-mt"
                ]
            }, {
                "default":true,
                "linkFlag": [
                    "-lboost_program_options",
                    "-lboost_system",
                    "-lboost_filesystem"
                ]
            }
        ]
    }
},
```

A switcher is combined of an expression and some cases (just like the switch
 in c/cpp).

When the parser found a switcher in a module, it will run the expression under
 the console, and search the cases' name matching the output. If one is matched,
 the information it contains will be merged into the module's in the way this
 kind of modules merges. If none is matched, it will use the default one.

Any other kind of matching result will be recognized as an error.

[Last page](/H1KHC/GenSol/wiki/Task)