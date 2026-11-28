
<div align="center">
    
   <h1 align="center" style="font-size:2.5em; font-weight:bold; margin:1em 0;">    
   <img height="200" alt="sanaex logo" src="https://github.com/user-attachments/assets/53acf3cd-aa74-46cf-a40f-9915d5ac5415" />
   </h1>

   <p>
      <i>
         SANAex is fork of SANA 8bit VST, a chiptune plug-in that imitates NES and wavetable sounds.
      </i>
   </p>
   <p>
      <a href="https://github.com/Namizure/SANAex/blob/main/LICENSE"><img src="https://img.shields.io/static/v1?label=license&message=GNU&color=blue" alt="License:GNU"></a>
      &nbsp;
      <a href="https://github.com/Namizure/SANAex/releases/latest"><img src="https://img.shields.io/github/v/tag/Namizure/SANAex" alt="Latest Release"></a>
      &nbsp;
      <a href="https://github.com/Namizure/SANAex"><img src="https://img.shields.io/badge/status-BETA-red" alt="STATUS BETA"></a>
   </p>
   <img height="550" alt="image" src="https://github.com/user-attachments/assets/e2b5328e-484b-4d74-ab22-c3bbbc12ce0d" />

</div>






## Description
SANAex is fork of SANA 8bit VST, a chiptune plug-in that imitates NES and wavetable sounds. This fork keeps everything from the old version and improves the interface with new tools that the original didn't have. A lot of improvements have been done most notable one being the user interface.

## New Features
* 16 built-in waves: NES and pure pulse waves at 50%, 25% and 12.5%, triangles, a sine, a saw and three kinds of noise.
* Waveform Memory: Draw your own waves on a 32-step grid with 16 volume levels, increased up to 20 of them, save them as .wfm files.
* Cycles: A 16-step wave sequencer, every step can play a different waveform.
* Arps: A 16-step arpeggiator, each step can move the pitch up or down by up to 72 semitones (six octaves).
* Effects: Vibrato, pitch sweep, voicing, tuning and hi-cut/low-cut filters are in the Effects tab.
* Voicing: Play chords with up to 8 voices, or switch to mono or portamento for slides.
* 64 presets per pack: Save, load, rename and delete presets. They can also be switched while your song plays through the Program-Index parameter or MIDI CC #20.
* Drum Mode: Using presets, this option lets you use SANAex as a drum pad.

## Install
After downloading SANAex you are going to have to install it the standard way,

1.	Move SANAex into your default VST3 folder which should be:
    "C:\Program Files\Common Files\VST3"
2.	Open up your DAW and re-scan for plug-ins.
3.	Insert SANAex as a new instrument.
   
Congrats you have installed SANAex successfully!


## How to Use
A manual is available in the repository for you to read, it is also available if you download it through NEZUDEX.

## Environment
SANAex was tested in the following DAWs:
* Studio One 2, 3, 4
* REAPER 5.94
* Cubase8.5, 9.5
* SONAR X2
* FL Studio 12, 20
* Live 10 Suite
* Ableton Live 9
* Waveform 8
  
SANAex has been tested on Windows 10 and Windows 11.

## Build Instructions on Windows
1. Download Juce (http://www.juce.com/)
2. Download the VST SDK (http://www.steinberg.net/en/company/developers.html)
3. Run "The Projucer" executable included in Juce.
4. Open juce project file "xxx.jucer"
   1. Make any changes to the configure and build options.
   1. Save juce project if modified
5. Hit "Save Project and Open in Visual Studio". I use Visual Studio 2017.
6. Select the build: "Release - x64" and set platform to x64(64bit). Otherwise, "Release - Win32" and set platform to x86(32bit).
7. Build and deploy to plugin folder.

## Licence
[GPL3.0](./LICENSE)

## Author
[Masaki Mori](https://github.com/m-masaki72)

## Contributors
[COx2](https://github.com/COx2)  

[Namizure](https://github.com/Namizure)

[Original Repogitory:https://github.com/COx2/JUCE_JAPAN_DEMO](https://github.com/COx2/JUCE_JAPAN_DEMO)


## Technologies Used
* C++ for the language
* JUCE for the framework/library
* Steinberg VST SDK
* Visual Studio for the IDE
