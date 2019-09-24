- [Power and Display Data: Gotek](#power-and-display-data-gotek)
- [Video Sync and Output](#video-sync-and-output)
- [Configuration: Rotary Encoder](#configuration-rotary-encoder)
- [Configuration: Serial Console](#configuration-serial-console)
- [Amiga Keyboard](#amiga-keyboard)
- [Gotek Buttons](#gotek-buttons)

## Power and Display Data: Gotek

Connect to the Gotek display header as described in the [FlashFloppy
wiki][ff_oled] for connecting an OLED display. In place of the OLED
display (or alongside: see below!) you will connect FF OSD as follows
(Signal = Pin):
- SCL = **B6**
- SDA = **B7**
- VCC = **3.3**
- GND = **G**

Also note that SCL (**B6**) and SDA (**B7**) must each be pulled up 3.3v
(**3.3**) via a 4.7k resistor. These two resistors can be soldered in
place on the FF OSD board. Be careful not to allow the resistor legs to
touch other pins!

**Caution:** Do not connect **3.3** to 5v on the Gotek!

**OSD alongside LCD/OLED:** (*FlashFloppy v3.4a and later only*)
Place a jumper across pins **A0-A1**. This
enables a custom I2C protocol supported only by FlashFloppy, giving
an enhanced display and allowing use of an LCD or OLED at the same time
as FF OSD. Dual display requires both FF OSD and the LCD/OLED to be
connected to the Gotek display header, for example by creating splitter
wires to connect each Gotek header pin to the LCD/OLED and to FF OSD. You
may still require the 4.7k pull-up resistors on **B6** and **B7**.

## Video Sync and Output

Connect to the CSYNC and one of Red, Green, or Blue analogue video signals
as follows:
- CSYNC = **A8**
- R,G,B = **B15** (NB. Connect via approx 270-ohm resistor!)

The exact connection points will vary by machine model.
There may be a machine-specific wiki page for connections to your computer
(eg [Amiga](Amiga-Connections)).

In machines with no CSYNC, but which have separate HSYNC and VSYNC, the
sync connections become:
- HSYNC = **A8**
- VSYNC = **B14**

## Configuration: Rotary Encoder

**Optional**: For initial configuration of FF OSD, you may temporarily
connect a rotary encoder.

**Note**: This option is unavailable if **A0-A1** are jumpered for the
custom OSD I2C protocol.

See the encoder pins labelled below, and connect
as follows:
- CLK = **A0**
- DT = **A1**
- SW = **A2**
- GND = **G**

If, in use, the encoder operates backwards to what is expected, swap the
CLK and DT wires.

![Rotary Encoder](assets/rotenc.png)

## Configuration: Serial Console

**Optional**: For initial configuration of FF OSD, you may temporarily
connect a serial console. The connection method is the same as for
[firmware programming](Firmware-Programming). Use a terminal program
such as PuTTY or Python's miniterm utility to connect at 115200 baud,
8 data bits, no parity, and 1 stop bit. Press the FF OSD reset button
to view the current configuration and the serial key bindings.

## Amiga Keyboard

**Optional:** FF OSD and the attached Gotek may be controlled entirely
via Amiga keyboard.  This requires connection to the Amiga's keyboard
serial line as follows:
- KB_DATA = **B3**
- KB_CLOCK = **B4**

These signals can be found at pins 39 and 40 of CIA-A (U7)
on an Amiga 500. Or pins 43 and 44 of CIA-A (U7) on an Amiga 600 or 1200.
**For more details and pictures see the [Amiga page](Amiga-Connections)**.

Now the following key bindings take effect when **L.Ctrl** and **L.Alt**
are held:
- **Left Arrow** = Prev
- **Right Arrow** = Next
- **Up Arrow** = Select
- **Help** = FF OSD Configuration Menu

Keys are forwarded to the Gotek (see [next section](#gotek-buttons)
for wiring) unless in the FF OSD COnfiguration menus.

**L.Ctrl+L.Alt+Return** steals the keyboard: hot keys
will now work without needing to continue holding L.Ctrl and L.Alt. Press
the same three-key combination to release the keyboard back to the Amiga.

## Gotek Buttons

**Optional:** Amiga key presses are forwarded to Gotek buttons when
wired to the Gotek as follows:
- Gotek Prev = **A3**
- Gotek Next = **A4**
- Gotek Select (Jumper JA) = **A5**

Be sure to solder/connect to the STM32-pin side of each button or jumper,
rather than to the ground/GND side.

[ff_oled]: https://www.github.com/keirf/FlashFloppy/wiki/Hardware-Mods#oled-display

