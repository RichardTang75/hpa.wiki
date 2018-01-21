**Introduction**

As an occasional video gamer, my favorite genres are grand strategy games (e.g. Total War) and their space counterparts, 4X games (e.g. Sins of a Solar Empire). Unfortunately, each genre comes with its own downside.  Grand strategy games have tend to have imprecise maps. 4Xs had maps that felt real -- you could position units exactly where you wanted to, but that came from the fact that the maps were more simplistic. I decided to try my hand at creating terrain maps and solving the problems that irked me with grand strategy maps.

Grand strategy maps are randomly generated using map tiles or manually created beforehand. Both were unsatisfying: tiles prevent you from placing units exactly where you want them to go, and preset maps diminish replayability. It’s not hard to understand why tiles and manual creation are popular, though. They allow for cheaper randomness and pathfinding. Although tiles are ultimately unavoidable for a game with various types of traversable terrain, I wanted to hide the fact of their existence from players. 

I decided to create a game with a pixel-based map, with each pixel corresponding to a functional coordinate of the map.  This makes tiling much less obvious.  However, this causes a problem with pathfinding. When you click a point B on a map and tell your cavalry units to go from point A to point B, the game has to figure out how to get them there. In addition, it’s preferable to move them through open fields than up mountains. To do this, the game has to work on the level of the coordinate system. 

The most common methods of pathfinding cannot deal with a pixel-based map with various types of terrain: They are either inapplicable or have costs that hinder playability. Thus, I would have had to use pathfinding that would be able to navigate such a pixel-based map.


**Method**

The most cost intensive parts of the game would be the map generation and the pathfinding for multiple units across long distances. Both of these would have to be reasonably fast while creating the pixel map I wished for.

![](https://github.com/RichardTang75/hpa/blob/update/seamless.png)
 
For the map generation, I used an unordered set to hold a collection of points, which I then later used for both pathfinding and display purposes. First, I randomly generated a set of points, then added more points to the unordered set near the original points to form shapes of terrain. Then, I used a separate thread for each call for the terrain generation, as each call would form the shapes for a particular terrain. Finally I wrote these unordered sets onto a 2d vector and also formed a sort of clipping mask using the unordered sets. These unordered sets would also contain points (grown out from the initial points) that would not be in the limits of the 2d vector which I then used to help create the seamless nature of the maps. This proved to be significantly faster in C++ than in Python, resulting in a generation time for 9 seamless maps of around 8.7 seconds in O3 optimized C++ compared to about 45 seconds for Python.

![](https://github.com/RichardTang75/hpa/blob/update/hpa.PNG)

For the hierarchical pathfinding I first cut the map in the form of a 2d vector into smaller sections based on a cut size. Then, I compared the sides of these sections to the corresponding sides of neighboring sections, noting the places where crossings were cheapest. I placed entrances at these crossings and called A* for paths from entrance to entrance, creating paths both for intra-section entrances and inter-section entrances. Using the paths as edges and the entrances as nodes, I created a graph which allowed for better behavior of pathfinding over long distances while still maintaining a reasonable level of accuracy. 

There is now a version that can be run in the browser after I ported it using emscripten.

**Next Steps**

I aim to 
* add some sort of loading screen
* fix the problems that still exist in the seamless map generation
* rework the hierarchical pathfinding part to use less memory
* write the rest of the code for handling units 
