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

### includeDir \[string / array of string] (merge)
This feild indicates where the extra header files are saved

### srcDir \[string / array of string] (merge)
This feild indicates where the source files are stored

### distDir \[string]
This feild indicates where to generate output files

[Last page](/H1KHC/GenSol/wiki/General)

[Next page](/H1KHC/GenSol/wiki/Compiler&Linker)