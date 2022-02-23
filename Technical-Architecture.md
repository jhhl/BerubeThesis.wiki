# Technical Architecture

Already done:
 https://jhhl.net/PB/

[[file formats]]

issues:

- in full screen, sometimes the coordinates aren't right
- sometimes the sounds don't fire or are cut off at the start
- fullscreen support on tablets will need another way to do toggle in and out in a way that makes sense.
I don't know if "pinching" is possible in a webapp. Zoom / shrink should have audio clues.

How to proceed:

- selection of the artwork
- - already done. in fact painting 1 is the one used 
- collection/processing of sounds
- - area sounds have been selected
- - they are long!
- - descriptions should also be done (English and also French?)
- processing images
- - assign colors to area tags.
- - create SVG maps of the images
- creating metadata linking sounds to images
- building the web service side of the app
- UI design

## Sound Engine

A new sound engine will receive commands

- start playing sound in a loop
- stop the looped sound and fade it out
- play a sound as a one shot (explanations)
- clear all sounds

## Color to sound map

- each colored area gets a background and an explanation
- the explanation is played when double clicked
- sound start on touch down, go to release on touch up 
- not sure if multi touch is supported

## SVGs

The systems cleverly uses svgs as sound area detection. They must rescale with screen resizing


