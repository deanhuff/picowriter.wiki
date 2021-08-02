- 21-08-01 - The pico development environment is alive.
  - USB Host for USB keyboard input sample is working
    - Keyboards with hubs don't work, this will wait until tinyusb implements support
  - Serial UART for STDIN/STDOUT debug is working
  - VBUS power is working (powers pico and USB host interface)
  - SWD debug ports are working (handles debugging, deployment and resets)

- 21-08-02 - Hardware is on order, still researching how many devices can be driven from the pico
  - DS3231 Realtime Clock module
  - 2.9" E-Ink Display HAT - SPI interface, partial updates supported.
    - this is a small proof of concept screen, the actual screen will be much larger
  - Not yet ordered, still researching
    - wifi module AirLift FeatherWing ESP32 looks promising
    - need to source bluetooth HID receiver for bluetooth keyboards
    - battery module, also, how to handle charging??
  - Waveshare 2.9" display arrived, demo code is downloaded and running on the pico.

