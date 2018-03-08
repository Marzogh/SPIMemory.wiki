# Usage
## [Constructor](https://github.com/Marzogh/SPIFlash/wiki/Constructor)
- The constructor is used to instantiate an instance of the library in the user code.

- It is called before `void setup()`.

  For further details refer to [Constructor](https://github.com/Marzogh/SPIFlash/wiki/Constructor)

<hr>
## [Library instantiation functions](https://github.com/Marzogh/SPIFlash/wiki/Library-instantiation-functions)
- #### `begin()`
**Must** be called in `void setup()` before anyother calls are made to the library.
- #### `setClock()`
Allows user to set SPI clock speed
<hr>

## [Chip ID functions](https://github.com/Marzogh/SPIFlash/wiki/Chip-ID-functions)
- #### `getManID()`
- #### `getJEDECID()`
- #### `getUniqueID()`
- #### `getCapacity()`
- #### `getmaxPage()`
<hr>

## [Read functions](https://github.com/Marzogh/SPIFlash/wiki/Read-functions)
All read commands take a last boolean argument 'fastRead'. This argument defaults to FALSE, but when set to TRUE carries out the Fast Read instruction so data can be read at up to the memory's maximum frequency.
- #### `readAnything()`
- #### `readByte()`
- #### `readChar()`
- #### `readWord()`
- #### `readShort()`
- #### `readULong()`
- #### `readLong()`
- #### `readFloat()`
- #### `readStr()`
- #### `readByteArray()`
- #### `readCharArray()`
<hr>

## [Write functions](https://github.com/Marzogh/SPIFlash/wiki/Write-functions)
All write commands take a boolean last argument 'errorCheck'. This argument defaults to TRUE, but when set to FALSE will more than double the writing speed. This however comes at the cost of checking for writing errors. Use with care.
- #### `writeAnything()`
- #### `writeByte()`
- #### `writeChar()`
- #### `writeWord()`
- #### `writeShort()`
- #### `writeULong()`
- #### `writeLong()`
- #### `writeFloat()`
- #### `writeStr()`
- #### `writeByteArray()`
- #### `writeCharArray()`
<hr>

## [Erase functions](https://github.com/Marzogh/SPIFlash/wiki/Erase-functions)

- #### `eraseSection()`
- #### `eraseSector()`
- #### `eraseBlock32K()`
- #### `eraseBlock64K()`
- #### `eraseChip()`
<hr>

## [Suspend/Resume functions](https://github.com/Marzogh/SPIFlash/wiki/Suspend-Resume-functions)
- #### `suspendProg()`
- #### `resumeProg()`
<hr>

## [Power functions](https://github.com/Marzogh/SPIFlash/wiki/Power-functions)
- #### `powerDown()`
- #### `powerUp()`
<hr>

## [Other functions](https://github.com/Marzogh/SPIFlash/wiki/Other-functions)
- #### `sizeofStr()`
- #### `getAddress()`
<hr>

## [Diagnostics & Error Reporting functions](https://github.com/Marzogh/SPIFlash/wiki/Diagnostics-and-Error-reporting)
- #### `error()`
- #### `libver()`
- #### `functionRunTime()`
<hr>
