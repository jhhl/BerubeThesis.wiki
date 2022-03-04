# Implementation details

- two images: 
- - Painting1.jpg 
- - Painting2.jpg

- their corresponding svg files that denote the active areas
- - Painting1.svg
- - Painting2.svg

- ten sounds:
```
File:           sounds/Thesis/1_smoke_wind.mp3
Data format:     2 ch,  22050 Hz, '.mp3' 
estimated duration: 199.732245 sec

File:           sounds/Thesis/2_clouds.mp3
Data format:     2 ch,  22050 Hz, '.mp3'
estimated duration: 70.504490 sec

File:           sounds/Thesis/3_rain.mp3
Data format:     2 ch,  22050 Hz, '.mp3'
estimated duration: 17.632653 sec

File:           sounds/Thesis/4_valleys.mp3
Data format:     2 ch,  22050 Hz, '.mp3'
estimated duration: 156.003265 sec
Birdsong

File:           sounds/Thesis/5_sky.mp3
Data format:     2 ch,  22050 Hz, '.mp3'
estimated duration: 96.235102 sec
Birdsong (thunder)

File:           sounds/Thesis/6_moon.mp3
Data format:     2 ch,  22050 Hz, '.mp3'
estimated duration: 9.195102 sec

File:           sounds/Thesis/7_boats.mp3
Data format:     2 ch,  22050 Hz, '.mp3'
estimated duration: 190.458776 sec
"That's one small step for [a] man, one giant leap for mankind."

File:           sounds/Thesis/8_habitations.mp3
Data format:     2 ch,  22050 Hz, '.mp3'
estimated duration: 85.185306 sec
Construction noises, trucks

File:           sounds/Thesis/9_docks.mp3
Data format:     1 ch,  22050 Hz, '.mp3'
estimated duration: 65.384490 sec
dock work noises, gulls

File:           sounds/Thesis/10_water.mp3
Data format:     2 ch,  22050 Hz, '.mp3'
estimated duration: 95.059592 sec
shoreline sounds (not docks)
```

I've converted them all to 22000Hz and Mp3 to make them smaller.

---

### COLOR MAP

0,8,f in general:

|type/sound |color|
|--|--|
|1_smoke_wind.mp3 |#808080|
|2_clouds.mp3 |#C0C0C0|
|3_rain.mp3 |#404080|
|4_valleys.mp3 |#804000|
|5_sky.mp3 |#80C0F0|
|6_moon.mp3 |#C08080|
|7_boats.mp3 |#80f080|
|8_habitations.mp3 |#f080f0|
|9_docks.mp3 |#f08000|
|10_water.mp3 |#0040C0|
## Picture Map Data
There's a javascript file that only has the picture Map Data set up in it:
Here's the formatting details [[PictureMapData]]

## preparing svgs

- trace over original in Pixelmator, using color codes. Name those shapes so you can see them in the SVG!
- clean up vertices
- save as .pxm
- delete original image and export as .svg
- undo the delete
Now you have to clean up the .svg
- if it's like `"M 23 24 L 89 242 Z"` , make it like `"M23 24 L89 242 Z"` (I might change the parser though)
- make sure the color codes are right! Including what case the 'abcdef' is in; it should match the entries in the map




