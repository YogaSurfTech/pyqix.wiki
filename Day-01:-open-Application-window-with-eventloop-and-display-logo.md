##  initial import: Hello World

We start our (not so ) little with an empty single file and just output our title message, so people can read on commandline what we are up to. For the meaning of the strange ` __name__ == '__main__'` condition, see [Excerpt 1](/YogaSurfTech/pyqix/wiki/Excerpt-1:-what-is-the-meaning-of-"if-__name__-==-'__main__':"-%3F):
```python
if __name__ == '__main__':
    print("pyQix")
    print("-----")
    print("(c) 2021 YogaSurfTech https://github.com/YogaSurfTech/pyqix")
    print("A faithful remake of the Taito classic arcade game QIX in Python. ")
    print("On the occasion of the 40th anniversary of the release at 18th. October 2021")
```

## init pygame and window surface
Every game has two most important functions: 
* initialize the system and 
* running the gameloop. 
Initializing usually means setting up graphic and sound system, loading resources and initialize the rest of your program. The gameloop is an endless loop which usually registers userinput, calculate the current state of the game and then displays it on screen.

So we continue then with adding to our small script the pygame import statement so we can use the pygame library, the two mentioned methods `init()` and `gameloop()`,  2 constants for our window dimensions and one global variable for our window. We tr to use Constants and variables through most of our code to clarify the meaning of some number. I hope you agree that `pygame.display.set_mode([WINDOW_WIDTH, WINDOW_HEIGHT])` is better to read than `pygame.display.set_mode([1024,1024])`. Also by using the same constants on multiple places you have a single place to change, for example if you want to modify your window resolution.
Also important here is that we initiate the pygame system _once_ (and pygame.mixer for sound) and create a "**surface**" in our specified dimensions(the surface is needed to later draw something into our window), we need to have our gameloop running forever (therefore `while 1`). In this loop we asking pygame for events happening from the user. At the moment we are reacting only on QUIT event to end the application
 [(Diff view)](/YogaSurfTech/pyqix/commit/144cf6da42b015d3e194b911d1a334b45b8bb42e).
```python
import pygame
from pygame.locals import *

WINDOW_WIDTH = 1024
WINDOW_HEIGHT = 1024

window_surface = None


def init():
    global window_surface
    pygame.init()
    pygame.mixer.init()
    window_surface = pygame.display.set_mode([WINDOW_WIDTH, WINDOW_HEIGHT])


def gameloop():		# http://www.koonsolo.com/news/dewitters-gameloop/
    while 1:
        for event in pygame.event.get():
            if event.type == QUIT:
                return
```
At last we add our calls to `init()` and `gameloop()` after our printed message:
```python
if __name__ == '__main__':
    [...]
    init()
    gameloop()
```

## loading logo scaling game screen to window blitting it onto surface
We are using three different dimensions in our game: 
1. the size of our application window (currently 1024 x 1024 pixel)
1. the size of our game-screen (also currently 1024 x 1024 pixel)
1. the size of the Qix game (we are using the original resolution of 256 x 256 pixel). 
We will scale our gamescreen after every paint to fit into our application window (if you make the game screen smaller(say 128x128), the game gets more pixelated) [(Diff view)](/YogaSurfTech/pyqix/commit/3f9c10caaa6d8016c3a6e2413a9c20949d2d317a).

We need another build-in python module for creating file paths and do not have to struggle with "/" or "\\" on different OSes like windows or linux. This very common module is called `os`:
```python
import os
```
We add the game resolution as constants and calculate the global scaling factor in regards to Qix´s original resolution of 256x256:
```python
WIDTH = 1024
HEIGHT = 1024
[..]
GAME_WIDTH = 256.0 # internal game logic resolution
GAME_HEIGHT = 256.0
X_SCALE = (WIDTH / GAME_WIDTH)
Y_SCALE = (HEIGHT / GAME_HEIGHT)
```

Then we add the screen and logo as global variables:
```python
screen = None
[..]
logo = None
```

Now we create three different functions:
`hal_blt`: This method is just a super thin wrapper around the pygame blit method, for painting an image onto a surface. It uses Qix´s original coordinate system in 256x256 pixels, so we scale the images by our previous calculated scaling factors:
```python
def hal_blt(img, coords):
    screen.blit(img, (coords[0] * X_SCALE, coords[1] * Y_SCALE))
```
`hal_load_image`:
This method is able to load an image from disk and (optionally) define a transparent color. If the file is not found it directly exiting with a complain, which file was not found(this is meant to make debugging easier if the program runs in wrong directory, is corrupted etc.).
```python
def hal_load_image(fullname, color_key=None):
    try:
        image = pygame.image.load(fullname)
    except pygame.error as message:
        print('Cannot load image:', fullname)
        raise SystemExit(message)
    image = image.convert()
    if color_key is not None:
        if color_key == -1:
            color_key = image.get_at((0, 0))
        image.set_colorkey(color_key, RLEACCEL)
    return image, image.get_rect()
```
`paint_game`:
This method will later paint all of our game content. Now it is just painting our logo. Note that we are using the QIX coordinate system, so actually we are not painting the qix logo at 24, 16, but as we are using a quadrupled resolution of 1024x1024 we will automatically paiint the picture at 96, 64 (96 = 24 x 4, 64 = 16 x 4):
```python
def paint_game():
    hal_blt(logo, (24, 16))
```
Then we modify the `init()`-method to initialize the surface and load the logo(here you can spot the `os` module in action) All our images, sounds and other data files will be placed in a `data` folder for a neat structure:
```python
    def init():
        global window_surface, screen, logo
        [...]
        screen = pygame.Surface((WIDTH, HEIGHT))
        logo, _ = hal_load_image(os.path.join('data', 'qix_logo.png'))
        logo = pygame.transform.scale(logo, (int(56.0 * X_SCALE), int(20 * Y_SCALE)))
```

Last step is the modification of the gameloop to call `paint_game()` and display our `screen` surface scaled in our window. Here you can see the last scale up from our game resolution to our window (which is incidentally equal). By this procedure you have a Qix native resolution which will never change, a game resolution How your game is rendered and then the window resolution which controls the actual size on the screen. For example you can render the game into a 64x64 format and display it (very blocky on a HD-screen of 1920 x 1080) or you can set the game resolution to 1920x1920 as well and enjoy superfine lines on your HD-screen. 
```python
    def gameloop():
        [...]
        screen.fill(0)
        paint_game()
        window_tmp = pygame.transform.scale(screen, (WINDOW_WIDTH, WINDOW_HEIGHT))
        window_surface.blit(window_tmp, (0, 0))
        pygame.display.flip()
```
## implementing fixed timeloop
The gameloop is the heart of our game and it is important to get it right. Otherwise your game may run too slow or too fast on different HW. The best and most comprehensive explanation is found here: https://dewitters.com/dewitters-gameloop/ .
We want to make sure our game runs with 60 FPS and the gameloop (tomorrow) will be called 60 times per second while we paint as much frames as we can.
So we add a bunch of constants and a `frame_counter` variable. The frame_counter will later be responsible for measuring in-game time [(Diff view)](/YogaSurfTech/pyqix/commit/5eee189bfa6fb3bab20f658c1bf3e6e3b9087b27).
```python
TPS = 60  # number of game updates per second
SKIP_TICKS = 1000 / TPS  # ms to start skipping frames
MAX_FRAMESKIP = 5  # no we calc max updates (if we are behind) before displaying
MAX_TIMESKIP = 2000  # max Time we try to catch up until we just reset counter
[...]
frame_counter = 0  # counts the frames 
```

Then we create a function which returns the real time:
```python
def get_real_time():
    """ Real time of the system in ms after pygame.init"""
    return pygame.time.get_ticks()
```
After this, we modify the gameloop, so it is called 60 times per second and the `paint_game`-call runs asynchronous:
```python
def gameloop():  # https://dewitters.com/dewitters-gameloop/
    global frame_counter
    next_game_tick = get_real_time() - 1
    while 1:
        loops = 0
        while get_real_time() > next_game_tick and loops < MAX_FRAMESKIP:
            for event in pygame.event.get():
                if event.type == QUIT:
                    return
            frame_counter += 1
            next_game_tick += SKIP_TICKS
            if get_real_time() > next_game_tick + MAX_TIMESKIP:
                next_game_tick = get_real_time() + SKIP_TICKS
            loops += 1
            [...]
```
## End result day 1:
[See complete file here](/YogaSurfTech/pyqix/blob/b6c7d669f63b402b4ec4bce89df6d8f183af94aa/pyqix.py). We have our pygame window open can load graphics and show them on the screen.
<img src="/YogaSurfTech/pyqix/blob/master/screenshots/day_01.png?raw=true"/>