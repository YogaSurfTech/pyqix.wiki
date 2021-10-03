##  open Application window with eventloop
Every game has two most important functions: initialize the system and running the gameloop. Initializing usually means setting up graphic and sound system, loading resources and initialize the rest of your program. The gameloop is an endless loop which usually registers userinput, calculate the current state of the game and then displays it on screen.

We start with an empty file and just output our title message, so people can read on commandline what we are up to. For the meaning of the strange ` __name__ == '__main__'` condition, see [Excerpt 1](/YogaSurfTech/pyqix/wiki/Excerpt-1:-what-is-the-meaning-of-"if-__name__-==-'__main__':"-%3F):
<pre>
if __name__ == '__main__':
    print("pyQix")
    print("-----")
    print("(c) 2021 YogaSurfTech) https://github.com/YogaSurfTech/pyqix")
    print("A faithful remake of the Taito classic arcade game QIX in Python. ")
    print("On the occasion of the 40th anniversary of the release at 18th. October 2021")
</pre>

We continue then with adding to our small script the pygame import statement so we can use the pygame library, the two mentioned methods `init()` and `gameloop()`,  2 constants for our window dimensions and one global variable for our window. Important here is that we initiate _once _the pygame system (and pygame.mixer for sound) and create a "**surface**" in our specified dimensions(the surface is needed to later draw something into our window), we need to have our gameloop running forever (therefore `while 1`). In this loop we asking pygame for events happening from the user. At the moment we are reacting only on QUIT event to end the application [(Diff view)](/YogaSurfTech/pyqix/commit/1b2c03ffd4624a0c017cb2ed5fa0998787bffe8a).
<pre>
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
</pre>
At last we add our calls to `init()` and `gameloop()` after our printed message:
<pre>
if __name__ == '__main__':
    [...]
    init()
    gameloop()
</pre>

## display logo
We are using two different dimensions in our game: the size of our application window and the size of our game-screen. We will scale our gamescreen after every paint to fit into our application window [(Diff view)](/YogaSurfTech/pyqix/commit/071cca1729a05fd6e6d209daeb734771ea9bbb39).
We need another build-in python module for creating file paths and do not have to struggle with "/" or "\\". This very common module is called `os`
<pre>
import os
</pre>
We add the game resolution as constants and calculate the global scaling factor in regards to Qix´s original resolution of 256x256:
<pre>
WIDTH = 1024
HEIGHT = 1024
[..]
X_SCALE = (WIDTH / 256.0)
Y_SCALE = (HEIGHT / 256.0)
</pre>

Then we add the screen and logo as global variables:
<pre>
screen = None
logo = None
</pre>

Now we create three different functions:
`hal_blt`: This method is just a super thin wrapper around the pygame blit method, for displaying an image onto a surface. It uses Qix´s original coordinate system in 256x256 pixels, so we scale the images by our previous calculated scaling factors:
<pre>
def hal_blt(img, coords):
    screen.blit(img, (coords[0] * X_SCALE, coords[1] * Y_SCALE))
</pre>
`hal_load_image`:
This method is able to load an image from disk and (optionally) define a transparent color. If the file is not found it directly exiting with a complain, which file was not found.
<pre>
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
</pre>
`paint_game`:
This method will later paint all of our game content. Now it is just painting our logo:
<pre>
def paint_game():
    hal_blt(logo, (24, 16))
</pre>
Then we modify the `init()`-method to initialize the surface and load the logo(here you can spot the `os` module in action):
<pre>
    global window_surface, screen, logo
    [..]
    screen = pygame.Surface((WIDTH, HEIGHT))
    logo, _ = hal_load_image(os.path.join('data', 'qix_logo.png'))
    logo = pygame.transform.scale(logo, (int(56.0 * X_SCALE), int(20 * Y_SCALE)))
</pre>

Last step is the modification of the gameloop to call `paint_game()` and display our `screen` surface scaled in our window
<pre>
    def gameloop():
        [...]
        screen.fill(0)
        paint_game()
        window_tmp = pygame.transform.scale(screen, (WINDOW_WIDTH, WINDOW_HEIGHT))
        window_surface.blit(window_tmp, (0, 0))
        pygame.display.flip()
</pre>
## fixed timeloop
The gameloop is the heart of our game and it is important to get it right. Otherwise your game may run too slow or too fast on different HW. The best and most comprehensive explanation is found here: https://dewitters.com/dewitters-gameloop/ .
We want to make sure our game runs with 60 FPS and the gameloop (tomorrow) will be called 60 times per second while we paint as much frames as we can.
So we add a bunch of constants and a `frame_counter` variable. The frame_counter will later be responsible for measuring in-game time [(Diff view)](/YogaSurfTech/pyqix/commit/43dade6c67508fd8c0aa440fda580e9b653cf4bc).
<pre>
TPS = 60  # number of game updates per second
SKIP_TICKS = 1000 / TPS  # ms to start skipping frames
MAX_FRAMESKIP = 5  # no we calc max updates (if we are behind) before displaying
MAX_TIMESKIP = 2000  # max Time we try to catch up until we just reset counter

frame_counter = 0  # counts the frames 
</pre>

Then we create a function which returns the real time:
<pre>
def get_real_time():
    """ Real time of the system in ms after pygame.init"""
    return pygame.time.get_ticks()
</pre>
After this, we modify the gameloop, so it is called 60 times per second and the `paint_game`-call runs asynchronous:
<pre>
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
</pre>
# End result day 1:
<pre>
import os

import pygame
from pygame.locals import *

WIDTH = 1024
HEIGHT = 1024
WINDOW_WIDTH = 1024
WINDOW_HEIGHT = 1024
X_SCALE = (WIDTH / 256.0)
Y_SCALE = (HEIGHT / 256.0)

TPS = 60  # number of game updates per second
SKIP_TICKS = 1000 / TPS  # ms to start skipping frames
MAX_FRAMESKIP = 5  # no we calc max updates (if we are behind) before displaying
MAX_TIMESKIP = 2000  # max Time we try to catch up until we just reset counter

screen = None
window_surface = None
frame_counter = 0  # counts the frames (updating qix not every frame)
logo = None


def hal_blt(img, coords):
    screen.blit(img, (coords[0] * X_SCALE, coords[1] * Y_SCALE))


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


def get_real_time():
    """ Real time of the system in ms after pygame.init"""
    return pygame.time.get_ticks()


def paint_game():
    hal_blt(logo, (24, 16))


def init():
    global window_surface, screen, logo
    pygame.init()
    pygame.mixer.init()
    window_surface = pygame.display.set_mode([WINDOW_WIDTH, WINDOW_HEIGHT])
    screen = pygame.Surface((WIDTH, HEIGHT))
    logo, _ = hal_load_image(os.path.join('data', 'qix_logo.png'))
    logo = pygame.transform.scale(logo, (int(56.0 * X_SCALE), int(20 * Y_SCALE)))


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
        screen.fill(0)
        paint_game()
        window_tmp = pygame.transform.scale(screen, (WINDOW_WIDTH, WINDOW_HEIGHT))
        window_surface.blit(window_tmp, (0, 0))
        pygame.display.flip()


if __name__ == '__main__':
    print("pyQix")
    print("-----")
    print("(c) 2021 YogaSurfTech) https://github.com/YogaSurfTech/pyqix")
    print("A faithful remake of the Taito classic arcade game QIX in Python. ")
    print("On the occasion of the 40th anniversary of the release at 18th. October 2021")
    init()
    gameloop()
</pre>