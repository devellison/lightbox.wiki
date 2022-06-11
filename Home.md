The Lightbox project is an experimental photography box made to help examine new subjects for computer vision.  It's essentially a photography box with automated UV, IR, and RGBW lighting coupled with 1 or more cameras with 1 or more filters. I've built a prototype system, and am in the process of bringing it up the first time. I'll be documenting it as I solidify designs and code.

Right now, for hardware it's using:
- [Adafruit Feather RP2040 ](https://learn.adafruit.com/adafruit-feather-rp2040-pico/pinouts)
- A gutted [Neewer Photo Studio Box](https://www.amazon.com/gp/product/B08QRHXC92)
- [Relay boards](https://www.amazon.com/gp/product/B08PP8HXVD)
- [IR LED strips](https://www.amazon.com/gp/product/B09SHR3L4L)
- [Arducam (IR LEDs removed, IRCUT hardwared to a relay)](https://www.amazon.com/gp/product/B0829HZ3Q7)
- [Adafruit UV Neopixels](https://www.adafruit.com/product/3851)
- [Adafruit RGBW Neopixels](https://www.adafruit.com/product/2832)
- [Clicky buttons](https://www.adafruit.com/product/1010)
- [Breadboard](https://www.adafruit.com/product/64)
- Lots of wires.
- [USB hub](https://www.amazon.com/gp/product/B00JX1ZS5O)
- [12V/USB battery](https://www.amazon.com/gp/product/B00ME3ZH7C)
- [Power supply](https://www.amazon.com/gp/product/B07MXXXBV8)
- [12V pigtails](https://www.amazon.com/dp/B072BXB2Y8)
... and probably some assorted mounting hardware.

I also have some various filters and optics I'm planning to incorporate as I progress.

Embedded-wise, I've built a basic interface for all the hardware in [CircuitPython](https://learn.adafruit.com/welcome-to-circuitpython/what-is-circuitpython) that allows the lights and IR-cut filter to be controlled via the Feather. That's all in [./firmware](https://github.com/devellison/lightbox/tree/main/firmware).

Currently my main focus is on [ZebralCam](https://github.com/devellison/lightbox/tree/main/camera), a library for camera handling for Win32 and Ubuntu, because OpenCV's camera control has frustrated me a few times in systems I didn't have an SDK for.
