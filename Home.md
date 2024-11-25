TE Music-Module is unfortunately not mentioned in any TE article but it does exist. It follows the Music Synthesiser from COMPUMUSE 1983

## side by side
![](https://github.com/SteveJustin1963/tec-Music-Module/blob/master/pics/sbs-comp1.png)


## TE Music-Module
- the rom stores music code thats called from the program on the tec1
- socket is to connect to tect1 expansion port 

![](https://github.com/SteveJustin1963/tec-Music-Module/blob/master/pics/56997451_2328754837402760_8076912727156588544_n.jpg)

## pcb's track-side - Ken Stone - KS signed the board
![](https://github.com/SteveJustin1963/tec-Music-Module/blob/master/pics/60723986_2355547531390157_8583667062189064192_n.jpg)

## MIDI (Musical Instrument Digital Interface) 
is a protocol that allows electronic musical instruments and computers to communicate with one another. It enables the exchange of musical information such as note data, timing information, and control messages between devices. MIDI data is transmitted through a MIDI cable, and can be used to control a wide range of devices including synthesizers, drum machines and samplers. It is a digital language that allows different musical instruments, computers, and hardware to communicate with each other, making gear from different manufacturers compatible with one another. MIDI is used in every step of music production from recording to mixing, and is considered as a powerful tool in music production.

A MIDI controller, such as a keyboard, sends MIDI messages to a computer or other compatible device.
These messages contain information such as the notes being played, their duration, and velocity (how hard the keys are being pressed).
The computer or device receiving the MIDI messages then interprets these messages and uses them to trigger sounds from a virtual instrument or sound module.
The virtual instrument or sound module uses the MIDI data to generate the corresponding sounds and applies any effects or processing as needed.
The resulting audio is then sent to an audio output device, such as speakers or headphones, for the user to hear.
The MIDI data can also be recorded and edited within a digital audio workstation (DAW) software, allowing for further manipulation and production of the music.

MIDI is a language used to transmit real-time information for the playback of music.
MIDI messages are sent as a time sequence of one or more bytes (8 bits).
The first byte is a STATUS byte, often followed by DATA bytes with additional parameters.
A STATUS byte has bit 7 set to 1 and a DATA byte has bit 7 set to 0.
The STATUS byte determines the type of the message and the number of DATA bytes that follow depend on the message type.
MIDI channels are numbered from 0 to 15, but musicians and software refer to them by counting them from 1 to 16.
Up to 16 MIDI channels may be used to control up to 16 different instruments playing independently.
MIDI Running Status is when the STATUS byte is omitted, and the message is assumed to be the same as the last STATUS byte received. This is useful for optimizing transmission when a long series of the same messages are sent.
It can be used when generating MIDI messages but the target synthesizer or software should be considered to ensure proper interpretation.

MIDI messages are divided into two main types: NOTE ON and NOTE OFF
The NOTE ON message is sent when the performer hits a key on a music keyboard, and it contains parameters for the pitch and velocity of the note
The NOTE OFF message is sent when the performer releases the key, and it stops the corresponding note from playing
Every NOTE ON message must have its corresponding NOTE OFF message, except for percussion instruments
The NOTE ON message is structured with a status byte, data byte 1 for the pitch value, and data byte 2 for the velocity value
The pitch value ranges from 0 to 127, with middle C being represented by the value of 60
The velocity value ranges from 1 to 127, and it corresponds to the level of force the note is played with
In basic synthesizers, the velocity value only affects the volume of the note, but in more sophisticated synthesizers it also affects the sound quality
A special case is when the velocity is set to zero, it switches the note off and has the same effect as a NOTE OFF message.


The NOTE OFF message is made up of a status byte (1000 CCCC), a data byte 1 (0PPP PPPP), and a data byte 2 (0VVV VVVV). CCCC and PPPPPPP represent the channel and note pitch, respectively. VVVVVVV represents the release velocity, which is rarely used. To play a chord, multiple NOTE ON messages with different note pitches can be sent. However, corresponding NOTE OFF messages must also be sent to prevent stuck notes. In General MIDI (GM), there is a list of 128 predefined instruments that can be selected to play notes. Most synthesizers have at least a compatibility mode with the GM standard.


The General MIDI (GM) standard is a specification for MIDI messages that allows for compatibility between different MIDI devices. It includes a program change message, which is used to specify the instrument to be played. The message includes a status byte and a data byte, with the data byte specifying the instrument number from 0 to 127. However, the sound quality produced by the target synthesizer is not controlled by the MIDI messages, as the final quality of reproduction varies depending on the synthesizer that plays it. Drum instruments are a special case in GM, as they do not have a specific pitch like other instruments. They are usually assigned to channel 10, but can be programmed to receive drums on any channel. The note on and note off message information is used to select which drum or sound effect will play. The standard list of drum instruments for GM can be found on the GM website.


General MIDI (GM) is a standardized list of MIDI instruments, including drum instruments
MIDI messages, such as NOTE ON and NOTE OFF, can be sent on different channels to specify which instrument a note should be played with
Up to 16 different MIDI channels can be used
Program changes can be sent to specify which instrument should be used on a given channel
For drums on GM, program change 1 (coded 0) is the standard drums kit
Some synthesizers also have additional drum kits available
Example score using three instruments (sax, piano, bass drum) on channels 1, 2 and 10, respectively, with program changes and notes sent at specific times
MIDI controllers are also defined, with 128 controllers available, but only a few commonly used in practice.


MIDI message is constructed with a status byte, a data byte 1 and a data byte 2
Status byte: 1011 CCCC, where CCCC is the MIDI channel
Data byte 1: 0NNN NNNN, where NNNNNNN is the controller number (0-127)
Data byte 2: 0VVV VVVV, where VVVVVVV is the value assigned to the controller (0-127)
Common controller numbers: 0- sound bank selection (MSB), 1- modulation wheel, 7- volume level, 10- panoramic, 11- expression, 32- sound bank selection (LSB), 64- sustain pedal, 121- all controllers off, 123- all notes off
To set volume to 100 for instrument playing on channel 1, send message: 0xB0 - 0x07 - 0x64
Volume change affects all notes currently playing and notes that will start playing later
Velocity of a note is sent with the NOTE ON message and cannot be changed once the note has started
Use volume controller to change level of note after it has started
To create crescendo, send sequence of increasing volume values
Velocity and volume values must be balanced and in correct range, or notes may not be heard correctly
Effect of both values are multiplicative to determine real loudness of the note
To select a sound on a synthesizer, use program change message and sound bank selection messages (LSB and MSB)
A synthesizer may contain one or more sound banks with 128 sounds, activate new bank before sending program change message.



To use a specific sound on a specific channel in a MIDI bank, a sequence of MIDI messages must be sent:
0xB0 - 0x00 - 0x05 (MSB sound bank selection)
0xB0 - 0x20 - 0x01 (LSB sound bank selection)
0xC0 - 0x02 (sound selection in the current sound bank)
There are a total of 16384 possible sound banks that can be selected (128 x 128), but not all are implemented in practice.
Information about the program change numbers and available sound banks can be found in the MIDI implementation chart and specifications of the synthesizer being used.
The Pitch Bend message is used to vary the pitch of notes playing on the current MIDI channel. It is a 14 bit value with 0x2000 being the center/normal pitch of the note. Using numbers above 0x2000 increases pitch and below decreases pitch.
Pitch bend is often used for glissando and guitar bend effects and requires a continuous sequence of messages to vary pitch in real time.
To reset notes, there are 4 ways: using MIDI controller 123, MIDI Reset message, MIDI NOTE OFF for each channel and note, or using a table to keep track of NOTE ON and OFF messages and sending NOTE OFF to still playing notes.

## forth 83 program to output midi
```
    : midi
    
    1000 cccc \ set up the MIDI channel
    0ppp pppp \ set note pitch
    0vvv vvvv \ set velocity
    
    0b0 0 7 64 \ set volume
    0b0 20 1 \ select sound bank
    0c0 2 \ select sound in sound bank
    
    0e0 \ pitch bend
    
    0f0 \ reset notes
    0f7 \ end
    ;
```



## Iterate
- YM3812, etc, and multiples 
- use 8x8 to show oscillo, another spectrum, another db level
- connect midi
- code for sequencer
- "555 as a tone generator for the Z80
The seven trimmers (all connected to a 555 oscillating circuit) are tuned to play the seven musical notes (Major Scale). The two quad analog/bilateral switch 4016 select the appropriate resistor, according to a seven bits word. The last bit is used to activate or mute the sound. The amplifier is just a simple general purpose low-power amplifying transistor (2N2222A)."


### Categories and Features:
1. **Musical Patterns and Sequences:**
   - More complex musical sequences
   - Pattern types
   - More complex patterns
   - Pattern combinations
   - Pattern chaining
   - Additional rhythm patterns
   - Rhythm pattern generators

2. **Articulation and Modulation:**
   - More articulation types
   - More modulation shapes
   - Synchronized modulations
   - Modulation functions
   - Pattern modulation features

3. **Chords and Progressions:**
   - More chord voicings
   - Additional progressions
   - More chord progressions

4. **Timing and Accuracy:**
   - Improve timing accuracy
   - Timing variations

5. **Envelope and Dynamics:**
   - Complex envelope patterns
   - Dynamic velocity patterns

6. **Randomization and Style Variations:**
   - Randomization features
   - Style variations
   - Pattern randomization

7. **Synchronization and MIDI Features:**
   - Add more sync features
   - MIDI clock sync

8. **Algorithmic and Advanced Tools:**
   - Algorithmic composition tools
   - Arpeggiator functions

9. **Control Features:**
   - Note length control
   - System exclusive messages

By grouping similar features, we see that the focus is on enhancing musical sequencing, improving timing, offering richer chord and progression options, and providing advanced tools for greater flexibility and customization.




## Ref
- https://github.com/SteveJustin1963/tec-Music-Module/blob/master/docs/EA%201983-08%20August.pdf
- https://github.com/crsjones/TEC-1/tree/main/TEC-MusicModule
- https://higherhz.com/what-is-midi/

