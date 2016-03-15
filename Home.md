## Notes on design

Client code (e.g. Processing Sketches) calculates what it wasnts to render, and talks over the network to an OPC server. `fcserver` is the one that sits on top of Fadecandy hardware. Another server is `gl_server` from the openpixelcontrol project itself, which is useful as a simulator.

## Types of sketches

There are a few different types of sketches:

* Sample from screen, e.g. `dream_all`. Here, we render to the screen, and pixels sample from the screen.
* Direct to pixel, e.g. `pixel_test`. Set pixel colour, then render to screen just so we can see it's working alright.

## lsdome-lib

Library with general purpose functions.