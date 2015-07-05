This page aims to describe procedures to update i3blocks from a previous version.

# 1.4

* i3bar introduces a new *markup* property and i3blocks supports it. The default value is "none", which means the text is output as is. If set to "pango", then [Pango](https://developer.gnome.org/pango/stable/PangoMarkupFormat.html) markup is interpreted. Note that this requires the usage of a `pango:` font in the i3 config.
* contrib scripts have been merged with the defaults. They are all distributed in one place now.

# 1.3

* Now use real-time signals (from SIGRTMIN+1 to SIGRTMAX) instead of SIGUSR1 and SIGUSR2 (deprecated). This means that a block with `signal=12` must be signaled with `pkill -RTMIN+12 i3blocks`. You usually have 29 available. (see `bash -c 'kill -l'`)
* Scripts can now block.
* The block label can optionally specified in the config with `label=`.
* i3blocks now looks for a config file in XDG dirs first.
* One-shot scripts (like `hostname` or on load volume) now need an explicit `interval=once` property.

# 1.2

* No need to check the presence of a `BLOCK_*` variable before its value, they are always defined to at least an empty string.

# 1.1

* The return code for urgency changed from 127 to 33 (decimal for `!`).

# 1.0

Initial release