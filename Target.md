The target module represents the output file. That's to say, its module name
 is directly used in generating. So this feild is indispensable.

Example:
```json
{
    "type":"target",
    "name":"helloworld",
    "src":"helloworld.cpp",
    "srcR":".*\\.cpp",
    "compiler":"global",
    "linker":"global",
    "config":"global"
}
```

### src / srcR [string / array of string] (optional, merge)
Indicate the source files. The srcR is using regex to indicate files.

### compiler / linker / config [string] (optional)
Indecate the compiler / linker / config the target will use. If left blank,
 they will be set default(global).

[Last page](/H1KHC/GenSol/wiki/Compiler&Linker)

[Next page](/H1KHC/GenSol/wiki/Task)