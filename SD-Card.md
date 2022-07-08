# Why?
pico has very little memory, both RAM (240kb) and flash (2Mb).

The only way to store a decent amount of audio samples is having an external memory, eg. a SD card.
If you consider 48000 samples per second, stereo, 16 bits per sample, it means about 192 kbyte of audio data per second, ie. about 11.5Mb per minute.
To support 6 tracks, it means at worse about 70Mb per minutes; hence we need external memory!

# Hardware
