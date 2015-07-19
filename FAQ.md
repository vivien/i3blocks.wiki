## What is a blocklet?

A blocklet is the configuration of a single block, part of the status line. They are plenty [here](Blocklets).

## How can I simulate a button?

Just add a default text, a command and no interval:

```` ini
[clickme]
full_text=Click me!
command=notify-send "Click at ($BLOCK_X,$BLOCK_Y) with $BLOCK_BUTTON"
````

## How can I execute a blocklet only on load?

With the special `once` interval.

```` ini
[host]
command=uname -nr
interval=once
````

## Can a blocklet update be event-based?

Yes! there's 2 ways:
- Executing the command when receiving a signal (e.g. see the [volume](https://github.com/vivien/i3blocks/wiki/Blocklets#volume) blocklet).
- Automatically restarting a blocking command with the special `repeat` interval, like this:

```` ini
[last-bash-command]
command=inotifywait -qq -e close_write ~/.bash_history; tail -1 ~/.bash_history
interval=repeat
````

Note: for greedy processes, it is better to let i3 run a daemon from its config (with `exec` or `exec_always`) which feeds a cache file that i3blocks simply dumps.

## Can I use a time interval below 1 second?

No, the time unit for interval is the second.

Well, if you really need that precision, you can add the delay in your command as a workaround like so:

```` ini
[nanoseconds]
command=sleep .5; date +%N
interval=repeat
````

## Can I change the block separator?

No, separators are drawn by i3bar. But you can [fake a custom one](https://github.com/vivien/i3blocks/wiki/Blocklets#custom-separator).

## How can I align a block on the screen?

Given that you have a single block in your i3blocks config, you can set its `min_width` to the width of resolution (see the `xrandr` command). e.g. display the current window title in the center of an 1366x768 screen:

```` ini
[window title]
command=xdotool getactivewindow getwindowname
interval=3
color=#A6D1FA
min_width=1366
align=center
````

## How can I give my blocks colors?

If you want the whole line to be the same color, you just specify the color in your output:

````
FULL_TEXT
SHORT_TEXT
COLOR
````

If you need more precise control over colors, you can use pango formatting, for example:

```` ini
[colors]
command=echo "<span color='red'>roses</span> and <span color='#0000ff'>violets</span>"
markup=pango
interval=once
````

## How can I put icons in my blocks?

Use unicode characters. They will work as long as your font supports them. You may want to take a look at [FontAwesome](https://fortawesome.github.io/Font-Awesome/icons/), which can be found in debian's fonts-font-awesome package. Note that you may need to use pango formatting to specify a specific font with `font_desc`.

```` ini
[icons]
command=echo "smile: \u263a, plug: \uf1e6, battery: <span font_desc='EmojiSymbols'>\U0001f50b</span>"
markup=pango
interval=once
````

Most fonts implement the smile, FontAwesome implements the plug, and the EmojiSymbols font implements the battery. You may see different icons depending on what your default font is, and whether or not you have installed FontAwesome or EmojiSymbols.