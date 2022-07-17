# Why?
pico has very little memory, both RAM (240kb) and flash (2Mb).

The only way to store a decent amount of audio samples is having an external memory, eg. a SD card.
If you consider 48000 samples per second, stereo, 16 bits per sample, it means about 192 kbyte of audio data per second, ie. about 11.5Mb per minute.
To support 6 tracks, it means at worse about 70Mb per minute (35Mb per minute for mono); hence we need external memory!


# Hardware
Micro-SD card module for arduino or pico, with SPI interface; you can get this from ebay: [here for example](https://www.ebay.fr/itm/183863246376?hash=item2acf1a7e28:g:v7gAAOSwkdleD8b7&amdata=enc%3AAQAHAAAA8Oh%2BzumCQO%2Bcajoau8pgaXl%2FyRYkPK%2FlQPQHyUTWGUIC8yHCiezVkmJpahF9NLtMmQOOnGP89RqZKNoAQinZgXXZfjpMiEpDRkxztHDpgMmRLt3S0DBSURdhERA5X8vhPoFDb6ZttTWCZA8n0wZlo1TL%2FWpEQzgvyr7LuiU7dIn49%2FpTGrWVW%2FnEpjACzpneIszD0nYUN1olDMSl%2FkYqsV%2Bia0v8d4OLxhlG1aaT7EjMMNElxebvMq349GNVDqChF%2FtJhmNcDlV%2FP4pVAy87tZMtk4dMG%2B39LadGX%2F0iUerDZpdr%2BnBFvEA6hJ5Mphh8JQ%3D%3D%7Ctkp%3ABFBM_KnKy8Fg)

# Library
carlk3 has made a library for driving SD cards with pico via SPI interface: [here](https://github.com/carlk3/no-OS-FatFS-SD-SPI-RPi-Pico)

# Concept
From his own benchmark:
Using a Debug build: Writing and reading a file of 0xC0000000 (3,221,225,472) random bytes (3 GiB) on a SanDisk 32GB card with SPI baud rate 12,500,000:

* Writing
    * Elapsed seconds 4113.8
    * Transfer rate 764.7 Kb/s

* Reading (and verifying)
    * Elapsed seconds 3396.9
    * Transfer rate 926.1 Kb/s

For the looper, we have to write many data (16-bit sample, 48000 samples per second means about 100Kb per second per channel per track).
6 mono channels means 600Kb/s writing requirement.

I have decided to keep number of tracks for the looper to 2 mono tracks, writing 1 single: requiring about 200Kb/s as transfer rate. This should give enough room for the pico to perform other tasks.



