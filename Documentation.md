1. **HARDWARE ARCHITECTURE**

In order to create MIDI controller our team decided to use Arduino UNO in specified configuration:

* USB cable, for communication with computer.
* Protoboard.
* Male jumper wires.
* Button.

Arduino scheme:
_Note: For now it's only temporary connection for POC purpose._
![](https://gitlab.com/design-lab-2020-2021/g1-audio-analysis/audio-analysis-and-midi-generation/-/wikis/uploads/d453def9d486fefac9206a2eb6869042/arduino_scheme.png)

The idea of this connection is to allow sending MIDI sequence from Arduino UNO to digital audio workstation.

2. **SOFTWARE ARCHITECTURE**

Envoirments:

Pycharm - Analysis script, main purpose is to process audio files and generate proper 2D arrays of frequencies and gain.

Used libraries: numpy, matplotlib, scipy.io.wavfile, scipy.signal.

Arduino IDE - Analysing delivered MIDI notes and sending them to digital audio workstations.

Used libraries: MIDIUSB, MIDI Library.

Hairless MIDI & LoopBe Internal MIDI - Creating MIDI connection between Arduino and computer through USB cable.
Ableton live - Final stage of connection, digital audio workstation for checking proper device performance.


I/O DOCUMENTATION

Python I/O:

Input: .wav type file.
Output: 2D array with MIDI data.

Arduino I/O:

Input: 2D array with MIDI data from Python script.
Output: Sequence of MIDI signals transferred to digital audio workstation.

To sum it up, Python collects audio file and process them in order to create 2D array with MIDI notes. That array goes automatically into Arduino processing functions and after that, it's ready to be played with a button in digital audio workstation.