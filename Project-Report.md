This repository contains my work for the midterm project for ECE 387 (Embedded Systems) at Miami University.

For this project, I interfaced an HM-11 Bluetooth 4.0 LE chip with an Arduino Uno Rev3 and wrote a C library to make this interfacing easier.  I also created a demonstration system that uses commands sent via Bluetooth from my phone to control LEDs and an LCD display.

## Table of Contents

- [The Chip](#the-chip)
- [The Library](#the-library)
  - [Configuration Functions](#configuration-functions)
  - [Data I/O](#data-io)
  - [Interrupt Service Routine](#interrupt-service-routine)
  - [Other Minor Features](#other-minor-features)
- [The Demonstration](#the-demonstration)
- [Other Resources](#other-resources)

## The Chip

The specific chip that I worked with was the [DSD Tech HM-11 module](https://www.amazon.com/gp/product/B07CHNJ1QN), and I was able to buy it off of Amazon for around $10.  The datasheet for my specific chip can be found [here](https://drive.google.com/file/d/1XJQznN6fPFQqAoTVqZh06vhbJ7eF0VFu/view).  The HM-11 shares a datasheet with the HM-10, so some AT codes and functionality listed are not available on the HM-11 (these differences are noted in the datasheet, so any command not explicitly listed as unavailable on the HM-11 should work).

The fact that the HM-10 and HM-11 share a datasheet, pin configuration, and AT commands means that the HM-10 should be compatible with this library as well, but I have not tested it.

## The Library

Since I was interested in how the chip worked, I did not look for any existing libraries and instead created my own.

My library consists of three main components:
- The configuration functions (for performing initial configurations on the Bluetooth module)
- The data I/O functions (for bytes, strings, and 16- and 32-bit integers)
- The interrupt service routine for managing UART I/O and timings

### Configuration Functions

The specialized configuration functions implement several of the most useful HM-11's `AT` commands as functions.  There are two functions used internally by the other configuration functions (`bt_sendATCommand()` and `bt_sendATQuery()`) that can also be used to send any other AT command found in the HM-11 datasheet if necessary.  All configuration functions provide feedback on success or failure via their return values, and they handle both failures on the library side and failures where the Bluetooth module does not respond appropriately to the command (most commands expect a response beginning with `OK`).

### Data I/O

The data I/O functions allow sending basic bytes back and forth, but they also allow sending more complex data types such as strings and multi-byte integers (specifically 16- and 32-bits).  On top of these read/write functions, several functions are provided to query the connection status of the Bluetooth module and the availability of data in the UART input buffer.

### Interrupt Service Routine

The third component of the library is the interrupt service routine, which contains the UART read/write logic as well as other status-checking functionality and timing utilities.  This [GitHub repository](https://github.com/blalor/avr-softuart) was used as the starting point for the ISR code and UART implementation, but I modified it to add functionality and to make the variable, constant, and function names more intelligible.

One piece of major added functionality is the state-checking logic that allows users to determine if a remote device is connected to the Bluetooth module.  I used the Bluetooth module's `STATE` pin to do this, as it toggles between high and low every half-second when disconnected, and remains continuously high if connected (the module sends `OK+CONN` and `OK+LOST` on connection/disconnection, but this is not re-sent when the Arduino is reset without resetting the connection, so the `STATE` pin is the only reliable way to determine connectivity).  The library queries the `STATE` pin every quarter-second to verify that the pin has not been low in the past second, which would indicate that there is no remote device connected (if it hasn't been low, we can assume that a device is connected).

Connection state change handlers were also added, so users can define code blocks to run when a device is connected to or disconnected from the module.

Finally, two timing utilities were added.  The first provides a millisecond counter that is used internally by other functions to add non-blocking timed delays (e.g. the configuration functions wait after sending a command to allow the module to update necessary values).  This differs from standard delay functions (like `_delay_ms()`) because it allows for passive checks within loops (instead of just blocking program operation), so that other conditions can also break out of the loop to continue the program.

The second allows the library to detect consecutive bytes on the UART stream.  This is necessary because the responses from the Bluetooth module do not have a terminating character (like `\r` or `\n`), and they can have variable length.  The only way to determine when a "packet" has ended is to wait until no more bytes are received for a set amount of time.  The ISR contains code to perform these checks to allow the library to determine when this time limit has been exceeded.  This is used for both the configuration functions and for the `bt_readString()` function, preventing these functions from blocking if a timeout occurs and no other delimiting or terminating character has been found.

### Other Minor Features

In addition to the major components above, the following minor features have been included:
- Fully configurable pins, baud rate, and timer configuration (though timer interrupt values are determined internally based on baud rate and CPU frequency)
- Configurable timeout delays for UART input
- Toggles for connection/disconnection handlers (so they can be disabled if they aren't needed)
- Toggles for both configuration functions (which can free ~3KB of flash memory if not needed) and complex read/write functions (which can free ~1KB of flash memory if not needed) so that flash memory space can be freed up if these specific features are not required by a program

## The Demonstration

My demonstration system included two LEDs (one green and one blue) and an LCD display (16 characters on 2 lines).  I used an Android app called [*BLE Scanner*](https://play.google.com/store/apps/details?id=com.macdom.ble.blescanner&hl=en_US&gl=US) to send the commands to the Arduino, and I used a level shifter I already owned that is made by Digilent ([PMod LVLSHFT](https://digilent.com/shop/pmod-lvlshft-logic-level-shifter/)) to provide the 5V to 3.3V conversion (and vice versa).

The system implements 4 different commands to control the LEDs, and any string not recognized as an LED command is printed to the LCD display.  The four commands are:
- `blue on` - turns the blue LED on
- `blue off` - turns the blue LED off
- `green on` - turns the green LED on
- `green off` - turns the greed LED off

This diagram shows how I wired the Arduino to the LEDs, the LCD, and the Bluetooth module (via a level shifter).

**TODO: Circuit Diagram**

This [video](https://youtu.be/uwxRCfD2tco) illustrates the operation of the demo system.  Since I was unable to record my phone sending the commands, the command strings being sent are included at the top of the video.

## Other Resources

The full documentation for the library can be found [here](./Documentation), with specific function parameter or return value information in the function documentation within the [header file](../blob/master/lib/bluetooth.h) itself.

Additionally, example code for various use cases can be found [here](./Tutorials).

