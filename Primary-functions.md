#### Primary functions
##### [Constructor]
Must be called before void setup().
###### begin()
Must be called at the start in setup(). This function detects the type of chip being used and sets parameters accordingly.
###### getMANID()
Returns the Manufacturer ID as a 16-bit value.
###### getJEDECID()
Returns the JEDEC ID as a 32-bit value.
###### getCapacity()
Returns the capacity in bytes as a 32-bit value.
###### getmaxPage()
Returns the maximum number of pages in the flash memory as a 32-bit value.
###### getChipName()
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