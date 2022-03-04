The correlations and metadata for each picture in kept in a dictionary that's in this file.
That's a little easier than reading it and parsing up the JSON.

Each entry is formatted like this example. The metadata is used to identify the picture for screen readers and the like. 

Note that there's a sound map for the "continuous sounds" (`soundMap`) , which loop, and the Descriptions (`descriptionMap`) which do not loop.
If there are internationalized descriptions, they can be pointed to by making a new entry, e.g. `nickel-fr` . 
```
var pictureMap ={
	"nickel":
	{
		"title":"In The Nickel Belt",
		"artist":"Franklin Carmichael",
		"date":"1928",
		"medium":"Oil on Canvas",
		"dimensions":"122.2 x 102.2 x 2.5 cm",
		"id":"FAC 0108",
		"collection":"Firestone Collection of Canadian Art, The Ottawa Art Gallery; Donated to the City of Ottawa by the Ontario Heritage Society",
		"notes":"Individual descriptive areas",
		"imageFile":"images/nba-1500.jpg",
		"size":[1500,1264],
		"svgFile":"images/nba-1500.svg",
		"soundMap":
		{
			"#80f080":"sounds/Shapes/2_clouds.mp3",
			"#f08080":"sounds/Shapes/5_sky.mp3",
			"#8080f0":"sounds/Shapes/4_valley.mp3"
		},
		"descriptionMap":
		{
			"#80f080":"sounds/Descriptions/2_clouds.mp3",
			"#f08080":"sounds/Descriptions/5_sky.mp3",
			"#8080f0":"sounds/Descriptions/4_valley.mp3"
		}

	}

...

};
```