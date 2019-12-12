FF OSD will work well straight out of the box on many systems. However,
a configuration menu is available for tweaking OSD position and
adapting to different video circuitries:
1. Pick a [**Configuration Method**](#configuration-methods)
2. Adjust the available [**Configuration Options**](#configuration-options)

## Configuration Methods

There are several ways to access the configuration menu:
- [Serial Console](#serial-console)
- [Amiga Keyboard](#amiga-keyboard)
- [Gotek Buttons](#gotek-buttons)
- [Rotary Encoder](#rotary-encoder)

### Serial Console

The connection method is the same as for [firmware
programming](Firmware-Programming). If FF OSD is connected to your
Gotek's power then you must not connect your serial adapter's **5V**
wire.

Use a terminal program such as PuTTY or Python's miniterm utility to
connect at 115200 baud, 8 data bits, no parity, and 1 stop bit. Press
the FF OSD reset button to view the current configuration and the
serial key bindings:
- **Space** = Select
- **O/P** = Prev/Next

One advantage of serial configuration is that it can be done
immediately after programming, before
installing FF OSD into your host machine.

### Amiga Keyboard

If you have connected FF OSD to your
[Amiga keyboard](Hardware-Connections#amiga-keyboard) you can use the
keyboard for OSD configuration.

Press **L.Ctrl+L.Alt+Help** to enter the OSD menu. The usual key bindings
now operate:
- **L.Ctrl + L.Alt + Left Arrow** = Prev
- **L.Ctrl + L.Alt + Right Arrow** = Next
- **L.Ctrl + L.Alt + Up Arrow** = Select

### Gotek Buttons

If you have connected to your FlashFloppy Gotek using the custom
protocol (ie. pins **A0-A1** are jumpered) then you have access to
OSD Configuration via the FlashFloppy eject menu.
1. Eject the currently mounted disk image
2. Select and confirm the option *Configure FF OSD*
3. Your Gotek buttons and/or rotary encoder are now passed through to
   FF OSD until you power off, or eject your USB drive or SD card.

### Rotary Encoder

**Note**: This option is unavailable if **A0-A1** are jumpered for the
custom OSD protocol. Instead you can use your
[Gotek buttons](#gotek-buttons)

See the encoder pins labelled below, and connect
as follows:
- CLK = **A0**
- DT = **A1**
- SW = **A2**
- GND = **G**

If the encoder operates backwards to what is expected, swap the
CLK and DT wires.

![Rotary Encoder](assets/rotenc.png)

## Configuration Options

Move between the available configuration options by pressing the **Select**
button or key. Use **Prev** and **Next** to adjust the currently selected
value.

Although configuration values have immediate effect, do not worry if you
mess something up: Configuration is not permanently stored until you
explicitly **Save** it in the final configuration step.

If you accidentally **Save** a bad configuration, you can reset to
Factory Defaults by placing a jumper across **A1-A2** and reset
or power cycle FF OSD.

The available configuration options follow.

### Banner

Displays the FF OSD firmware version. Press **Select** to skip to the
first configuration option.

### Sync Polarity

Adjusts whether CSYNC (or HSYNC/VSYNC) are Active **High** **Low** or **Auto**
signals. 
The default (Active Low) is common for PAL/NTSC video.
VGA typically uses Active High sync pulses.
Auto will attempt to detect the sync polarity

### Pixel Timing

Adjusts the horizontal size of the picture to suit PAL/NTSC **15kHz** or **VGA**.
**15kHz** uses a pixel clock of 9MHz for both SPI1 and SPI2 outputs
**VGA** uses a pixel clock of 18MHz with SPI1 and 36MHz with SPI2
**Auto** will attempt to determine it based on the current computer display

### Display Height

Select the vertial size of the OSD.
**Double** Uses line doubling to stretch the display to 2x normal.
**Normal** Doesn't

### Display Enable

FF_OSD can drive the RGB colour pin with a simple resistor from the SPI output pin.
If you want to use an external video buffer or switcher PA15 is used to enable it.
This is especially useful if you need a stronger video drive than the STM32 
is capable of or if you want to drive the Red and Blue components for a darker
background.
**None** is the default
**PA15 Act.LOW** is used for driving an 74HC540 or 74HC125
**PA15 Act.HIGH** is used for driving a 74HC126
NOTE: a change of this option requires a **SAVE+RESET** to take effect

### Display Enable

FF_OSD can output its video data on one of 2 output pins.
**PB15/SPI2** is the default video output pin
**PA7/SPI1** is an alternate video output pin that support hiher resolution VGA mode
NOTE: a change of this option requires a **SAVE+RESET** to take effect

### Horizontal Offset

Adjusts horizontal position of the OSD.
This can also be altered real time with an amiga keyboard **L.Ctrl+L.Alt+A or D**

### Vertical Offset

Adjusts vertical position of the OSD.
This can also be altered real time with an amiga keyboard **L.Ctrl+L.Alt+W or S**

### LCD Rows and Min./Max. Columns

**Note:** These options are skipped when using the custom FF protocol.

Select number of rows, and min/max number of columns. The default
number of display columns is the configured minimum until the host
sends data for a higher column, at which point the display is
incrementally extended, up to the configured maximum.

### Save / Save+Reset / Use / Discard / Factory Reset

You can select whether to:
- **Save** the new configuration to Flash
- **Save+Reset** save to Flash and reset FF_OSD
- **Use** the new configuration only until power is turned off
- **Discard** the new configuration and return to previous
- **Factory Reset** to factory defaults (this is saved to Flash)
