

# Mini Web Radio 3

Originally designed as a charity project, the MWR is a simple internet radio based on the ESP32 microcontroller. [Version 2](https://github.com/AllanGallop/mini-web-radio-2) builds upon the [original project](https://github.com/AllanGallop/mini-web-radio) introducing stereo audio, supporting multiple channels and utilises a custom PCB with (mostly) surface mount components. Version 3 introduces a better audio design, USB-C capability and mordernised power management.

> Be warned, This project is still in the prototype phase

> 5Ghz wi-fi compatible via [backpack](https://github.com/AllanGallop/mini-web-radio-5ghz-backpack) 

## Hardware

### Core hardware Components

* Expressif ESP32-S3 (or similar dual core variant)
* Texas Instruments PCM5102APWR audio stereo dac
* NXP TDA1308 Class AB Stereo headphone driver
* PEC12R - 12 mm Incremental Encoder
* MCP73831 Lithium battery charger

### Schematic

![Schematic](.github/images/schematic.jpeg)

## Construction

### PCB

The PCB can be produced and assembled by a fabrication service such as JLCpcb, who are also able to source a marjority of the parts. Alternatively you can fabricate the PCB and acquire / assemble it yourself. Regardless of which method chosen you will need to solder on the through-hole components yourself.. fortuently this is just the rotatry encoder and the pin headers so only minimal soldering skills are required.

All construction files, including a BOM / CPL are provided in the [pcb](pcb/) directory. Additional parts needed to complete the build are maintained in a [seperate file](pcb/additional_parts.txt).

[<img src=".github/images/board_layout.png" height="200" width="300"/>](.github/images/board_layout.png)


__Component Placement__

The JLCpcb assembly tool sometimes misaligns components (especially if a part is substituted) so make sure parts line up with fidicual markers on the PCB.

### Case

The case is 3D printed, as above this can be done by a fabrication service if you do not own a printer. 

> Consider asking your local makerspace about 3D printing!

### Firmware

The firmware is provided in the [firmware](firmware/) directory. You will need [PlatformIO](https://platformio.org/) to build and upload it.

> Raise an issue if you would prefer an Arduino IDE version... or PR one yourself

## Operation

### Controls

The radio is designed to be easy to use, there is only one control!

* Push dial to switch it on
* Hold dial to switch it off
* Push dial while running to change channel
* Twist dial to change volume

### Status Light

| Colour | Description |
|:---|---:|
| Blue | Waiting for network |
| Green | Running - Battery Good |
| Amber | Running - Battery Reasonable |
| Red | Running - Battery Low |
| Off | Radio Off / Standby |


## Configuration

> **Use SPIFF Files** </br> Alternatively you can enter configuration details directly into the configuration files (host, ssid, pass, url) located in the _data_ directory, this is preferred when mulitiple units require setup. 

### Multiple URL's
Multiple station URL's can be entered, there should be **one** url per line. The following streams are supported:

* MP3 / M3U
* M3U8
* AAC
* FLAC
* OPUS
* OGG

## Finding URL's
There are lists available online, such as this one, however if you are unable to locate the stream URL of a preferred station I suggest locating the website in which the stream can be listened from, opening your browsers dev tools (usually F12), selecting the _Network_ and finally filter the list be 'Media' types. You may need to reload the page and start/stop playback for it to show up.

![Schematic](.github/images/find_a_stream_ff.png)
