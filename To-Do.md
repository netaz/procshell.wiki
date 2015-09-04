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
* Add aliased command names to the list of commands searched when performing auto-completion
* environment variables
* variable substitution <br>
   `echo $PATH`<br>
* auto-complete using word distances (a la: "did you mean..")
* U-Boot like "light weight scripts".  E.g <br>
    set sfboot 'sf probe 2; sf read 0x2000000 0x300 0x100000; bootm 0x2000000' <br>
    run sfboot