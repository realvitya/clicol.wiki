# Configuration
You may copy the included example [clicol.cfg](../blob/master/clicol.cfg) to your home directory ($HOME or ~) and edit it to fit your needs. All help can be found in the included file.

# Usage
## Starting _clicol_
You can start the script in these forms:

    clicol-telnet [--c {regex1,regex2,...}] {telnet parameters}
    clicol-ssh    [--c {regex1,regex2,...}] {ssh parameters}
    clicol-test   [--c {regex1,regex2,...}] {testfile to colorize}
    clicol-cmd    [--c {regex1,regex2,...}] {command} [command parameters]
## Using clicol
By default clicol will use all default regex list and start by coloring at once.

You can give commands to _clicol_ at runtime with break key **CTRL-\\**

Then this small help will be shown:

    CLICOL: q:quit,p:pause,F1-F12:shortcuts,h-help
Here a command can be given to _clicol_:

    q: quit clicol
    p: pause coloring (turn on/off)
    F1-F12: clicol will send preconfigured text instead of you. See help command to list shortcuts.
    h: print more verbose help