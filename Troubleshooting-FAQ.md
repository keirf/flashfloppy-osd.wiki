
## Gotek

- **Updated FF OSD, and my Gotek will only display 'FF Update Flash'**
  - FlashFloppy is stuck in its update bootloader
  because you have not disconnected the legacy Gotek-button pins
  **A3-A5**. These connections are no longer needed, nor supported,
  and should be removed.

- **Updated FlashFloppy, and my Gotek will not display anything**
  - A change to the I2C protocol requires you to also update FF
  OSD to the latest version.
