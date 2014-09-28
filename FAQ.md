## What is a blocklet?

A blocklet is the configuration of a single block, part of the status line. They are plenty [here](Blocklets).

## How can I simulate a button?

Just add a defaut text, a comand an no interval:

```` ini
[clickme]
full_text=Click me!
command=notify-send "Click at ($BLOCK_X,$BLOCK_Y) with $BLOCK_BUTTON"
````

## How can I execute a block only on load?

With the special `once` value of `interval`.

```` ini
[host]
command=uname -nr
interval=once
````