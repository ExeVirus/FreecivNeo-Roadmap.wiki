# Terrain in Freeciv Neo
Freeciv-Neo uses many different types of terrain to re-create the world around us. These are various combinations of base terrain, such as Jungle, Hill, Prairie, Highlands, etc. 

What makes things hard to understand is there are such things as a Desert Highland. In cases like these, the final terrain listed is the value of the terrain for production and modifers values. For example, a Desert Highland is a highland for production values, but will look different from a prairie highland. 

Most land can be terraformed given enough time and a worker. For example, after researching [Mining](Mining.md), a worker is able to clear-cut a forest, revealing the terrain underneath.

## Base Terrain Values Table
| Name | Food | Production | Gold | Resources Found Here | Movement Modifer | Defensive Effect |
| --- | --- | --- | --- | --- | --- | --- |
| [Coast](Coast.md) | 1 | 0 | 0 | Fish, Petrol, Lobster | 1 | 0% |
| Ocean | 1 | 0 | 0 | Fish, Petrol, Whales | 1 | 0% | 
| Grassland | 2 | 0 | 0 | Cattle, Sheep, Grain, Oxen, Horses, Cotten, Spices, Sugar, Silk Worms, Dyes, Grapes, Chocolate | 1 | 0% |
| Prairie | 1 | 1 | 0 | Cattle, Sheep, Grain, Oxen, Horses, Beaver, Silk Worms, Grapes, Salt | 1 | 0% |
| Highlands | 0 | 2 | 0
| Desert
| Tundra
| Snow
| Mountain