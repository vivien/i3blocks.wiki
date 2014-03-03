This wiki is there to share some blocks idea between users.

If the block is useful and generic enough, we can integrate it in the default status line (the one installed by default with i3blocks).

If you have a significant status line, feel free to add your own page with your scripts, config file and/or git repository! A screenshot will be really appreciated as well!

## Blocks

### Volume

#### Config

```` ini
[volume]
command=/usr/libexec/i3blocks/volume
signal=10
````

#### Script

https://raw.github.com/vivien/i3blocks/master/scripts/volume

Note: We should increase the volume if BLOCK_BUTTON=1 and decrease it if BLOCK_BUTTON=3.

#### Bindings

This volume block is great to use with the following i3 bindings:

    bindsym XF86AudioLowerVolume exec amixer -q set Master 2dB- unmute && killall -USR1 i3blocks
    bindsym XF86AudioMute        exec amixer -q set Master toggle && killall -USR1 i3blocks
    bindsym XF86AudioRaiseVolume exec amixer -q set Master 2dB+ unmute && killall -USR1 i3blocks

c.f. https://faq.i3wm.org/question/125/how-to-change-the-systems-volume/

## People's status line