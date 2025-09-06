# Post Compilation
After compiling lican and putting the .exe somewhere, ensure that your system environment variables thingy has a global path to the folder that contains the executable.

**Then, run:**
`lican build PATH_TO_PROJECT_FOLDER ENTRY_POINT_FILE_NAME PATH_TO_OUT_FOLDER <FLAGS>`

**Here is an example:**
`lican build C:\Users\user\Documents\lican_projects\liproj main.lican C:\Users\user\Documents\lican_projects\liproj\out -tl`

**Some flags you can add are:**
* -t - Dump the token list.
* -a - Dump the ast.
* -l - Dump the logs (Errors, warnings, etc.)
* -c - Dump the amount of time it takes each stage of the compiler to run.

> [!WARNING]
> Please note that not even the parser is finished yet. Lican projects are a long ways away from being compilable.
