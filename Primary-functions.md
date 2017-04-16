#### Primary functions
###### begin(CHIPSIZE*)
Must be called at the start in setup(). This function detects the type of chip being used and sets parameters accordingly.  An optional CHIPSIZE parameter can be declared as an argument with this function. (>v2.6.0)

Supported CHIPSIZE values are:

###### General size definitions: B = Bits; KB = Kilo bits; MB = Mega bits; 1 byte = 8 Bits
- B1: 1 Bit
- B2: 2 Bits
- B4: 4 Bits
- B8: 8 Bits
- B16: 16 Bits
- B32: 32 Bits
- B64: 64 Bits
- B80: 80 Bits
- B128: 128 Bits
- B256: 256 Bits
- B512: 512 Bits
- KB1: 1 Kilobit
- KB2: 2 Kilobits
- KB4: 4 Kilobits
- KB8: 8 Kilobits
- KB16: 16 Kilobits
- KB32: 32 Kilobits
- KB64: 64 Kilobits
- KB128: 128 Kilobits
- KB256: 256 Kilobits
- KB512: 512  Kilobits
- MB1: 1 Megabit
- MB2: 2 Megabits
- MB4: 4 Megabits
- MB8: 8 Megabits
- MB16: 16 Megabits
- MB32: 32 Megabits
- MB64: 64 Megabits
- MB128: 128 Megabits
- MB256: 256 Megabits
- MB512: 512 Megabits

###### getMANID()
Returns the Manufacturer ID as a 16-bit value.
###### getJEDECID()
Returns the JEDEC ID as a 32-bit value.
###### getCapacity()
Returns the capacity in bytes as a 32-bit value.
###### getmaxPage()
Returns the maximum number of pages in the flash memory as a 32-bit value.
###### getChipName() (only < v2.6.0)
Returns the identifiying number of the chip's name from which the chip's name can be generated. (Refer to the getID() function in examples/Diagnostics/Diagnostics.ino)
###### getAddress()
Gets the next available address for use. Has two variants:
* Takes the size of the data as an argument and returns a 32-bit address
* Takes a three variables, the size of the data and two other variables to return a page number value & an offset into.

All addresses in the in the sketch must be obtained via this function or not at all.
###### sizeofStr()
Use this function to find the size of a String to use as the argument in getAddress(size). Using size = sizeof(String) will cause the getAddress(size) function to fail.

size = sizeof(variable) can be used for all types of data but String objects.
<hr>

##### Suspend/Resume functions

###### suspendProg()
Suspends current Block Erase/Sector Erase/Page Program. Does not suspend chipErase(). Page Program, Write Status Register, Erase instructions are not allowed. Erase suspend is only allowed during Block/Sector erase. Program suspend is only allowed during Page/Quad Page Program

###### resumeProg()
Resumes previously suspended Block Erase/Sector Erase/Page Program.