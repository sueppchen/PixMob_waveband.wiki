# basic pin mapping:
 - Arduino GND --> CC1101 GND
 - 3.3V --> CC1101 3.3V input (my levelshifter does provide 3.3V power)

 - Arduino  6 --> (levelshifter) --> CC1101 gdo2 (you don't need this pin) 
 - Arduino  7 --> levelshifter --> CC1101 gdo0
 - Arduino 10 --> levelshifter --> CC1101 CS / CSN / SS
 - Arduino MISO --> (levelshifter) --> CC1101 SO / MISO
 - Arduino SCLK --> levelshifter --> CC1101 SCLK / SCK
 - Arduino MOSI --> levelshifter --> CC1101 SI / MOSI
 - Arduino 13 --> arduino internal LED (does not work for ATmega32u4)
 - If you only have a quad levelshifter (like me) you don't need to shift SO and gdo2.
