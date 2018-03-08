# Library instantiation functions

These functions prime the library for further use and should be called as required.

### `begin(_chipSize)`

- Must be called at the start in `void setup()`. This function detects the type of chip being used and sets parameters accordingly. An optional [_chipSize](https://github.com/Marzogh/SPIFlash/wiki/Chipsize) parameter can be declared as an argument with this function. (>v2.6.0)

- This function is essential to the functioning of the library and ***must*** be called before any other calls are made to the library.

- If this function is not called the library throws an error - `0x01` a.k.a `CALLBEGIN`. (Refer to [Diagnostics & Error reporting](https://github.com/Marzogh/SPIFlash/wiki/Diagnostics-and-Error-reporting) for further details)

### `setClock(clockSpeed)`
- This is an optional function and is used to set the SPI clock speed for all further comms using the library.

- If required, this function ***must*** be called straight after begin().
- This function takes a 32-bit value (in Hertz) as replacement for the default maximum clock speed (104MHz for Winbond NOR flash) thereby initiating future SPI transactions with the user-defined clock speed.

  ***Use with care.***

  For example, if the flash memory chip requires the SPI clock to run at 20MHz the following call is made to this function:

  ```
  void setup() {
    flash.begin();
    flash.setClock(20000000);
    ...
  }
  ```
