# Features

## [Examples](https://github.com/cnlohr/ch32v003fun/wiki/Examples) using ch32v003fun (not as many as using the HAL)
## minichlink
"minichlink" programmer/debugger software which can use
  * The [WCH CH-Link]() with libusb, for cross-platform use
  * An STM32F042 Programmer, the [NHC-Link042]()
  * An ESP32S2 Programmer, the [esp32s2-funprog](https://github.com/cnlohr/esp32s2-cookbook/tree/master/ch32v003programmer)
  * The official [WCH Link-E] Programmer.

## Standalone libgcc
An extra copy of libgcc so you can use unusual risc-v build chains, located in the `misc/libgcc.a`.
## Single file header/source
ch32v003fun.[h,c] -- single self-contained source file and header file for compling apps for the ch32v003.

## [Fast debug printf](
With some programmers/debuggers, the ability to "printf" back through the link for debugging.
## A demo bootloader.

### In Progress:
* Other programmer support (ESP32-S2 works, currently)
* OpenOCD-compatible build for `minichlink`.
* Full-chip-write for faster flash.
* Support for `NHC-Link042`
* More demos!

## A fast "printf" debug over the programming interface.

And by fast I mean very fast. Typically around 36kBytes/sec. 

```
./minichlink -T | pv > /dev/null
Found ESP32S2 Programmer
 536KiB 0:00:15 [36.7KiB/s] [        <=>                     ]
```

You can just try out the `debugprintf` project, or call `SetupDebugPrintf();` and `printf()` away.