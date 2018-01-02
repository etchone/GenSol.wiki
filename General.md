>
> Notice:  
> The header of the feilds' introduction is like this:
> 
> ### NAME \[...] \(...)
> 
> In the square bracket '\[]' it's the type in json file.
>
> The round bracket '\()' shows some other information:
> - `optional`: the feild can be ignored
> - `merge`: when merging \(described in General.base), the feild will be 
>            added to its bases' same feild. If this tag isn't shown,
>            it will override its bases' same feild
>

This program loads json\(s) to generate makefile.

The json file's root is an array of modules \(also called objects).

The module should be like this:
```
{
    "type":"MODULE_TYPE",
    "name":"MODULE_NAME",
    "base":"BASE_NAME",
    ...
}
```
or like this:
```
{
    "type":"MODULE_TYPE",
    "name":"MODULE_NAME",
    "base":[
        "BASE_1",
        "BASE_2",
        ...
    ],
    ...
}
```

Each module should have a type and a name.

And of course, different module has different other feilds.

### type \[string]
The module's type shows what it is used to.

Currently supported type:
1. config
2. compiler
3. linker
4. target
5. task

Their functions are listed below.

### name \[string] \(optional)
The name is needed in each module, but if user doesn't indicate its name,
it will still have a default name: global.

### base \[string / array of string] \(optional)

Notice that this feild present differently based on which type the module is!

**(In most modules)**

Ths program uses a simple method to handle modules' relationship.  
That is, to merge it's base's feild with its own feild.  
In order to do so, some feilds are overridden, and some are added in the end

Usually, the module will have one or a list of base modules,  
if this feild is not indicated, the program will check:
- if this module is global, then it's base is empty
- else it's base is set to the global

**(In target and task)**

This feild is used to order the dependence of targets and tasks, and is 
 directly written to makefile.

[Last page](/H1KHC/GenSol/wiki/Home)

[Next page](/H1KHC/GenSol/wiki/Config)