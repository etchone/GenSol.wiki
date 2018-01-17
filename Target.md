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
    "config":"global",
    "needInstall":true,
    "installPrefix":"bin/",
    "headerPrefix":"include/",
    "installHeaders":["include.h"],
    "installHeadersR":"*.h"
}
```

### src / srcR [string / array of string] (optional, merge)
Indicate the source files. The srcR is using regex to indicate files.

Notice that if **both** are not set, the srcR will use the default: [".*\\.cpp", ".*\\.c"]

### compiler / linker / config [string / array of string] (optional)
Indicate the compilers / linkers / configs the target will use. If left blank,
 they will be set default(global). This is implemented by creating a new 
 module (not registered, so you don't need to worry about module name
 confliction) and set its base to them, so the later ones have the top
 priority.

### needInstall [any] (optional)
If this feild is found, then the following feild wouldn't be ignored

### installPrefix [string] (optional)
This indicates the dist file will be put in `config.installPrefix/installPrefix`

### headerPrefix [string] (optional)
This indicates that the header files will be put in `config.installPerfix/headerPrefix`

### installHeaders / installHeadersR [string / array of string] (optional)
This feild shows what headers will be installed.

And when no one is set, there wouldn't be any default value.

[Last page](/H1KHC/GenSol/wiki/Compiler&Linker)

[Next page](/H1KHC/GenSol/wiki/Task)
