### Constructor

##### Usage
The constructor is used to call a function from the SPIFlash library. For example, in the code above, to call the `readByte()` function from the SPIFlash library, the line of code would be `flash.readByte(...)`

The constructor must be called before `void setup()`. The constructor can be any word of your choice.

###### Example code
    #include<SPIFlash.h>
    #include<SPI.h>
    
    #define cs 10
    
    SPIFlash flash(cs)   //This is the constructor. This example uses 'flash' as the constructor
    
    void setup() {
    ...
    }
    
    void loop() {
    ...
    }