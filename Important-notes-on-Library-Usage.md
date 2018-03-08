# Important notes on Library Usage
## Address overflow
The library has Address overflow enabled by default - i.e. if the last address read/written from/to,  in any function, is `0xFFFFF` then, the next address read/written from/to is `0x00000`. This can be disabled by uncommenting ```#define DISABLEOVERFLOW``` in `SPIFlash.h`.

Address overflow only works for [Read](https://github.com/Marzogh/SPIFlash/wiki/Read-functions) / [Write](https://github.com/Marzogh/SPIFlash/wiki/Write-functions) functions.

All [Erase functions](https://github.com/Marzogh/SPIFlash/wiki/Erase-functions) except [eraseSection()](https://github.com/Marzogh/SPIFlash/wiki/Erase-functions#eraseSection(address, size)) erase only a set number of blocks/sectors irrespective of overflow.

## Error checking
All [write functions](https://github.com/Marzogh/SPIFlash/wiki/Write-functions) have Error checking turned on by default - i.e. every byte written to the flash memory will be checked against the data stored on the Arduino. Users who require greater write speeds can disable this function by setting an optional last 'errorCheck' argument in any write function to NOERRCHK - For eg. call the function ```writeByte(address, *data_buffer, NOERRCHK)``` instead of ```writeByte(address, *data_buffer)```.
