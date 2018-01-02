The compiler and linker are similar modules, which are both used to convert one
kind of file into another one.

The compiler module shows which compiler the makefile will use to generate *.o 
file, and some other compiling flags.

The linker module indicates how the target will be generated from .o file.

An example:
```json
{
    "type":"compiler",
    "executableName":"g++",
    "outputFlag": "-c -o",
    "compileFlag":[
        "-g",
        "-D_DEBUG",
        "-std=c++11"
    ]
}, {
    "type":"linker",
    "executableName":"g++",
    "outputFlag": "-o",
    "linkFlag":[
        "-g"
    ]
}
```

In generating makefile, this module is to output the .c/.cpp -> .o relation
 command in this format : 
 `{executableName} {outputFlag} {outputFile} {sources} {compileFlag} {includeDir}`

### executableName \[string]
This feild indicates the executable's name

### outputFlag \[string] (optional, merge)
This feild indicates the output flag

### compileFlag / linkFlag \[string / array of string] (optional, merge)
These feild indicates extra flags

[Last page](/H1KHC/GenSol/wiki/Config)

[Next page](/H1KHC/GenSol/wiki/Target)