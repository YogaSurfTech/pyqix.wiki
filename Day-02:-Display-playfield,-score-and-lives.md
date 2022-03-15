## create, init and paint playfield
The first commit is simple: we want to draw a rectangle on our screen. Unfortunately we need to make it a little bit more complicated (what we do now, we save later :) )
[(Diff view)](/YogaSurfTech/pyqix/commit/abd3563d24a011073ffd893528ac8cefa4a325e2).

Qix does not have many colors, so we will define constants to make our code more readable. Every constant is an index into our list of colors:
```python
BLACK = 0
WHITE = 1
```
Then we define the colors from the game. I actually took them from a screenshot of MAME. Also we define the playfield, as Qix is a 2-player game we will have a list with two lists inside (see [Excerpt 2](/YogaSurfTech/pyqix/wiki/Excerpt-2:-What-are-lists-in-Python%3F) for more details). 
```python
color = [(0, 0, 0), (255, 255, 255), (73, 73, 73),        # BLACK,   WHITE,  DARKGREY
         (255, 255, 73), (217, 92, 74), (128, 128, 128),  # YELLOW,  MIDRED, GREY
         (255, 73, 73), (73, 73, 255), (73, 255, 73),     # RED,     BLUE,   GREEN,
         (145, 36, 18), (0, 127, 127)]                    # DARKRED, CYAN
# ------- per player --------
playfield = [[], []]  # the array of vertex, holding the borders of the game
# ---------------------
new_playfield = [(16, 39), (16, 239), (240, 239), (240, 39)]
```
Now we need a central method in Qix: drawing lines. Fortunately, pygame can draw lines for us, so it is again a very thin wrapper. Note here though, we are using again the 256x256 original game resolution, and scaling to the native resolution of our game. You can check it out by changing the constants `WIDTH` and `HEIGHT` to lower values like 128 or even lower
```python
def hal_draw_line(point_1, point_2, arg_color):
    point_1 = (point_1[0] * X_SCALE, point_1[1] * Y_SCALE)
    point_2 = (point_2[0] * X_SCALE, point_2[1] * Y_SCALE)
    pygame.draw.line(screen, arg_color, point_1, point_2)
```
This method will just draw lines which are stored in a list of coordinates
```python
def draw_list(p_list, arg_color, closed=True):
    upper_limit = len(p_list)
    if not closed:
        upper_limit -= 1
    for index in range(0, upper_limit):
        hal_draw_line(p_list[index],
                      p_list[(index + 1) % len(p_list)], arg_color)
```
Now we create a new method to paint our playfield (no worries, it will get more complex in the next days..). Now it just draws our playfield in white color.
```python
def paint_playfield():
    draw_list(playfield[0], color[WHITE])
```
Having our new method it needs to be called in our `paint_game()` method:
```python
def paint_game():
    [...]
    paint_playfield()
```

As we have two players in our game we need a function to reset each playfield separately (for example if one player finishes a level). This is done here:
```python
def reset_playfield(index_player):
    global playfield
    playfield[index_player] = new_playfield
```
Now we just have to initialize our playfield and use the first list in our playfield array:
```python
def init():
    [...]
    reset_playfield(0)
```
At last we will modify the screen.fill statememnt to make it clear we clear the screen in black:
```python
def gameloop():  # https://dewitters.com/dewitters-gameloop/
        [...]
        screen.fill(color[BLACK])
        [...]
```
## load fonts and live icons and print score, lives and claim
We will finish the static output of our game in this commit to show you how to write texts and use fonts in pygame
[(Diff view)](/YogaSurfTech/pyqix/commit/f6bfac5e8ce936e031b7dc003534662c937dbe0e).

We first (re)define some more constants to keep our code readable. The first 4 constants are used by `print_at()` method to make it possible to center the output. Then we have 3 entries for our different sized fonts. Also we need more color, so we add `YELLOW` as a new index:
```python
BLACK = FONT_NORMAL = 0
WHITE = CENTER_X = FONT_LARGE = 1
DARKGREY = CENTER_Y = FONT_SCORE = 2
YELLOW = CENTER = 3
MIDRED = NO_BLIT = 4
```
Here we define a global variable containing the list of fonts:
```python
fonts = None
```
We need two graphics for displaying the number of lives: an white and a dark red stylized styx icon. Also we need a variable for current player, max number of players in a game and for each player its number of lives, and score. Last but not least we add 3 more variables, for initial number of lives, where to blit the live-icons and at last a super simple example of a list-comprehension filling our high score table with 30 identical entries (again, if you want to understand this further, look at [Excerpt 2](/YogaSurfTech/pyqix/wiki/Excerpt-2:-What-are-lists-in-Python%3F)).
```python
active_live = None
inactive_live = None
[...]
current_player = 0
max_player = 1
# ------- per player --------
[...]
player_lives = [0, 0]  # num lives of both players
scores = [0, 0]
# ---------------------
start_player_lives = 3
live_coord = (234, 14)
highscore = [(30000, "QIX") for i in range(10)]
```
Here is our central method of printing text. It is again a wrapper around pygame´s font method, but with some small, nice details:
* we return the final dimensions of the printed text (width and height). This is later needed to align the text correctly
* we can center the text horizontal or vertically (or both)
* we are first creating a temporary surface with the text and then blit this surface to the "game screen"
* we can use different fonts(according to our constants above they are called `FONT_NORMAL`, `FONT_LARGE` and `FONT_SCORE`) and different colors (where defaults are a nice yellow and FONT_NORMAL as these are mostly used in the final game)
```python
def print_at(str_text, coords, txt_color=color[YELLOW], center_flags=0, anti_aliasing=1, use_font=FONT_NORMAL):
    if center_flags & 0x04 == 0:
        text = fonts[use_font].render(str_text, anti_aliasing, txt_color)
    else:
        return fonts[use_font].size(str_text)
    xco = coords[0]
    yco = coords[1]
    w = text.get_rect().width
    h = text.get_rect().height
    if center_flags & 0x01 != 0:
        xco = (WIDTH - w) / 2 / X_SCALE
    if center_flags & 0x02 != 0:
        yco = (HEIGHT - h) / 2 / Y_SCALE
    text_pos = Rect(xco, yco, w, h)
    hal_blt(text, text_pos)
    return text_pos[2:]
```
In `paint_score` you see the print_at method in action: 
* first, we paint the highscore nicely centered on screen with the help of the `CENTER_X` constant 
* second  we align the score to the right side, so we need to calculate the coordinates in relation to the width of the score. We make use of the above mentioned `NO_BLIT`-constant and after calculating the `coords`, printing the text in the score font.
```python
def paint_score():
    print_at("%d  %s" % (highscore[0][0], highscore[0][1]), (0, 13),
             txt_color=color[YELLOW], center_flags=CENTER_X, anti_aliasing=0)
    for index in range(max_player):      # paint score for both player
        dim = print_at(str(scores[index]), (0, 0), color[WHITE], center_flags=NO_BLIT, use_font=FONT_SCORE)
        coords = (232 - dim[0] / X_SCALE, 16 + index * 11)
        print_at(str(scores[index]), coords, color[WHITE], use_font=FONT_SCORE)
```
Later there are different displays depending, if you started the game or not, Only on a started game the lives and claimed ratio is displayed. So we will create a second paint method. Here we are again using the `CENTER_X` feature to center the claimed and percentage text. Here we also display the live-icons. Qix shows you all lives as dark red, and highlights the current one as white:
```python
def paint_claimed_and_lives():
    print_at("CLAIMED", (0, 11), txt_color=color[YELLOW], center_flags=CENTER_X, anti_aliasing=0)
    print_at("0%  75%", (0, 29), txt_color=color[YELLOW], center_flags=CENTER_X, anti_aliasing=0)
    for player in range(max_player):
        for index in range(start_player_lives):
            start_coord = [(live_coord[0] + (index // 3) * 4),
                           (live_coord[1] + 11 * current_player + (index % 3) * 4)]
            if player_lives[player] == start_player_lives - index:
                hal_blt(active_live, start_coord)
            else:
                hal_blt(inactive_live, start_coord)
```
Now having all new functions in place we just need to "wire" them:
We just call our two new functions in `paint_game()`
```python
def paint_game():
    [...]
    paint_score()
    [...]
    paint_claimed_and_lives()
```
Obviously we need to initialize our font objects and need to load the live icons. As before, we rescale our images directly after loading them to the correct dimensions.
```python
def init():
    global window_surface, screen, logo,fonts, active_live, inactive_live
    [...]
    fonts = [pygame.font.Font("data/qix-small.ttf", int(8.0 * Y_SCALE)),
             pygame.font.Font("data/qix-large.ttf", int(8.0 * Y_SCALE)),
             pygame.font.Font("data/qix-large.ttf", int(10.0 * Y_SCALE))]
    [...]
    active_live, _ = hal_load_image(os.path.join('data', 'qix_live_w.png'))
    active_live = pygame.transform.scale(active_live, (int(3.0 * X_SCALE), int(3.0 * Y_SCALE)))
    inactive_live, _ = hal_load_image(os.path.join('data', 'qix_live_r.png'))
    inactive_live = pygame.transform.scale(inactive_live,  (int(3.0 * X_SCALE), int(3.0 * Y_SCALE)))
    [...]
```
## Endresult Day 2:
[See complete file  here](/YogaSurfTech/pyqix/blob/f6bfac5e8ce936e031b7dc003534662c937dbe0e/pyqix.py)
So we have now set our stage. Everything is in place to start with the first interactive part: The player itself. 
<img src="/YogaSurfTech/pyqix/blob/master/screenshots/day_02.png?raw=true"/>