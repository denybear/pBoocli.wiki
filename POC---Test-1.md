# Can we handle real-time simultaneous writing of 6 tracks and reading of 1 track?
## Test description
We want to test:
* writing to 6 files (6 audio tracks in record mode; we assume writing is slower than reading)
* reading of backing track (wav format)
* stereo
* 48k samples per second, 16-bit samples (reminder: CD quality is 44,1k, 16-bit)
## Hardware
* pico
* SD Card reader, connection in SPI
## Software
 