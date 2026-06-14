GUI extensions for the reMarkable epaper tablet
===============================================

These extensions use XOVI and qt-resource-rebuilder (QRR) to provide small improvements and add some features to the graphical user interface of the reMarkable (xochitl).

### Repository structure

QMD files need to be obsfuscated for each OS version specifically to be distributed. Therefore these files are _not_ found on the main branch, but on the branch corresponding to the current firmware version of your tablet. Follow the links in the compatibility table.

## Installation

First, install XOVI and qt-resource-rebuilder via [reManager](https://github.com/rmitchellscott/reManager). Then use the File Browser under the Utilities tab to upload individual .qmd files to `/home/root/xovi/exthome/qt-resource-rebuilder/`.

## Extensions

### quick-temperature-reading

Adds the current temperature in degrees Celcius, as determined by the sensor under the device's screen, into the quick settings panel. This temperature might be elevated due to body heat or if your tablet has been in heavy use or sitting in the sun. It is updated once each time quick settings are opened.

## Compatibility

Additional extensions and software versions will be added over time.

<!-- compat:begin -->
| Firmware version | Supported extensions |
| ---------------- | :-----------------------: |
| 3.24             | [quick-temperature-reading](../../tree/3.24/quick-temperature-reading/) |
| 3.26             | [quick-temperature-reading](../../tree/3.26/quick-temperature-reading/) |
<!-- compat:end -->
