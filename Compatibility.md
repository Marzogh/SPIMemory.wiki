#### Compatibility

##### Arduino IDEs supported (actually tested with)
- IDE v1.5.x
- IDE v1.6.0-v1.6.5
- IDE v1.6.9-v1.6.12
- IDE v1.8.2

##### Boards

###### Completely supported
- Arduino Uno
- Arduino Leonardo
- Arduino Micro
- Arduino Fio
- Arduino Mega
- Arduino Due
- ESP8266 Boards (On the Arduino IDE)
- Simblee Boards (On the Arduino IDE)

###### In BETA
- ESP32 Boards (Tested on the Sparkfun ESP32 thing) The library is known to work with the ESP32 core as of the current commit <a href = "https://github.com/espressif/arduino-esp32/tree/7d0968c10dc540709d69a28eab2457075c1e4fa8">7d0968c</a> on 16.04.2017. ```ESP32 support will remain in beta till the ESP32 core can be installed via the Arduino boards manager.```

##### Flash chips
- Winbond
  - W25X05CL (64K-Byte)
  - W25X10BV (128K-Byte)
  - W25X20BV (256K-Byte)
  - W25X40BV (512K-Byte)
  - W25Q80BV (1M-Byte)
  - W25Q16BV (2M-Byte)
  - W25Q32BV (4M-Byte)
  - W25Q64BV (8M-Byte)
  - W25Q128BV (16M-Byte)
  - W25Q256FV (32M-Byte)
- Other Winbond flash chips can be used by declaring their size in bits as an argument in [begin()](https://github.com/Marzogh/SPIFlash/wiki/begin())