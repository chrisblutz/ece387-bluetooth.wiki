## Table of Contents

- [Library Settings](#library-settings)
  - [Clock, Pin, and Timer Configuration](#clock-pin-and-timer-configuration)
    - [`F_CPU`](#f_cpu)
    - [`BT_RX_*`](#bt_rx_)
    - [`BT_TX_*`](#bt_tx_)
    - [`BT_STATE_*`](#bt_state_)
    - [`BT_TIMER_*`](#bt_timer_)
  - [Functionality Configuration](#functionality-configuration)
    - [`BT_BAUD_RATE`](#bt_baud_rate)
    - [`BT_ENABLE_CONNECTION_HANDLER` and `BT_ENABLE_DISCONNECTION_HANDLER`](#bt_enable_connection_handler-and-bt_enable_disconnection_handler)
    - [`BT_TIMEOUT_MS`](#bt_timeout_ms)
    - [`BT_UART_ENDIANNESS`](#bt_uart_endianness)
    - [`BT_ENABLE_CONFIGURATION_FUNCTIONS`](#bt_enable_configuration_functions)
    - [`BT_ENABLE_COMPLEX_OBJECT_RX_TX_FUNCTIONS`](#bt_enable_complex_object_rx_tx_functions)
- [Configuration Functions](#configuration-functions)
  - [Testing the Connection](#testing-the-connection)
  - [Retrieving the MAC Address](#retrieving-the-mac-address)
  - [Getting/Setting the Name](#gettingsetting-the-name)
  - [Getting/Setting the PIN Code](#gettingsetting-the-pin-code)
  - [Resetting the Configuration](#resetting-the-configuration)
  - [Restarting the Module](#restarting-the-module)
  - [Getting/Setting the Authentication Mode](#gettingsetting-the-authentication-mode)
  - [Other AT Commands](#other-at-commands)
- [UART and I/O](#uart-and-io)
  - [Reading/Writing Bytes](#readingwriting-bytes)
  - [Checking Connectivity](#checking-connectivity)
  - [Blocking Availability](#blocking-availability)
  - [Reading/Writing Complex Types](#readingwriting-complex-types)
    - [Reading/Writing Strings](#readingwriting-strings)
    - [Reading/Writing Integers](#readingwriting-integers)

## Library Settings

All user-configurable settings for the Bluetooth library can be found in `bluetooth_settings.h`.  Each setting (and possible values) are detailed below.

### Clock, Pin, and Timer Configuration

#### `F_CPU` 

This value should be set to the clock speed of the device running the Bluetooth library.  By default, this is set to 16MHz (the clock speed for the Arduino Uno Rev. 3).  This value may also be provided on the command line at compile time, in which case this value in the header file is ignored.

#### `BT_RX_*`

These pin settings determine which pin is used for the UART receiver.  By default, this is set up to pin `PD3` (digital pin `3`).

**Note:** The RX in on the microcontroller side corresponds to the TX pin on the Bluetooth side (since the Bluetooth module "transmits" to the microcontroller "receiver").

#### `BT_TX_*`

These pin settings determine which pin is used for the UART transmitter.  By default, this is set up to pin `PD2` (digital pin `2`).

**Note:** The TX in on the microcontroller side corresponds to the RX pin on the Bluetooth side (since the microcontroller "transmits" to the Bluetooth module "receiver").

#### `BT_STATE_*`

These pin settings determine which pin is used for the Bluetooth module's `STATE` output.

#### `BT_TIMER_*`

These settings determine how the timer is set up for the baud rate clock.  All computation of tick count and timer comparison values is performed internally, so these settings only initialize the prescaler value and the interrupt vectors.

By default, these settings are set up to use `TIMER0` with a prescaler of `8`.

### Functionality Configuration

#### `BT_BAUD_RATE`

This value controls the baud rate for the UART connection to the Bluetooth module.  By default, this is 9,600bit/sec.  The datasheet for the HM-11 contains a list of all supported baud rates, and the appropriate AT command must be used to update the baud rate on the Bluetooth module's side of the UART connection before the library will function correctly under another baud rate.

Also, the library is set up by default to use an 8-bit timer.  Depending on the baud rate chosen, the tick count required to produce it may necessitate a larger timer.  A warning during compilation should appear if this is the case.

#### `BT_ENABLE_CONNECTION_HANDLER` and `BT_ENABLE_DISCONNECTION_HANDLER`

These values control whether the library will run special code blocks when a remote device connects or disconnects from the Bluetooth module (`1` for enabled, `0` for disabled).  By default, these are disabled.

If either of these are enabled, their respective handler must also be defined.  The handlers can be defined as `BT_ON_CONNECTION { /* actions */ }` and `BT_ON_DISCONNECTION { /* actions */ }`.

#### `BT_TIMEOUT_MS`

This value is used when reading consecutive bytes (e.g. in AT command responses where no terminator is used), and it determines how long the library will wait before indicating that no further bytes are available.  The default value is 50 milliseconds.

Setting this value too low may cause problems for configuration commands or other read/write operations, especially if the Bluetooth module does not send all bytes immediately one after another (e.g. if there is a delay between them).

#### `BT_UART_ENDIANNESS`

This value determines how integer values are read off of the UART connection.  If the value is `0`, this indicates big-endianness, which means that the first byte read becomes the most significant byte in the resulting integer (e.g. reading bytes `0x11 0x22 0x33 0x44` would result in an integer value of `0x11223344`).  A value of `1` indicates little-endianness, which means that the first byte becomes the least significant byte in the resulting integer (e.g. reading bytes `0x11 0x22 0x33 0x44` would result in an integer value of `0x44332211`).  The default value is `0` (big-endianness).

#### `BT_ENABLE_CONFIGURATION_FUNCTIONS`

This value determines if the AT configuration functions are compiled with the library.  Since the configuration functions are usually only used when initially configuring the Bluetooth module, there may not be a need for them in the actual Bluetooth program.  Disabling them in the actual program (after configuring the module with another program) can result in a reduction of ~3KB from the flash memory space required by the library.

#### `BT_ENABLE_COMPLEX_OBJECT_RX_TX_FUNCTIONS`

This value determines if the advanced I/O functions (`readString()`, `writeInt32()`, etc.) are compiled with the library.  Since these may not be required by every program, they may be disabled if they are not needed, which results in a reduction of ~1KB from the flash memory space required by the library.

## Configuration Functions

The configuration functions detailed here will only work when there is no remote device connected to the Bluetooth module (i.e. when `bt_connected()` returns `0`).  Attempting to call these when a device is connected will return either `0` or the empty string `""`.

Additionally, each of these functions has an AT command (used to configure or query information from the Bluetooth module), so the sections will mention which AT command is used (reference the HM-11 datasheet for more information about the specific AT command).

### Testing the Connection

The `bt_test()` function can be used to determine if the UART connection to the Bluetooth module is working.  It will return `1` if the connection is working, and `0` otherwise.  Internally, this function uses the `AT` AT command.

### Retrieving the MAC Address

The `size_t bt_getMacAddress(char* buffer, size_t bufferLength)` function can retrieve the MAC address used by the Bluetooth module.  It requires a pre-allocated buffer to store the address in, and it returns the size of the string stored (not including the null-terminator).

Internally, this function uses the `AT+ADDR?` AT command.

### Getting/Setting the Name

The name of the Bluetooth module is what is displayed on remote devices trying to connect to the module.  The name cannot be larger than 12 characters.

It can be set using `bt_setModuleName(char*)`, which returns `1` if successful and `0` otherwise.

The `size_t bt_getModuleName(char* buffer, size_t bufferLength)` function can retrieve the name currently used by the Bluetooth module.  It requires a pre-allocated buffer to store the name in, and it returns the size of the string stored (not including the null-terminator).

Internally, these functions use the `AT+NAME?` and `AT+NAME` AT commands.

### Getting/Setting the PIN Code

The PIN code of the Bluetooth module is required to connect to it under certain authentication schemes (see [this section](#gettingsetting-the-authentication-mode)).  The PIN must be 6 numeric digits.

It can be set using `bt_setModulePIN(char*)`, which returns `1` if successful and `0` otherwise.

The `size_t bt_getModulePIN(char* buffer, size_t bufferLength)` function can retrieve the PIN currently used by the Bluetooth module.  It requires a pre-allocated buffer to store the PIN in, and it returns the size of the string stored (not including the null-terminator).

Internally, these functions use the `AT+PASS?` and `AT+PASS` AT commands.

### Resetting the Configuration

The `bt_resetFactoryDefaults()` function can be used to reset all configurations on the Bluetooth module to their factory settings.  This function returns `1` if the command completes successfully, and `0` otherwise.  Internally, this function uses the `AT+RENEW` AT command.

### Restarting the Module

The `bt_reset()` function can be used to restart the Bluetooth module.  This function returns `1` if the command completes successfully, and `0` otherwise.  Internally, this function uses the `AT+RESET` AT command.

### Getting/Setting the Authentication Mode

The authentication mode of the Bluetooth module determines how the connection between the module and a remote device operates.  There are four possible values:
- `BT_AUTH_TYPE_NONE`: no PIN code or encryption
- `BT_AUTH_TYPE_ENCRYPTED_LINK`: PIN code is required, and the connection uses an encrypted link
- `BT_AUTH_TYPE_MITM_PROTECTED_LINK`: PIN code is required, and the connection uses an encrypted link with man-in-the-middle protection
- `BT_AUTH_TYPE_SECURE_CONNECTION_LINK`: PIN code is required, and the connection uses a bonded, encrypted link with man-in-the-middle protection

It can be set using `bt_setAuthenticationType(uint8_t)`, which returns `1` if successful and `0` otherwise.

The `uint8_t bt_getAuthenticationType(uint8_t*)` function can retrieve the authentication mode currently used by the Bluetooth module.  It requires a pointer to an unsigned 8-bit integer to store the result in, and it returns the `1` if the command ran successfully, and `0` otherwise.

Note that at least `BT_AUTH_TYPE_MITM_PROTECTED_LINK` is required for most modern Android/iOS phones to connect.

Internally, these functions use the `AT+TYPE?` and `AT+TYPE` AT commands.

### Other AT Commands

The above functions are the only built-in configuration functions, but if there are additional AT commands that you need, you can use two generic AT functions.

`uint8_t bt_sendATCommand(char* command, char* expectedResponse)` can be used to send an AT command that expects no data back (beyond an `OK` or similar response).  This function returns `1` if the command results in the expected response (e.g. `OK`), and `0` otherwise.

`size_t bt_sendATQuery(char* command, char* expectedResponsePrefix, char* responseBuffer, size_t bufferLength)` can be used to send more complicated queries that expect data back.  The expected response prefix indicates what the response from the module should begin with (e.g. `OK+Get:`), and the function requires a pre-allocated buffer to store the results in.  The return value is the length of the response, not including the null-terminator.

## UART and I/O

Before using any functions discussed on this page, the `bt_setup()` function must be called to initialize the UART connection to the Bluetooth module.

### Reading/Writing Bytes

The most basic read/write functions in the library allow individual bytes to be written to and read from the UART stream to the Bluetooth module.
- `void bt_write(uint8_t)`
- `uint8_t bt_read()`

The write function, `bt_write()`, blocks until the transmitter is available (if it is currently transmitting data).  The read function, `bt_read()`, does not block, even if data is not available to be read (in which case it returns `0`).  To determine if data is currently available before calling `bt_read()`, use `bt_available()`.

### Checking Connectivity

The `bt_connected()` function will return `1` if a remote device is currently connected, and `0` otherwise.  This return value is determined based on the `STATE` output of the Bluetooth module, and due to how that signal operates, the return value of this function may take anywhere from 500 to 1000 milliseconds to update after the actual connection or disconnection occurs.

Connectivity handlers are also available, as long as `BT_ENABLE_CONNECTION_HANDLER` or `BT_ENABLE_DISCONNECTION_HANDLER` are enabled in the `bluetooth_settings.h`.  These handlers are implemented as follows:

```c
BT_ON_CONNECTION {
    /* code goes here */
}

BT_ON_DISCONNECTION {
    /* code goes here */
}
```

Keep in mind that these handlers are run during the UART interrupt service routine when a connectivity change is received, so the handlers should be designed accordingly (no slow code, mark accessed variables as `volatile`, etc.).

### Blocking Availability

Another function, called `bt_awaitAvailable()` performs blocking availability checks.  These are useful for reading consecutive bytes in a single loop, and it is especially useful if you need to read a string of data that has no consistent terminating character.  For example, the responses that AT commands used by the library produce do not have a specific terminating character, so this blocking function is used to determine when the end of the response is reached.

The `bt_awaitAvailable()` function operates by checking if data is currently available, and if it is, it exits with `1` immediately.  If no data is immediately available, it waits for a maximum number of milliseconds (configurable as `BT_UART_PACKET_WAIT_MS` in `bluetooth_settings.h`) for additional data to arrive.  If no new data arrives, the function returns `0`, indicating that the end of the consecutive string of bytes.

This method should be used carefully, as there is potential for multiple streams to be received back to back, and therefore this function would consider them to be one large string.  If you have control over the formatting on the remote end of the connection, consider adding a delimiting character to strings (such as `\n` or `\r`) and use `bt_readString()` instead (see [this section](#readingwriting-strings)).

### Reading/Writing Complex Types

The library also includes several functions to read and write more complex data types.  The types currently supported are:
- `char*` (strings)
- `int32_t` (32-bit signed integers)
- `uint32_t` (32-bit unsigned integers)
- `int16_t` (16-bit signed integers)
- `uint16_t` (16-bit unsigned integers)

#### Reading/Writing Strings

To write a string, use `void bt_writeString(char* str)`.  The function will write all of the bytes in the string to the UART stream, not including the null-terminator.

The read function, `size_t bt_readString(char delimiter, char* buffer, size_t bufferLength)`, requires a delimiter and a pre-allocated buffer to store the response into.  The function returns the number of characters in the received string, not including the null-terminator.  The delimiter is required to determine where the string ends.  If your strings do not have a consistent delimiter, consider using `bt_awaitAvailable()` in a loop (see [this section](#blocking-availability)).

#### Reading/Writing Integers

The write function for integers is the same across all widths/signed-ness:
- `void bt_writeInt32(int32_t)`
- `void bt_writeUInt32(uint32_t)`
- `void bt_writeInt16(int16_t)`
- `void bt_writeUInt16(uint16_t)`

The read functions are also similarly straightforward:
- `int32_t bt_readInt32()`
- `uint32_t bt_readUInt32()`
- `int16_t bt_readInt16()`
- `uint16_t bt_readUInt16()`