# Raspberry Pi Pico

[[https://micropython.org/resources/micropython-media/boards/PICO/rp2-pico.jpg]]

The typical method of compiling `usqlite` for the [Raspberry Pi Pico](https://www.raspberrypi.com/documentation/microcontrollers/raspberry-pi-pico.html) is to use the `USER_C_MODULES` parameter with `make`.

e.g. Compiling on a Linux system targeting the Raspberry Pi Pico with a project root folder in the home directory named `pico`

```sh
cd ~/pico/micropython/ports/rp2
make submodules
make clean
make USER_C_MODULES=~/pico/modules/micropython.cmake
```