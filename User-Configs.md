This is the definitive screenshots and configs resource. Love your setup? Share
it with the community!

#unixbhaskar(Click on the screenshot lead you to the config script)

[![unixbhaskar](https://i.imgur.com/z8PA3Lv.png)](https://github.com/unixbhaskar/AdminScripts/tree/master/i3-scripts)


# icemodding

[![icemodding](http://dotshare.it/public/images/uploads/1537.png)](https://github.com/icemodding/i3)

```ini
#[microphone]
#label=
#interval=5
#command=~/.config/i3/scripts/microphone.sh

[Weather]
command=~/.config/i3/scripts/weather3.sh "san-miguel-de-tucuman"
interval=1800
color=#c9c9ff
#border=#535353

[audio]
label=
interval=once
command=~/.config/i3/scripts/audio1.sh
color=#f19950

[memory]
label=
separator=false
interval=1
command=/usr/lib/i3blocks/memory
color=#dfe3ee

[memory]
label=
instance=/usr/swap
separator=true
interval=10
color=#7ea1a5

[disk]
label=
#instance=/mnt/data
interval=30
separator=false
color=#d9534f

[disk]
label=
instance=/mnt
interval=30
separator=true
color=#ffff00

[cpu_usage]
label=
command=/usr/lib/i3blocks/cpu_usage
interval=1
#min_width=CPU:100.00%
separator=true
color=#00ff7f

[temperature]
#label=TEMP
label=
interval=10
command=/usr/lib/i3blocks/temperature
#color=#8caba8
color=#dcedc1
separator=true

[iface]
label=
instance=wlp4s0
color=#00FFFF
interval=10
separator=true
color=#adff00

[bandwidth]
label=
instance=wlp4s0
interval=1
color=#83d0c9

[time]
command= date '+%d/%m/%Y %H:%M'
label=
interval=1
```

*By [icemodding](https://github.com/icemodding/)*


# dikiaap

[![dikiaap](https://files.dikiaap.id/img/dotfiles/i3.png)](https://github.com/dikiaap/dotfiles)

```ini
color=#f3f4f5
separator_block_width=15
markup=none

[volume-pulseaudio]
command=~/.local/src/i3blocks-contrib/volume-pulseaudio/volume-pulseaudio
interval=1
signal=10
LONG_FORMAT="${SYMB}${VOL}%"
SHORT_FORMAT="${SYMB}${VOL}%"
DEFAULT_COLOR="#f3f4f5"
USE_ALSA_NAME=1

[ram]
command=echo -n "  "; ~/.local/src/i3blocks-contrib/memory/memory | grep -E -o '[0-9]+.[0-9]?G'
interval=30

[disk-home]
command=echo -n "  "; df -h -P -l "$HOME" | awk '/\/.*/ { print $3; exit 0 }'
interval=30

[time]
command=echo -n "  "; date '+%a, %d %b %H:%M'
interval=5
```

*By [dikiaap](https://github.com/dikiaap/dotfiles)*

# kb100

[![kb100](https://cloud.githubusercontent.com/assets/1966710/5152729/124c3d00-71c6-11e4-9330-e3a0cf4f6ab7.png)](https://cloud.githubusercontent.com/assets/1966710/5152729/124c3d00-71c6-11e4-9330-e3a0cf4f6ab7.png)

```ini
No Config...
```

*By [kb100](https://github.com/kb100)*

# Nycroth

[![Nycroth](http://i.imgur.com/XO0Kcw3.png)](http://i.imgur.com/XO0Kcw3.png)

```ini
full_text=
align=center
color=#586e75
separator=false
separator_block_width=7
markup=pango

[separator]

[mic]
separator_block_width=4
full_text=
command=$XDG_DATA_HOME/i3blocks/mic
color=#d33682
interval=once
signal=12

[volume]
full_text=
label=
command=$XDG_DATA_HOME/i3blocks/volume 3dB
color=#d33682
interval=once
signal=12

[mpd]
full_text=
instance=naYUGgDyP00dNqoq42xorUnjWXlHd1r
command=$XDG_DATA_HOME/i3blocks/mpd
color=#d33682
interval=5

#[separator]
#
#[roman.7074131337.net]
#separator_block_width=2
#full_text=<span size='large' color='#dc322f'></span>
#interval=99999
#
#[athena.7074131337.net]
#separator_block_width=2
#full_text=<span size='large' color='#b58900'></span>
#interval=99999
#
#[icarus.7074131337.net]
##separator_block_width=2
#full_text=<span size='large' color='#859900'></span>
#interval=99999

#[separator]
#
#[wireless]
#label=
#instance=wlp3s0
#command=$XDG_DATA_HOME/i3blocks/iface
#color=#00FF00
#interval=30

[separator]

[teksavvy]
label=TekSavvy:
command=echo "$(curl -sLH 'TekSavvy-APIKey:' 'https://api.teksavvy.com/web/Usage/UsageSummaryRecords' | jq '.value[-1:][].OnPeakDownload')/300GB (+$(curl -sLH 'TekSavvy-APIKey:' 'https://api.teksavvy.com/web/Usage/UsageRecords?$skip=56' | jq '.value[-1:][].OnPeakDownload')GB)"
color=#839496
interval=once

[separator]

[ethernet]
label=
instance=enp3s0
command=$XDG_DATA_HOME/i3blocks/iface
color=#859900
interval=30

#[separator]
#
#[battery]
#label=
#command=$XDG_DATA_HOME/i3blocks/battery
#color=#FFFFFF
#interval=30

[separator]

#[calng]
#full_text=<span color='#ffb0b0'></span> <span color='#268bd2'></span> <span color='#268bd2'></span>
#interval=99999

[datetime]
command=date "+%Y<span color='#586e75'>年</span>%m<span color='#586e75'>月</span>%d<span color='#586e75'>日</span> %H<span color='#586e75'>:</span>%M<span color='#586e75'>:</span>%S"
color=#ffffff
interval=5

[rss]
separator_block_width=3
full_text=
command=~/bin/rss i3blocks
color=#cb4b16
interval=1800

[email]
separator_block_width=3
full_text=
command=~/.local/share/i3blocks/mutt
color=#cb4b16
interval=once
signal=10

```

*By [Nycroth](https://github.com/Nycroth)*

# nim-

[![nim-](http://i.imgur.com/lPDNdJq.gif)](http://i.imgur.com/lPDNdJq.gif)
Using i3-gaps with the i3blocks gaps branch.

```ini
No Config...
```

*By [nim_](https://github.com/nim-)*

# zacorich

[![zacorich](https://cloud.githubusercontent.com/assets/1131036/6652246/65f66b16-ca71-11e4-8c56-b0dd26fa56f1.png)](https://cloud.githubusercontent.com/assets/1131036/6652246/65f66b16-ca71-11e4-8c56-b0dd26fa56f1.png)
[![zacorich](https://cloud.githubusercontent.com/assets/1131036/6652302/287012b8-ca73-11e4-9f77-05ae8c3df977.png)](https://cloud.githubusercontent.com/assets/1131036/6652302/287012b8-ca73-11e4-9f77-05ae8c3df977.png)

```ini
No Config...
```

*By [Zacorich](https://github.com/zacorich)*

# msx
[![msx](https://cloud.githubusercontent.com/assets/394089/6998942/2aa4a5d2-dbc9-11e4-9cf4-5f50e3e60170.png)](https://cloud.githubusercontent.com/assets/394089/6998942/2aa4a5d2-dbc9-11e4-9cf4-5f50e3e60170.png)

```ini
No Config...
```

*By [msx](https://github.com/msx)*

# nixpower

[![nixpower](https://raw.githubusercontent.com/Nixpower/i3blocks-config/master/ScreenshotOfCurrentLayout.png)](https://raw.githubusercontent.com/Nixpower/i3blocks-config/master/ScreenshotOfCurrentLayout.png)

```ini
No Config...
```

*By [nixpower](https://github.com/Nixpower)*