* unit tests (gtest)
* use a namespace
* separate to library (core classes) and apps (example shells)
* add a sample advanced shell (class)
* build and test on Linux (cmake)
* add more editing commands (ctrl-a, erase entire line, etc)
* implement redirect:<br>
    `cmd > file`
* shell built-in variables<br>
`set [no variables]`<br>
`set prompt`<br>
`set history=10`<br>
* shell built-in commands.  A command executed directly by the shell is called a builtin command. Most commands are not built into the shell, but rather exist as extension commands.
* implement 'alias'<br>
    `alias ll 'ls -la'`
* environment variables
* variable substitution
`echo $PATH`<br>
* auto-complete using word distances (a la: "did you mean..")  