# Unix/Linux (including macOS)

The typical method of compiling `usqlite` for [MicroPython on Unix/Linux systems](https://github.com/micropython/micropython/blob/master/ports/unix/README.md) is to use the `USER_C_MODULES` parameter with `make`.

e.g. Compiling on a Linux system with a project root folder in the home directory named `myproject`

```sh
cd ~/myproject/micropython/ports/unix
make submodules
make clean
make USER_C_MODULES=~/myproject/modules
```