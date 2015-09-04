* unit tests (gtest)
* use a namespace
* build and test on Linux (cmake)
* add more editing commands (ctrl-a, erase entire line, etc)
* implement redirect:<br>
    `cmd > file`
* shell built-in variables<br>
`set [no variables]`<br>
`set history=10`<br>
* Add aliased command names to the list of commands searched when performing auto-completion
* environment variables
* variable substitution <br>
   `echo $PATH`<br>
* Does it make sense to try other algos for auto-completion besides Levenshtein distance?
* Auto complete command parameters as well
* Show multiple auto-complete options when available
* U-Boot like "light weight scripts".  E.g <br>
    set sfboot 'sf probe 2; sf read 0x2000000 0x300 0x100000; bootm 0x2000000' <br>
    run sfboot
* Handle command errors with useful output
* Let commands provide help/usage parameter which gives the user syntax and semantics information