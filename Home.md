The Lightbox project is an experimental photography box made to help examine new subjects for computer vision.  
It's essentially a photography box with automated UV, IR, and RGBW lighting coupled with 1 or more cameras 
with 1 or more filters. I've built a prototype system, and am in the process of bringing it up the first 
time. I'll be documenting it as I solidify it.

Right now, for hardware it's using:
- [Ai-Thinker ESP32-CAM board](http://www.ai-thinker.com/pro_view-24.html)
  (You can find these cheap on Amazon and similar sites)
- [Adafruit AW9523 GPIO Expander](https://www.adafruit.com/product/4886)
- [Adafruit 4-Channel I2C-safe Bi-directional Logic Level Converter](https://www.adafruit.com/product/757)
- Custom test box
- [Relay boards](https://www.amazon.com/gp/product/B08PP8HXVD)
- [IR LED strips](https://www.amazon.com/gp/product/B09SHR3L4L)
- [Adafruit UV Neopixels](https://www.adafruit.com/product/3851)
- [Adafruit RGBW Neopixels](https://www.adafruit.com/product/2832)
- [Clicky buttons](https://www.adafruit.com/product/1010)
- [Breadboard](https://www.adafruit.com/product/64)
- Lots of wires.
- [USB hub](https://www.amazon.com/gp/product/B00JX1ZS5O)
- [12V/USB battery](https://www.amazon.com/gp/product/B00ME3ZH7C)
- [Power supply](https://www.amazon.com/gp/product/B07MXXXBV8)
- [12V pigtails](https://www.amazon.com/dp/B072BXB2Y8)
... and assorted hardware.

I also have some various filters and optics I'm planning to incorporate as I progress.

This will probably become a custom PCB that you drop modules into, although what stays as modules and what is included in the board design is TBD.

Embedded-wise, I've built firmware for an ESP32-CAM using [Espressif's ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/index.html) framework.
The firmware supports a set of commands via USB-Serial or HTTP and can stream video in a rudimentary manner.
It also provides a basic website for testing / configuration.

This is still actively under development, but the camera can now be opened with Zebral's CameraHttp class.
