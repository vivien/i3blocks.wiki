There are several source of documentation for blocklets:

* The default [config](https://github.com/vivien/i3blocks/blob/master/i3blocks.conf) and [scripts](https://github.com/vivien/i3blocks/tree/master/scripts)
* The contributed [config](https://github.com/vivien/i3blocks/blob/master/contrib/config) and [scripts](https://github.com/vivien/i3blocks/tree/master/contrib)
* This wiki page, and some [users status lines](Users) for screenshots and more!

The criteria of acceptance for the scripts is described [here](https://github.com/vivien/i3blocks/issues/36).

ToC:
* [Usb devices](#usb-devices)
* [Bandwidth] (#bandwidth)
* [Focused window] (#focused-window)
* [Custom separator] (#custom-separator)
* [Notification] (#notification)
* [Improved notifications (Python 3)] (#improved-notifications-python-3)
* [Weather (Canada)] (#weather-canada)
* [Toggles timezones] (#toggles-timezones)
* [reddit] (#reddit)
* [Temperature] (#temperature)
* [MPD/mpc] (#mpdmpc)
* [External IP] (#external-ip)
* [Battery] (#battery)
* [Wireless status] (#wireless-status)
* [New email (Gmail)] (#new-email-gmail)
* [show startup time] (#show-startup-time)
* [Weather Global] (#weather-global)
* [Weather (automatic location from geoip, displays icons from icon font)] (#weather-automatic-location-from-geoip-displays-icons-from-icon-font)
* [Is SSH running?] (#is-ssh-running)
* [Watch bitcoin] (#watch-bitcoin)
* [Currency] (#currency)
* [xmms2] (#xmms2)
* [Keyboard layout] (#keyboard-layout)
* [ufw status] (#ufw-status)
* [Volume for Pulseaudio (ponymix)] (#volume-for-pulseaudio-ponymix)
* [i3lock on Click] (#i3lock-on-click)
* [mic] (#mic)
* [Youtube downloader] (#youtube-downloader)
* [TekSavvy Bandwidth Monitor] (#teksavvy-bandwidth-monitor)
* [NetStatus] (#connected-disconnected)

# Usb devices

![](https://raw.githubusercontent.com/kb100/i3blocks-usb/master/images/1.png)   
                                                                                   
![](https://raw.githubusercontent.com/kb100/i3blocks-usb/master/images/2.png)   
                                                                                
![](https://raw.githubusercontent.com/kb100/i3blocks-usb/master/images/3.png)   
                                                                                
![](https://raw.githubusercontent.com/kb100/i3blocks-usb/master/images/4.png)

Setup instructions at the [i3blocks-usb project page](https://github.com/kb100/i3blocks-usb)

_by [James Murphy](https://github.com/kb100/)_


# Bandwidth

![](http://i.imgur.com/c5hsCwH.png)

``` ini
[download]
command=~/bandwidth.sh rx
min_width=0000 kB/s
align=right
color=#00FF00
interval=1 # IMPORTANT

[upload]
command=~/bandwidth.sh tx
min_width=0000 kB/s
align=right
color=#FF0000
interval=1 # IMPORTANT

```
The interval must be 1 second or else the numbers will be wrong.

Get the script here: [bandwidth.sh](https://gist.github.com/joehillen/ec8e613d4f20d94ae099)

# Focused window

![](http://i.imgur.com/1d4Zkhp.png)

```` ini
[focused window]
command=xdotool getactivewindow getwindowname 2>/dev/null || echo "None"
interval=3
color=#A6D1FA
````

or (using [xtitle](https://github.com/baskerville/xtitle))
```` ini
[focused window]
command=xtitle -s
interval=persist
````

# Custom separator

You can add a static block with the character of your choice to fake a separator.
It the example below, we use the "\xe3\x80\x89" UTF-8 char:

![](http://i.imgur.com/6MqADK7.png)

The conf is a slightly modified default config:
https://gist.github.com/vivien/9340347

# Notification

[dunst](https://github.com/knopwob/dunst) is a notification daemon which allows to call a script for a given (or all) notification. Thus, it is easy to integration dunst with i3blocks:

![](http://i.imgur.com/W4P7iL5.png)

The script called by dunst and i3blocks is there: https://gist.github.com/vivien/9516784

Put this rule at the end of your ~/.config/dunst/dunstrc:

```` ini
[i3blocks]
    summary = "*"
    script = FULL_PATH_OF_THE_SCRIPT
````

Add this block in your ~/.i3blocks.conf:

```` ini
[dunst]
command=THE_SCRIPT
signal=12
````

# Improved notifications (Python 3)

As a useful expansion of the above script.

[This script](https://gist.github.com/EliteTK/5c314d9baf59d8b28806), written for python 3.4, allows a buffer of notifications to build up. Four sorting modes are currently available, oldest first, oldest most urgent first, newest first and newest most urgent first. When more than one notification is queued, a number appears to show the total number of notifications. Left clicking discards the currently visible notification, right clicking discards all notifications.

![](http://i.imgur.com/lpcW39W.png)
![](http://i.imgur.com/YR9qay8.png)
![](http://i.imgur.com/lSqVFdO.png)

Follow all setup as with the blocklet above.

Setting the instance to different values will affect the sorting mode:
 - `OLDEST` - Sort oldest notifications first. (Default if no instance provided.)
 - `URGENT_OLDEST` - Sort by oldest most urgent notifications first.
 - `NEWEST` - Sort newest notifications first.
 - `URGENT_NEWEST` - Sort by newest most urgent notifications first.

It is useful to put the dunst notifications out of the way and set all timeouts to 1 second. There currently exists an issue (or a feature) with dunst where scripts only get called when a notification physically gets drawn on the screen, not just when a notification actually gets received by dunst. This means that notifications can get "clogged up."

I have written a prototype bare bones notification daemon in python specifically designed for the purpose of making this work without the need of dunst, more information will be coming soon.

*By [EliteTK](https://github.com/EliteTK)*

# Weather (Canada)

Weather, updated every 30 minutes:

![](http://i.imgur.com/oSwAI0O.png)

```` ini
[weather]
interval=1800
command=GIST_BELOW
````

Script: https://gist.github.com/vivien/9535576

*By [@jbonjean](https://github.com/jbonjean)*

# Toggles timezones

![](http://i.imgur.com/i1KFyeC.gif)

The following block displays the date and time every 5 seconds.
If you click on the block, it will toggle the timezone for 5 seconds then comes back to the first one.

```` ini
[timezone]
command=curl https://gist.githubusercontent.com/vivien/9529717/raw/ba2e40caae8abc5fb903ffb9aeade7918513e570/timezone.rb | ruby
interval=5
````

Note: you certainly prefer to download the script instead of curling it, and define your timezones:
https://gist.github.com/vivien/9529717

*An idea from CandyAngel (#i3 @ irc.twice-irc)*

# reddit

![](http://i.imgur.com/YHuSUzF.png)

Note: I use [jshon](http://kmkeen.com/jshon/) here for easier JSON parsing.

```` ini
[reddit label]
full_text=reddit:
separator=false

[reddit comment]
command=echo "$(curl http://www.reddit.com/user/move_goat/about.json -s | jshon -e data -e comment_karma) (comment)"
color=#00FF00
interval=60
separator=false

[reddit link]
command=echo "$(curl http://www.reddit.com/user/move_goat/about.json -s | jshon -e data -e link_karma) (link)"
color=#F6FF00
interval=60
separator_block_width=15

[time]
command=date '+%D %T'
interval=5
````

*An [idea](http://www.reddit.com/r/i3wm/comments/20nuui/i3bar_showing_current_reddit_karma/) from [move_goat](http://www.reddit.com/user/move_goat)*

# Temperature

Display a sensor temperature:

![](http://i.imgur.com/3LfcsUu.png)

```` ini
[temp]
label=CPU
command=sensors coretemp-isa-0000 | awk '/Physical/ { print $4 }'
interval=10
````

#MPD/mpc

Now Playing for MPD.

 ```` ini
[MPD]
label=MPD
command=mpc status | perl -ne 'if (/\[playing\]/) {CORE::say ("[",`mpc current|tr -d "\n"`,"]")}'
color=#00FF00
interval=20
````

#External IP

Display External IP 

```` ini
[External IP]
label=Ext-IP:
command=curl ifconfig.me/host
color=#00FF00
interval=6000
separator=false
````

# Battery

Display current battery status (you need `acpi` package)

```` ini 

[BATTERY]
command=acpi -b | awk '{ split($5,a,":"); print substr($3,0,2), $4, "["a[1]":"a[2]"]" }' | tr -d ','
interval=30

````
by [Smlb](https://plus.google.com/101612597316138218460/posts)

Alternatively, you can use [i3blocks-battery](https://github.com/kb100/i3blocks-battery) 

![](https://raw.githubusercontent.com/kb100/i3blocks-battery/master/images/1.png)

by [kb100](https://github.com/kb100)

# Wireless status

Display current Wireless Status (you need `iw` package)

```` ini

[wireless]
command=[[ $(iwgetid -r) == "" ]] && echo "WifiDown" || iwgetid -r
color=#00FF00
interval=60

````
by [Smlb](https://plus.google.com/101612597316138218460/posts)

# New email (Gmail)

With [this script](https://gist.github.com/smlb/7dca4b684ca52a2491d1), you can see how many new mail are avaible in Gmail

```` ini

[mail]
label=MAIL:
command=sh ~/docs/.mail.sh
interval=100
````
by [Smlb](https://plus.google.com/101612597316138218460/posts)

# show startup time
![](http://s30.postimg.org/nef2d2c5t/2014_05_23_174638_496x27_scrot.png)
```` ini

[boot]
label=STARTUP:
command=systemd-analyze | awk '{print $NF}'
interval=once
color=#e97ac8
````
by [CirrusUK](https://plus.google.com/113913784152698409714/posts)


#Weather Global
![](http://s27.postimg.org/818puh943/2014_05_23_170626_225x52_scrot.png)  
requires [weather.sh](https://gist.github.com/cirrusUK/fa9e6a7551e511331020)
```` ini
[Weather label]
color=#00FF00
full_text=☂ฺ ☀ฺ Weather ☂ฺ ☀ฺ
separator=false

[Weather]
command=~/weather.sh "EUR|UK|UKXX0062|Glasgow"
interval=1800
color=#e97ac8
separator=false
````
by [CirrusUK](https://plus.google.com/113913784152698409714/posts)

# Weather (automatic location from geoip, displays icons from icon font)
[gist](https://gist.github.com/marklee77/f48c5ad39020049596e9)

# Is SSH running?

````ini
[sshd]
command=[[ $(pidof sshd > /dev/null) ]] && echo SSH-UP || echo SSH-DOWN
interval=300
````
by [Smlb](https://plus.google.com/101612597316138218460/posts)

# Watch bitcoin

For example, in euro :

````ini
[btc]
command=echo "BTC: $(curl -s 'https://blockchain.info/ticker'|jq '.["EUR"]["15m"]' || echo '…') €"
interval=600
````

# Currency
Shows currency ratio:
````ini
[currency]
label=$
command=currency.sh USD EUR
interval=once
color=#ffffff
````

Requires [currency.sh](https://gist.github.com/veelenga/8831d198b6fecdfc9476) script

#xmms2
![](http://s18.postimg.org/gcbjavznd/2014_08_19_183207_42x46_scrot.png)
```` ini
[xmms2]
command=exec xmms2 current
color=#00FF00
separator=false
interval=20
````
by [CirrusUK](https://plus.google.com/113913784152698409714/posts)

# Keyboard layout

Shows the current keyboard layout (XKB). Put the following in your i3blocks config:

```ini
label=
command=keyboard.sh
interval=once
signal=1
```

where the file ``keyboard.sh`` consists of:

```shell
#! /bin/sh

LAYOUT=$(setxkbmap -query | awk '/layout/{print $2}')
VARIANT=$(setxkbmap -query | awk '/variant/{print $2}')

echo "$LAYOUT:$VARIANT"
```

It is useful to have corresponding shortcuts in i3 config file. For example:

```
bindsym Ctrl+$mod+F1 exec --no-startup-id setxkbmap us -variant basic && pkill -RTMIN+1 i3blocks # English, US Basic
bindsym Ctrl+$mod+F2 exec --no-startup-id setxkbmap in -variant san-kagapa && pkill -RTMIN+1 i3blocks # # Sanskrit, India
```

The ``+1`` in pkill command must be the same as the value of ``signal`` in i3blocks config.

One can find the list of all possible keyboard layouts and variants from ``/usr/share/X11/xkb/rules/xorg.lst``

by [Satish](https://gitbub.com/bdsatish)

# ufw status

Show current status of ufw - Toggle on or off. 

```ini
[firewall]
command=~/bin/ufw_status.sh
label=FW:
align=right
color=#80ff00
interval=5
```

Requires ufw-monitor [script](https://github.com/RonnieMcC/ufw-monitor-script-for-i3blocks) - See script readme for ufw/gufw requirements.

# Volume for Pulseaudio (ponymix)

After being disapointed with the original volume script and blocklet and how I often still simply kept resorting to pavucontrol / ponymix when I wanted to control my volume, I decided that I should rewrite it to be pulseaudio specific. So [here](https://gist.github.com/EliteTK/36d061fa24372fb70312) it is.

It works almost entirely like the normal volume blocklet, except that it uses `ponymix` and has an added feature of being able to control what max volume you want to be able to set your volume to.

```ini
[volume]
label=VOL
#label=♪
instance=130/5
command=/full/path/to/script/here
interval=once
```

The only obvious difference is the instance, the format for this is max-volume/step. By default 100/5 is assumed, take note that values over 100 are allowed.

The current default sink is used for the volume control.

*By [EliteTK](https://github.com/EliteTK)*

#tmux dunst notifications (Not a Blocklet)

This is not a blocklet, just a simple way to have dunst notifications show in the tmux status bar by using i3blocks and dunst (see above)
All that is required is that you have dunst notifications enabled as mentioned above, this works in any linux DE/WM provided i3blocks is installed and configured to show dunst notifications, simply add this one line to your ~/.tmux.conf

![](http://s21.postimg.org/ebx5ztpmv/2015_02_06_225221_266x72_scrot.png)

```` ini
[tmux dunst notifications]
  
set -g status-right "#[fg=colour255]#[bg=colour0]#(cat  ~/.cache/i3blocks/notification  | grep BODY |cut -c 6-)#[default] #[fg=colour143]#H#[default]"


````
by [CirrusUK](https://plus.google.com/113913784152698409714/posts)

# i3lock on Click
```` ini
[i3lock]
full_text=i3lock
color=#ffd700
command=test $BLOCK_BUTTON -eq 1 && i3lock -du -c 222222
````

Note that the -u flag disables typing feedback so it may look like i3lock is unresponsive even if it is not. You can remove this flag if you wish.

# mic
I use Skype, Linphone and Hangouts every day at work and I constantly forget to mute the damn mic whenever I'm on a call but not participating on it actively or just waiting for my turn to speak.
I created this little blocklet that hopefully will help me be aware whenever my mic is open so I can mute it and keep things professionally :)

## Screenshots

![micc_alt](https://cloud.githubusercontent.com/assets/394089/6995546/6bddf82c-db25-11e4-8081-96101f4a7921.png)
![mico](https://cloud.githubusercontent.com/assets/394089/6995547/6be11034-db25-11e4-9b59-bdfc06f1181f.png)
![mico_alt](https://cloud.githubusercontent.com/assets/394089/6995548/6be340e8-db25-11e4-9379-075b8aad51eb.png)
![micc](https://cloud.githubusercontent.com/assets/394089/6995549/6be567b0-db25-11e4-85be-3ccbd91b22ce.png)

I already ship two variants of the mics shown - also the colors can be customized too.

**Fonts utilized:**
i3: _font pango:Terminus 9_  (frames, dialog boxes, status bar)
Eye candy: _Font Awesome_


## Code
Relevant **~/.config/i3blocks/config** stuff:
```bash
...
command=~/.config/i3blocks/blocklets/$BLOCK_NAME
[mic]
color=#FFFFFF
interval=20
...
```

**~/.config/i3blocks/blocklets/mic**:
```bash
#!/bin/bash
# Copyright (C) 2015 Martín Cigorraga <archlinux.us: msx>

# This program is free software: you can redistribute it and/or modify
# it under the terms of the Affero GNU General Public License as published
# by the Free Software Foundation, either version 3 of the License, or
# (at your option) any later version.

# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
# GNU General Public License for more details.

# You should have received a copy of the GNU General Public License
# along with this program.  If not, see <http://www.gnu.org/licenses/>.


# Check mouse event
case $BLOCK_BUTTON in
    3)
	#/usr/bin/amixer set Capture toggle &>/dev/null  # AlsaMixer
	/usr/bin/pactl set-source-mute 1 toggle  # PulseAudio
	;;
esac


# Determine mic's state
#amixer get Capture | grep -q "off" && [[ $? -eq 0 ]] && state="off"  # If you use AlsaMixer
pactl list sources | grep -q "Mute: yes" && [[ $? -eq 0 ]] && state="off"  # If you rather go with PulseAudio


# Toggle mic's state
case $state in
    off)
	echo " muted"
	echo ""
    ;;
    *)
	echo " OPEN"
	echo ""
	exit 33
    ;;
esac
```

### Features
* Avoids possibly mistakes when you are unaware the mic is open :+1: 
* Lets you toggle MUTE state with a right-click.
* The script reads mic's state every 20 seconds (default) so if you set the mic state using AlsaMixer or similar app the change will be reflected on next refresh.
* I ship the script ready to use with AlsaMixer and PulseAudio (default), you can toggle which backend you prefer by simply toggling the appropriate lines.
* If you happen to sometimes be faraway as I am, you will probably choose to use the bigger alert. However as everything is in plain text you can customize anything to your liking.

### Requirements
###### For toggling mic's state:
* _**amixer**_ (AlsaMixer)
* _**pactl**_ (PulseAudio)

###### Eye candy:
* _**Font Awesome**_, get it here: https://fortawesome.github.io/Font-Awesome/cheatsheet/
* _**Terminus**_ font (probably already shipped in your distro's repositories)

That's all for now, I hope **mic** will be useful for someone else.
_Any ideas/critics on how to improve this circus is welcome (in fact I would love to know about them)_.

_by [msx](https://github.com/msx)_

# Youtube Downloader

![Example downloading youtube video](https://cloud.githubusercontent.com/assets/1966710/7052700/d5022f94-ddf5-11e4-81f0-f9d934ad6a1d.gif)

Setup instructions at the [youtubed project page](https://github.com/kb100/youtubed)

_by [James Murphy](https://github.com/kb100/)_

# TekSavvy Bandwidth Monitor

If you did not know, TekSavvy has a customer API available with a portal account. Register for your portal account at https://myaccount.teksavvy.com/. Once you have one, create an API key `My Account > API Key Management`.

The following code will display your current month's bandwidth used. It depends on jq, a tool that I would strongly suggest you have going forward. It's a JSON parser for the command line. If you find yourself using sed to parse JSON, slap yourself. Use the right tool for the right job.

`echo "$(curl -sLH 'TekSavvy-APIKey: ### API KEY ###' 'https://api.teksavvy.com/web/Usage/UsageSummaryRecords' | jq '.value[-1:][].OnPeakDownload')/300GB"`

#NetStatus

![](http://s4.postimg.org/79697xqk9/2015_07_16_212005_128x22_scrot.png)
```` ini
[NetStatus]
command=ping -c 1 google.com &> /dev/null && echo -e "Internet: $tecreset Connected" || echo -e "Internet: $tecreset Disconnected"
color=#00FF00
interval=7200

````

by [CirrusUK](https://plus.google.com/113913784152698409714/posts)