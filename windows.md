# Windows

Most of the development and debugging of `usqlite` is first done on [**Windows**](https://github.com/micropython/micropython/blob/master/ports/windows/README.md#building-using-ms-visual-studio-2013-or-higher) using [**Visual Studio 2022**](https://visualstudio.microsoft.com/vs/) before cross compilation for other hardware such as the Raspberry Pi Pico.

`usqlite.props` is included in the source code as a convenience for inclusion in the Visual Studio project file `micropython.vcxproj`. 

To include `usqlite.props`, edit `micropython.vcxproj` in a text editor and add the following along side the other ```<Import.../>``` elements:

```xml
<Import Project="$(PyBaseDir)\..\modules\usqlite\usqlite.props"/>
```
