## Configuring the Module



## Communicating with a Remote Device

### Turning an LED On and Off

The following is a simple example of using Bluetooth to read commands for the built-in LED (either `"on"` or `"off"`).  It waits for the module to be connected, and then when data is available, the program reads a string delimited with `\n`, matches it to a potential command, and performs the appropriate action.

```c
#include <avr/io.h>

#include <string.h>

#include "bluetooth.h"

int main() {
    // Set the built-in LED as an output
    DDRB |= _BV(DDB5); // ?

    // Set up Bluetooth
    bt_setup();

    // Wait for Bluetooth input
    char input[20];
    while (1) {
        if (bt_connected() && bt_available()) {
            bt_readString('\n', input, 20);

            // Check for "on" or "off"
            if (strcmp(input, "on") == 0) {
                // Turn the LED on
                PORTB |= (1 << PB5); // ?
            } else if (strcmp(input, "off") == 0) {
                // Turn the LED off
                PORTB &= ~(1 << PB5); // ?
            }
        }
    }

    return 0;
}
```

### Responding to Input

The following example reads strings from the Bluetooth connection and then responds with a string of its own depending on what was sent.

```c
#include <avr/io.h>

#include <string.h>

#include "bluetooth.h"

int main() {
    // Set up Bluetooth
    bt_setup();

    // Wait for Bluetooth input
    char input[20];
    while (1) {
        if (bt_connected() && bt_available()) {
            bt_readString('\n', input, 20);

            // Check for known phrases and respond
            if (strcmp(input, "hello") == 0) {
                bt_writeString("Hi!\n");
            } else if (strcmp(input, "goodbye") == 0 {
                bt_writeString("Bye!\n");
            } else {
                bt_writeString("I don't understand\n");
            }
        }
    }

    return 0;
}
```

### Adding Numbers

The following example reads two 32-bit integers from the Bluetooth connection, adds them, and then sends the response back.


```c
#include <avr/io.h>

#include <stdint.h>

#include "bluetooth.h"

int main() {
    // Set up Bluetooth
    bt_setup();

    // Wait for Bluetooth input
    int32_t operand1, operand2, result;
    while (1) {
        if (bt_connected() && bt_available()) {
            bt_readInt32(operand1);
            bt_readInt32(operand2);

            // Add the numbers and return them via Bluetooth
            result = operand1 + operand2;
            bt_writeInt32(result);
        }
    }

    return 0;
}
```
