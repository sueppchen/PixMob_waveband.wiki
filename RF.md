![RF](https://github.com/sueppchen/PixMob_waveband/assets/58486836/27d4b4d4-64a9-4391-908f-28166be6646a)

- RF chip is a [CMT2210LH](https://www.micros.com.pl/mediaserver/info-rf%20cmt2210lh-315.pdf) labeled 2322dQ1461 (sometimes CMT2210LH) named U1.  


![transistor+vreg](https://github.com/sueppchen/PixMob_waveband/assets/58486836/2c1df685-c942-491d-9bc7-c8434d9b0ffb)

- It runs on 2.7V(VR1) and is switched on and off(Q1) by serial clock line to save power in idle state


![XTAL](https://github.com/sueppchen/PixMob_waveband/assets/58486836/79a627f4-322f-4bee-8ec5-c4e818f160f4)

- the Xtal frequency is 24.8117MHzfor europe(and 26.1522 for US variant)
- multiplied by 35 we have the nice 868.4MHz for europe and 915,327 for US.
