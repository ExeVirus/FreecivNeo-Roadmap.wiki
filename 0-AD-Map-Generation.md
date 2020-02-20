### 0 A.D. has some great assets that Freeciv Neo gladly uses to create it's amazing texture files.


## Steps to Generate Terrain

1. Create Mapgen.json and .js for the atlas editor for 0 AD. Extremely versatile format allowing exact specification for tileset look, and heightmaps. Highly reproducible.
2. Using Auto-hot key or other automation program, auto-mate setting viewport height, rotation, etc. throughout the map. 
3. Take screenshots of all this data. 
4. Load screenshots into an SDL program that parses and cuts the files into square textures (typically 256x256)
5. Load square exported textures (tiles) into SDL program a second time, but this one performs masking to generate the hex, isometric, etc. tilesets
5. Load the tilesets into a combiner program that creates the .spec and .tileset and .png sprite sheets that freeciv uses