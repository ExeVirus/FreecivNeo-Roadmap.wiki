# Terrain in Freeciv Neo
Freeciv-Neo uses many different types of terrain to re-create the world around us. These are various combinations of base terrain, such as Rain Forest, Prairie, Highlands, etc. 

What makes things hard to understand is there are such things as a Desert Highland. In cases like these, the final terrain listed is the value of the terrain for production and modifiers values. For example, a Desert Highland is a highland for production values, but will look different from a prairie highland. 

Most land can be terraformed given enough time and a worker. For example, after researching [Mining](Mining.md), a worker is able to clear-cut a Prairie, forest, revealing the terrain underneath: Prairie. As another example, a lake can be drained into a wetland, and then further drained into a prairie, though this kind of operation can take many turns and is often not worth the effort, it is possible. 

Below, you will find a base terrain table describing the various end-type terrains you will find in Freeciv Neo, followed by a core resources table, terrain resources, and rarities table. 

## Base Terrain & Values
| Name | Food | Production | Gold | Resources Found Here | Movement Modifer | Defensive Effect |
| --- | --- | --- | --- | --- | --- | --- |
| [Coast](Coast.md) | 1 | 0 | 0 | Fish, Petrol, Lobster | 1 | 0% |
| [Ocean](Ocean.md) | 1 | 0 | 0 | Fish, Petrol, Whales | 1 | 0% | 
| [Grassland](Grassland.md) | 2 | 0 | 0 | Cattle, Sheep, Grain, Oxen, Horses, Cotten, Spices, Sugar, Silk Worms, Dyes, Grapes, Chocolate, Elephants, Fruit | 1 | 0% |
| [Prairie](Prairie.md) | 1 | 1 | 0 | Cattle, Sheep, Grain, Oxen, Horses, Beaver, Silk Worms, Grapes, Salt | 1 | 0% |
| [Highlands](Highlands.md) | 0 | 2 | 0 | Sheep, Clay, Stone, Iron, Coal, Alluminum, Uranium, Copper, Silver, Gold, Marble, Gems, Diamond | 2 | 25% |
| [Desert](Desert.md) | 0 | 0 | 0 | Clay, Stone, Iron, Petrol, Uranium, Frankincense, Silver, Salt | 1 | -5% |
| [Tundra](Tundra.md) | 1 | 0 | 0 | Deer, Stone, Iron, Coal, Uranium, Petrol, Copper | 1 | -5% |
| [Snow](Snow.md) | 0 | 0 | 0 | Deer, Stone, Uranium | 1 | -10% |
| [Mountain](Mountain.md) | 0 | 0 | 0 | N/A | N/A | +25% |
| [Forest](Forest.md) | 1 | 1 | 0 | Deer, Fruit, Spices, Beaver, Grapes | 2 | 25% |
| [Rain Forest](Rain_Forest.md) | 2 | 0 | 0 | Fruit, Clay, Sugar, Dyes, Gems, Chocolate | 2 | 25% |
| [Wetland](Wetland.md) | 1 | 0 | 0 | Clay, Sugar, Silk Worms | 2 | -10% |
| [Atoll](Atoll.md) | 2 | 1 | 0 | Fish, Gems | 1 | -10% | 
| [Flood Plains](Flood_Plains.md) | 2 | 0 | 0 | Grain, Clay, Petrol, Frankincense, Gold, Marble, Salt | 1 | 0% |
| [Ice](Ice.md) | 0 | 0 | 0 | N/A | N/A | +10% |
| [Lake](Lake.md) | 2 | 0 | 0 | Fish, Salt | 1 | 0% |
| [Oasis](Oasis.md) | 3 | 0 | 1 | None | 1 | 5% |

## Core Resources
| Name | Food | Production | Gold | Food when Improved | Production when improved | Gold when improved |
| --- | --- | --- | --- | --- | --- | --- |
| [Horse](Horse.md) | 0 | 1 | 0 | 0 | 1 | 0 |
| [Iron](Iron.md) | 0 | 1 | 0 | 0 | 1 | 0 |
| [Coal](Coal.md) | 0 | 1 | 0 | 0 | 1 | 0 |
| [Petrol](Petrol.md) | 0 | 1 | 1 | 0 | 1 | 1 |
| [Alluminum](Alluminum.md) | 0 | 1 | 0 | 0 | 2 | 0 |
| [Uranium](Uranium.md) | 0 | 1 | 0 | 0 | 0 | 0 |

## Terrain Resources
| Name | Food (Granary/Lighthouse) | Production (Lighthouse+Seaport/Stable) | Gold (Lighthouse+Seaport) | Food when Improved (Fertilizer) | Production when improved | Gold when improved |
| --- | --- | --- | --- | --- | --- | --- |
| [Fruit](Fruit.md) | 1 (2) | 0 | 0 | 2 (3) | -1 | 0 | 
| [Cattle](Cattle.md) | 1 | 0 (1) | 0 | 0 | 1 | 0 |
| [Deer](Deer.md) | 1 (2) | 0 | 0 | 0 | 1 | 0 |
| [Fish](Fish.md) | 1 (2) | 0 (2) | 0 (1) | 1 | 0 | 0 | 
| [Sheep](Sheep.md) | 1 | 0 (1) | 0 | 1 | 0 | 0 |
| [Grain](Grain.md) | 1 (1) | 0 | 0 | 1 | 0 | 0 |
| [Oxen](Oxen.md) | 1 | 0 | 0 | 0 | 1 | 0 |
| [Clay](Clay.md) | 0 | 1 | 0 | 0 | 1 | 0 |
| [Stone](Stone.md) | 0 | 1 (2) | 0 | 0 | 1 | 0 |

