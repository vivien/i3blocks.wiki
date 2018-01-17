## What is a blocklet?

A blocklet is the configuration of a single block, part of the status line.
They are plenty [here](https://github.com/vivien/i3blocks/tree/master/scripts) and 
[here](https://github.com/vivien/i3blocks-contrib).

## ERROR block_reap:239: [blocklet] bad exit code 126 or 127

These errors are POSIX standard shell errors. An exit code of 126 is a POSIX
shell exit for "Command Not Executable" and an exit code of 127 is a POSIX
shell exit for "Command Not Found." [Open Group
Specs.](http://pubs.opengroup.org/onlinepubs/9699919799//utilities/V3_chap02.html#tag_18_08_02)
documents this by saying:

>If a command is not found, the exit status shall be 127. If the command name
is found, but it is not an executable utility, the exit status shall be 126.
Applications that invoke utilities without using the shell should use these
exit status values to report similar errors.

If you see 127, ensure the `command=` option is correct. If you see 126, make
sure the file `command=` calls provides you execution permissions.

## How can I simulate a button?

```ini
[button]
interval=once
command=echo "Click me"; [[ -z "${BLOCK_BUTTON}" ]] || /path/to/script
```

Also note that if `/path/to/script` is not going to terminate quickly, e.g. if it starts
a gui program, it should be called as `i3-msg exec /path/to/script` in order to not freeze your bar.

## How can I execute a blocklet only on load?

With the special `once` interval.

```ini
[host]
command=uname -nr
interval=once
```

## Can a blocklet update be event-based?

Yes! there's 2 ways:
- Executing the command when receiving a signal (e.g. see the
[volume](https://github.com/vivien/i3blocks/blob/master/i3blocks.conf#L36-L42) blocklet).
- Automatically restarting a blocking command with the special `repeat`
interval, like this:

```ini
[last-bash-command]
command=inotifywait -qq -e close_write ~/.bash_history; tail -1 ~/.bash_history
interval=repeat
```

Note: for greedy processes, it is better to let i3 run a daemon from its config
(with `exec` or `exec_always`) which feeds a cache file that i3blocks simply
dumps.

## Can I use a time interval below 1 second?

No, the time unit for interval is the second.

Well, if you really need that precision, you can add the delay in your command
as a workaround like so:

```ini
[nanoseconds]
command=sleep .5; date +%N
interval=repeat
```

## Can I change the block separator?

Not in i3blocks it self, separators are drawn by i3bar.

In the `bar{}` block in your i3 config add the following:
```
    separator_symbol "<your seperator>"
```

Alternatively, you can fake a separator.

You can add a static block with the character of your choice to fake a
separator. In the example below, we use the "\xe3\x80\x89" UTF-8 char:

![](http://i.imgur.com/6MqADK7.png)

In your i3blocks config, at the very top, before any section add the following:

```ini
full_text=〉
align=center
color=#666666
separator=false
separator_block_width=7
```

Now insert `[separator]` as an empty block wherever you want a custom separator
and set the `full_text=` option of every other block to nothing (i.e. leave it
blank). If you do not add a blank `full_text` option, when the block returns
nothing the block will output the separator character instead of not being
displayed. This works because the new block 'separator' has no configs set. As
a result, it takes on all of the default options set at the top of your file.
You create a block that displays your separator text as a black that will
appear like a separator.


## How can I align a block on the screen?

Given that you have a single block in your i3blocks config, you can set its
`min_width` to the width of resolution (see the `xrandr` command). e.g. display
the current window title in the center of an 1366x768 screen:

```ini
[window title]
command=xdotool getactivewindow getwindowname
interval=3
color=#A6D1FA
min_width=1366
align=center
```

## How can I give my blocks colors?

If you want the whole line to be the same color, you just specify the color in
your output:

```ini
First line : FULL_TEXT
Second Line : SHORT_TEXT
Third Line : COLOR
```

If you need more precise control over colors, you can use pango formatting, for
example:

```ini
[colors]
command=echo "<span color='red'>roses</span> and <span color='#0000ff'>violets</span>"
markup=pango
interval=once
```

## How can I put icons in my blocks?

Use unicode characters. They will work as long as your font supports them. You
may want to take a look at
[FontAwesome](https://fortawesome.github.io/Font-Awesome/icons/), which can be
found in debian's fonts-font-awesome package. Note that you may need to use
pango formatting to specify a specific font with `font_desc`.

```ini
[icons]
command=echo "smile: \u263a, plug: \uf1e6, battery: <span font_desc='EmojiSymbols'>\U0001f50b</span>"
markup=pango
interval=once
```

Most fonts implement the smile, FontAwesome implements the plug, and the
EmojiSymbols font implements the battery. You may see different icons depending
on what your default font is, and whether or not you have installed FontAwesome
or EmojiSymbols.