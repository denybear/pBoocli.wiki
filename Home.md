Welcome to the pBoocli wiki!

# Why this page?
This wiki will be used to explore, in a proof-of-concept mode, the making of an audio looper on a raspberry PI pico.


# What is pBoocli?
pBoocli is an audio looper. Its aim is to loop audio samples that have been recorded previously. It shall be able to play in synch with external (midi) or internal clock.

Here are the main functionalities of boocli:

* x tracks looper
* stereo support
* 2 modes : BBT (bar-beat-tick), ie. sync'ed with bars and beats defined by midi clock, and free
* changeable time signature: usual 4/4 but also 2/2, 2/4, 3/4, 6/8, 9/8, 12/8, 5/4
* synchronization between midi clock and internal BBT of boocli done by pressing "Start" (midi start 0xFA message) on midi clock device
* support for internal clock
* load and save functions
* mute and solo functions
* adjustable volume (-, +) from 0% to 100% by increments of 10%
* play and record available in BBT and free modes. In BBT, play and record start and stop with the next bar
* delete function to clear a record, available in BBT and free modes
* ability to record upto 5 minutes loops, or a pre-defined number of bar (1 to 16)
* user interface fully controlled through midi control surface or pedal
* ability to play a backing track, in .wav format
* all this working on a raspberry PI pico


# Architecture
Envisioned architecture is described below.

SD Card is explained here.


# Proof-of-concept validation
Validation of SD card reading/writing in real-time.




