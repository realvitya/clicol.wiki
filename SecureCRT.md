## Color settings
In SecureCRT by default colors are not shown up. You have to modify some settings:

![securecrt-settings]( https://github.com/realvitya/clicol/blob/master/example/securecrt-settings.PNG?raw=true )

Currently ANSI colors are developed for PuTTY color settings, but SecureCRT can tamed to it. Either in Global settings as below or per connection settings, the ANSI color codes can be modified as below:

![securecrt-ansicolors]( https://github.com/realvitya/clicol/blob/master/example/securecrt-ansicolors.PNG?raw=true )

It is also possible to copy the text with coloring:

![securecrt-copycolor]( https://github.com/realvitya/clicol/blob/master/example/securecrt-copycolor.PNG?raw=true )

## Keymap
You can use this config snippet to have SHIFT=F1-F8 shortcuts clicol will recognize.
Edit your session file located in C:\Users\{YOURUSER}\AppData\Roaming\VanDyke\Config\Sessions\
> Z:"Keymap v3"=00000008<br>
> S      VK_F1                   "\033[25~"<br>
> S      VK_F2                   "\033[26~"<br>
> S      VK_F3                   "\033[28~"<br>
> S      VK_F4                   "\033[29~"<br>
> S      VK_F5                   "\033[31~"<br>
> S      VK_F6                   "\033[32~"<br>
> S      VK_F7                   "\033[33~"<br>
> S      VK_F8                   "\033[34~"

Note: The number 8 is representing the number of entries so may edit that if you have other mappings.