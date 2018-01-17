The config module indicates where the sources are found and where
the output file are generated.

A simple config module is like this:
```json
{
    "type":"config",
    "includeDir":"include",
    "srcDir":"example/",
    "srcDirR":"src",
    "distDir":"bin/",
    "installPrefix":"/usr/",
}
```
It shows:
- the header files are found in include besides source directory;
- the program is generated in bin/;
- the sources are found in src/;
- the target will be installed under /usr/

### includeDir \[string / array of string] (merge)
This feild indicates where the extra header files are saved

### srcDir / srcDirR \[string / array of string] (merge)
This feild indicates where the source files are stored.
The one with the follow 'R' indicates that files in the subdirs should be
 contained as well.

### distDir \[string]
This feild indicates where to generate output files

### installPrefix \[string] (optional)
This indicates where the target files will be installed

[Last page](/H1KHC/GenSol/wiki/General)

[Next page](/H1KHC/GenSol/wiki/Compiler&Linker)
