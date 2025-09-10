# Post Compilation
After compiling lican and putting the .exe somewhere, ensure that your system environment variables thingy has a global path to the folder that contains the executable.

**Then, run:**
`lican build ENTRY_POINT_FILE_NAME PATH_TO_OUT_FOLDER <FLAGS>`

**Here is an example:**
```
cd PATH\TO\PROJECT
lican build main.lican out -tl

        ^       ^       ^   ^
       cmd    entry     | flags
                        |  
                  output folder
```

**Some flags you can add are:**
* -t - Dump the token list.
* -a - Dump the ast.
* -l - Dump the logs (Errors, warnings, etc.)
* -c - Dump the amount of time it takes each stage of the compiler to run.

> [!WARNING]
> Please note that not even the parser is finished yet. Lican projects are a long ways away from being compilable.
