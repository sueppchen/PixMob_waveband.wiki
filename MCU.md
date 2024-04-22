in my case the MCU is unlabeled sot8 IC named U3. It doesn't have external RC or XTAL clock generation.

![MCU](https://github.com/sueppchen/PixMob_waveband/assets/58486836/497c3a8c-62c1-48c1-b1f2-a0d007095368)

  + MCU Pinout:
   - 1 VCC   
   - 2 sda   
   - 3 scl + /standby    
   - 4 RX
   - 5 PWM Red   
   - 6 PWM Blue   
   - 7 PWM Green   
   - 8 GND 

Because it's a giveaway product it needs to be cheap. There are many really cheap MCU devices on the market (see https://cpldcpu.wordpress.com/2019/08/12/the-terrible-3-cent-mcu/ )

my choice would be the PFS154-S08 because of the 3 PWM outputs
  
  + PWM is running at about 25kHz but has some jitter in values (+- 0.5 %)  --> maybe it is softpwm
  + LED is active low