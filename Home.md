# Welcome to the pyqix wiki!

We will recreate the arcade game Qix in Python using pygame for the 40th anniversary of the arcade release.
This tutorial is divided into 10 Parts. At the end you have a faithful conversion of the original arcade game with all features.

## What is Qix?
Qix is a very 40 year old game from the early 80ies running on an 8 bit system. You can look for a MAME Rom (playable under
https://archive.org/details/arcade_qix). It was released by TAITO on October 18, 1981 by Randy and Sandy Pfeiffer.

In qix you control a diamond-shaped marker (Stix)  that initially moves along the edges of the playfield. Holding down one of the draw buttons allows the marker to draw a line in unclaimed territory in an attempt to create a closed shape. A captured area is filled with color. To complete a level, the player must claim a 75% percentage of the playfield. 

There are 3 opponents: 
* **Qix**, a bunch of lines flying randomly inside the playfield. If it touches the path of the player on unclaimed territory, player dies
* **Sparx**, patrolling the playfield
* **Fuse**, an opponent following the player on unclaimed territory, if he pauses to long

<img src="/YogaSurfTech/pyqix/blob/master/screenshots/day_10.png?raw=true" width="512"/>

## Choose your own path

Every day ends with a working program. Stop wherever you've learned what you came for.

| Day | What you build | What you can do afterwards | Good stopping point if you want… |
|---|---|---|---|
| [1](Day-01:-open-Application-window-with-eventloop-and-display-logo) | Window, event loop, logo, fixed time loop | Open a pygame window, load and scale an image, run a steady game loop | …the bare skeleton every pygame project starts with |
| [2](Day-02:-Display-playfield,-score-and-lives) | Playfield, fonts, score, lives, claim % | Draw shapes and polygons, load fonts, show text and icons on screen | …a static game screen / HUD for your own game |
| [3](Day-03:-Styx,-the-player) | Styx: moving on the border, drawing (slow/fast), claiming area | Handle keyboard input, move a sprite along a path, split a polygon | …player control and the core Qix "cut the field" mechanic |
| [4](Day-04:-first-opponent:-the-fuse) | The fuse, death animation, life counting | Add a first enemy, detect collisions, play an animation, lose a life | …a minimal playable game with risk and failure |
| [5](Day-05:-The-Sparx) | Sparx, Super Sparx, timed spawning | Animate sprite sheets, move enemies along lines, make enemies chase the player | …enemies that follow paths, and timed events |
| [6](Day-06:-The-Qix) | The Qix: line-swarm movement, killing the player, death bubble | Write "organic" random movement, test lines against lines | …a free-roaming boss enemy |
| [7](Day-07:-Highscore-and-game-over-screen) | Game over, restart, credits, highscore table & entry, JSON save | Build game states and screens, save and load data with JSON | …the full game loop: start → play → game over → highscore |
| [8](Day-08:-complete-gameplay) | Two-player mode, levels, sound, slow poly filler | Handle per-player state, level progression, play sounds and music | …a complete, finished game |
| [9](Day-09:-Attract-Mode-part-1-of-2) | Attract mode infrastructure, script reader, first commands | Control all game elements from data, parse a simple script language | …data-driven behavior and a tiny scripting engine |
| [10](Day-10:-Attract-mode-(part-2-of-2)) | Opponents showcase, demo game, screen wipes | Drive the game itself from a script, add transition effects, think in functional style | …the whole thing, arcade-perfect, plus some functional programming |

**Side trips**, read whenever you're curious:
- [Excerpt 1: `if __name__ == '__main__':`](Excerpt-1:-what-is-the-meaning-of-"if-__name__-==-'__main__':"-?): modules explained
- [Excerpt 2: Lists in Python](Excerpt-2:-What-are-lists-in-Python?): lists, tuples, slices, comprehensions
- [Excerpt 3: Mathematics of Qix](Excerpt-3:-Mathematics-of-Qix(and-other-2d-games..)): intersections, point-in-polygon, area, splitting (useful for any 2D game)
- [Excerpt 4: Stepwise polygon filling](Excerpt-4:-stepwise-Polygon-filling): the classic fill animation

## Original algorithms used?
Interestingly we need to fully reinvent the game mechanics as the original approach was bitmap/memory based but a modern approach should be vector based.
### bitmap approach:
in bitmap approach you have an array with a byte per pixel. As the QIX-screen is 256x256 this means 65536 Bytes. If you set a byte to something different than 0, the corresponding pixel will lit (in different colors according to the value), if you want to check, if a pixel is lit, just read the byte and test if it is 0. So if you want to check for a collision between a line you want to paint and some other playfield elements, you calculate the points (via [Bresenham's line algorithm](https://en.wikipedia.org/wiki/Bresenham%27s_line_algorithm)) and before setting the pixels in your byte array, you check, if the value is zero. If not, you have a collision. This is from a computational point of view as fast as it gets. Unfortunately this nice approach works only for very simple graphics: you need an all-black background, you can not really differentiate what you hit, except by color and in todays resolution this approach would be not workable, as you would need to color-code your enemies .
### vector approach:
Todays GFX-Cards have a special memory which is not directly read/writeable via the CPU. To transfer all the Bytes in
a todays resolution (say 1920x1080) will take a big burden on the PCI bus. So we will represent the graphics as vectors
(lists of lines) and will calculate intersections. This is not very costly in terms of performance on todays machines and represents more the style you would code such a game (or any other game) today. These routines you can easily reuse for other games as well, for example for movement, collision or line-of-sight calculations.

