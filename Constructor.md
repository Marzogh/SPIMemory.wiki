#### Definition
> A constructor is a special kind of class member function that is executed when an object of that class is instantiated. Constructors are typically used to initialize member variables/functions of the class to appropriate default values, or to allow the user to easily initialize those member variables/functions to whatever values are desired.<sup>[1](http://www.learncpp.com/cpp-tutorial/85-constructors/)</sup>

Here, the constructor is used to call a function from the SPIFlash library. For example, in the code below, to call the `readByte()` function from the SPIFlash library, the line of code would be `flash.readByte(...)`

#### Usage
The constructor must be called before `void setup()`. The constructor can be any word of your choice.

##### Example code
    #include<SPIFlash.h>
    #include<SPI.h>
    
    #define cs 10
    
    SPIFlash flash(cs)   //This is the constructor. This example uses 'flash' as the constructor
    
    void setup() {
    ...
    }
    
    void loop() {
    flash.readByte(...)  //The constructor 'flash' is used to call the function 'readByte()' from the library
    ...
    }