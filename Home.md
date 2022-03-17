This library allows AVR-compatible C code to interface with the [HM-11 Bluetooth 4.0 BLE chip](https://www.amazon.com/gp/product/B07CHNJ1QN) via UART.  It provides:
- A software UART implementation to provide serial communication to/from the HM-11 module
- Functions to determine data availability and device connection status
- Functions for HM-11 module configuration (such as setting module name, PIN code, etc.)
- Basic I/O functions for transmitting bytes, as well as advanced I/O functions for transmitting strings and larger integers

To see the full documentation for the library, visit the [Documentation](./Documentation) page.

To see examples on how to use the library to perform different I/O and configuration actions in code, visit the [Tutorials](./Tutorials) page.

Since this library was produced as part of a midterm project for ECE 387 (Embedded Systems) at Miami University, the midterm project report and demonstration can be found on the [Project Report](./Project-Report) page.