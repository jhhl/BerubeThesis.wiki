Hi Patricia & Jesse:

 I've made a number of changes and fixes, here's a bit of a report:

- I've made some sound tweaks, probably not enough! More ideas about what sounds go with which areas, that are both evocative but distinct are appreciated! The rain is quieter, but maybe should be quieter still. The clouds are still kind of quiet, but I didn't want them to conflict with the sound for smoke and wind. Probably needs more birds or something.

- the iPad is a different environment from the desktop in a number of ways. The most important is that the iPad uses touches to scroll and zoom, etc, its webpages. In the area we're using, this has to be disabled, otherwise there wouldn't be a consistent geometry to figure out what the painting is! That is, it would be scrolling and zooming under the touch instead of being probed by it.

- Because of this as well: the image must fit on the page without needing scrolling! So I shrank the pictures down when I'm rendering them onscreen, and the "map" that maps areas to sounds is also scaled like this. 

- Fullscreen mode is not emitting the signal it's supposed to when you go in and out of it for some reason. Going into fullscreen mode changes the picture size (it also hides controls, which is a good thing). The trouble is trying to monitor the new resolution that it turns into. I'll try to get this to work: ideally, there'd be a way to get the app to go full screen when it starts, and a triple tap or something would get it back to normal. A side effect of this problem is that if the picture's own aspect ratio doesn't match the screen, you have the classic "fill it or letterbox it" image display problem. Before, it was filling (which is mostly what you want), but there are two problems with that: 1) part of the image becomes inaccessible. Remember, we can't scroll here, and don't want to! So you'd have no Docks on the bottom of Painting #2 and 2) with the whole screen covered, there wasn't a good way to get OUT of full screen mode .
It's probably too late to find images that are the same aspect ratio as a tablet (which may vary per tablet anyway), but if you do find some, I can easily add them to the choices of paintings. 

- For some reason the sound fading is very inconsistent with the sound package I'm using. I tell it to fade down and it doesn't. etc. 
It does seem to fade in a little. I might have to go and make a lower level sound player, which I do for the Lost Chord
(https://jhhl.net/lostchord.html) That's not too hard. But meanwhile I just pause the sounds where I normally want to fade them down. This actually has an interesting side effect that you get a better idea of where the "edge" of an area is.

- You can double click on the tablet now and get the description.

- You can keep the touch going and explore the screen some more without doing a touch up. This is a pretty good way to explore the image, and a double tap will describe where you area if you want to know for sure!

- if, while moving a finger around the screen, it goes off the edge of the picture, the sound cuts off so you know where it is. We might want to have a (pleasant) off-picture sound to cue might be nice, as long as there are places that are off-picture. .

So check it out !

http://accessiblepaintings.com


-- Henry