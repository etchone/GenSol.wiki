## Config
The config module indicates where the sources are found and where
the output file are generated.

A simple config module is like this:
```json
{
    "type":"config",
    "includeDir":"include",
    "srcDir":"src",
    "distDir":"bin/"
}
```
It shows:
- the header files are found in include besides source directory;
- the program is generated in bin/;
- the sources are found in src/;

### includeDir [string / array of string] (merge)
This feild indecates where the extra header files are saved

### srcDir [string / array of string] (merge)
This feild indecates where the source files are stored

### distDir [string]
This feild indecates where to generate output files

## Compiler
The compiler module shows which compiler the markdown will use to generate
 *.o file, and some other compiling flags.

An example:
```json
{
    "type":"compiler",
    "executableName":"g++",
    "compileFlag":[
        "-std=c++11"
    ]
}
```

In generating makefile, this module is to output the .c/.cpp -> .o relation
 command in this format : 
 `{executable} {source} {compileFlags} {outputFile} {includeDir}`

#### executableName [string]