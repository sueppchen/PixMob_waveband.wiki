# The mode - byte:
 - decoded binary ABCDEF
   - A: not used
   - B: one shot 
   - C: write to eeprom
   - D: dual flash
   - E: read memory 
   - F: forever

## standart modes:
### mode = 0x00:
 - RX-mode (values from receiver are used)
 - continuous - as long a valid RX signal is present the LED is updated
 - byte order is < mode, green, red, blue, attack/tRandom (AAArrr), release/hold (RRRHHH), group >

### mode = 0x10:
 - RX-mode (values from receiver are used)
 - one shot - flash once until message is changed
 - byte order is < mode, green, red, blue, attack/tRandom (AAArrr), release/hold (RRRHHH), group >

### mode = 0x11:
 - RX-mode (values from receiver are used)
 - forever - received values are stored locally, and will continue until new valid message is received
 - this mode persists even after power cycle
 - byte order is < mode, green, red, blue, attack/tRandom (AAArrr), release/hold (RRRHHH), group >

## dual flash mode:
### mode = 0x?4:
 - RX-mode (values from receiver are used)
 - dual flash - flash with two colors
 - first color start = 3ms after message complete, duration = 24ms
 - immediately the second color starts, and has a maximal duration of 224ms
 - byte order is < mode, green 1, red 1, blue 1, green 2, red 2, blue 2 >

## memory modes:
### mode = 0x02:
 - EEprom-read-mode (color values are read from EEprom)
 - mRandom: which memory between start and end is chosen
 - tRandom: timing - when next color is displayed
 - byte order is < mode, End/Start (EESSSS), attack/mRandom/end (AAArEE), release/hold (RRRHHH), tRandom (???rrr), (??????), mRandom/group (rGGGGG) >
      * byte 6.5 = random.0
      * byte x.x = random.1 (havn't found that bit yet... it is always 1 - maybe a mode-bit)
      * byte 2.2 = random.2
      * byte 1.0 = start.0
      * byte 1.1 = start.1
      * byte 1.2 = start.2
      * byte 1.3 = start.3
      * byte 1.4 = end.0
      * byte 1.5 = end.1
      * byte 2.0 = end.2
      * byte 2.1 = end.3
 
### mode = 0x12:
 - combination of mode = 0x10 and mode = 0x02

### mode = 0x13: 
 - combination of mode = 0x11 and mode = 0x02

## write modes:
 - mode = 0x0f: EEprom-write-mode
 - byte order is: < mode, b1, b2, b3, b4, subMode, ?group >
      * subMode = 0x00: write and show Color to EEprom: b1=green, b2=red, b3=blue, b4= 00[memory-location 0x0 - 0xf]
      * subMode = 0x00:  set and show background-color: b1=green, b2=red, b3=blue, b4= 01????
      * subMode = 0x00: silent write Color to EEprom: b1=green, b2=red, b3=blue, b4= 10[memory-location 0x0 - 0xf] (silent, not stopping current play)
      * subMode = 0x00: silent  set background-color: b1=green, b2=red, b3=blue, b4= 11???? (silent, not stopping current play)
      * subMode = 0x01: write master-group: b1=rrGGGG, b2=BBBBRR, b3=masterGroup, b4={ignored} (rr is LSB, RR is MSB)
      * subMode = 0x02: write group-register: b1=rrGGGG, b2=BBBBRR, b3=register number(0-7), b4=register Value(0-31) (rr is LSB, RR is MSB)
      * subMode = 0x07: write eeprom byte 0x02: b1-b3 = {ignored}, b4= ???XXX (Attack/release/hold value 0-7) internal translated to 0 - 240 
      * submode = 0x08: write eeprom byte 0x03: b1/b2 = {ignored}, b3= ????YY, b4=XXXXXX --> write 0bYYXXXXXX 
      * submode = 0x0f: reset eeprom bytes 0x02 and 0x03 to value 0x00: b1-b4 = {ignored},


## timing:

![timing1](https://github.com/sueppchen/PixMob_waveband/assets/58486836/7edfed66-dd12-40f3-a30b-8f9e245992b8)

 - timing values are bit-coded (3 bit each)
 - curve -table = 0, 2, 6, 
   * attack  (0-7) = 0ms, 30ms, 100ms, 200ms ,500ms, 1000ms, 2000ms, 4000ms
   * tRandom (0-7) = 0%, 10%, 20%, 35%, 50%, 65%, 80%, 95%
   * release (0-7) = bgColor, 30ms, 100ms, 200ms, 500ms, 1000ms, 2000ms, 4000ms
   * hold    (0-7) = 0ms, 30ms, 100ms, 200ms, 500ms, 1000ms, 2500ms, infinite

![timing2](https://github.com/sueppchen/PixMob_waveband/assets/58486836/72125370-ecef-4c2f-8bf7-4f00ef518a4f)

background timeout range is from about 0.5 second to about 60 seconds according to the HOLD value (from 0 to 7) in the message setting the background color.  
