# the checksum:
 - is an XOR checksum of a 12 bit subchecksum of each databyte
   init ^ sum0 ^ sum1 ^ sum2 ^ sum3 ^ sum4 ^ sum5 ^ sum6
 - 6 bits of this checksum are [transmitted](https://github.com/sueppchen/PixMob_waveband/wiki/transmission) before and 6 bit after user data 
