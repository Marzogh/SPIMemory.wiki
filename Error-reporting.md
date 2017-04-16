### Using the built in Diagnostics code:
Verbose error reporting can be obtained by uncommenting the `#define RUNDIAGNOSTIC` line in SPIFlash.h and loading and running the Diagnostics.ino example.

_Note: Verbosity is dependent on the type of MCU on your board and increases when MCUs have more resources to spare._

### In user code:
Calling the `error()` function (v2.4.0 onwards) will return the error code causing your code to lock up (if a defined error has occurred). If no error has occurred, the function will return 0.

This enables a user to insert error checks as required :
```
#include <SPI.h>
#include <SPIFlash.h>

SPIFlash flash;

void setup() {
    flash.begin();
    if (flash.error()) {
        /*Insert troubleshooting code of choice*/
     }
}

void loop() {
    /* Rest of code */
}
```

As of v2.6.0 `error()` now takes an optional argument 'VERBOSE'. By default the verbosity argument  is set to 'false' and calling `error()` still returns the latest error code as an unsigned byte (or 0 if no error has occured). However, running `error(VERBOSE)` will not only return the latest error code, but will also print it to serial. This - especially in boards with resources to spare - will result in a detailed error report printed to serial. This can be very useful in many instances. An example is given below:

_`begin()` returns a boolean value to indicate establishment of successful comms with the flash chip. The following code is now more efficient than previously, as it enables the user to catch errors where they happen._

```
#include <SPI.h>
#include <SPIFlash.h>

SPIFlash flash;

void setup() {
    if (!flash.begin()) {
        flash.error(VERBOSE);
        /*Insert other troubleshooting code of choice*/
     }
}

void loop() {
    /* Rest of code */
}
```