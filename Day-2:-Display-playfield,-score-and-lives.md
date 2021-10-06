## create, init and paint playfield
The first commit is simple: we want to draw a rectangle on our screen. Unfortunately we need to make it a little bit more complicated (what we do now we save later :) )
[(Diff view)](/YogaSurfTech/pyqix/commit/cada0d7c0964abb04fcf96180a2f5e298ed782c8).

Qix does not have many colors, so we will define constants to make our code more readable. Every constant is an index into our list of colors:
```python
WHITE = 1
```
Then we define the colors from the game. I actually took them from a screenshot of Mame. Also we define the playfield, as Qix is a 2-player game we will have a list with two lists inside (see [Excerpt 2](/YogaSurfTech/pyqix/wiki/Excerpt-2:-What-are-lists-in-Python%3F) for more details). 
```python
color = [(0, 0, 0), (255, 255, 255), (255, 255, 73), (217, 92, 74), (128, 128, 128)]
# ------- per player --------
playfield = [[], []]  # the array of vertex, holding the borders of the game
```
Now we need a centrl method in Qix: drawing lines. Fortunately, pygame can draw lines for us, so it is again a very thin wrapper. Note here though, we are not using the 256x256 original game resolution, but the native resolution of our game. Reason is that the lines would look very jerky ain motion and blocky. You can check it out by setting the constants `WIDTH` and `HEIGHT` to 256
```python
def hal_draw_line(arg_screen, arg_color, point_1, point_2,):
    pygame.draw.line(arg_screen, arg_color, point_1, point_2)
```
This method will just draw lines which are stored in a list of coordinates
```python
def draw_list(p_list, arg_color, closed=True):
    upper_limit = len(p_list)
    if not closed:
        upper_limit -= 1
    for index in range(0, upper_limit):
        hal_draw_line(screen, arg_color,
                      p_list[index],
                      p_list[(index + 1) % len(p_list)])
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
Here we return the initial dimensions of the playfield which are `(16, 39)-(240, 239)`. Note here how we need use the scale factors to still work with the original 256x256 coordinates.
```python
def new_playfield():
    x1, y1 = (int(16 * X_SCALE), int(39 * Y_SCALE))
    x2, y2 = (int(240 * X_SCALE), int(239 * Y_SCALE))
    return [(x1, y1), (x1, y2), (x2, y2), (x2, y1)]
```
As we have two players in our game we need a function to reset each playfield separately (for example if on eplayer finishes a level). This is done here:
```python
def reset_playfield(index_player):
    global playfield
    playfield[index_player] = new_playfield()
```
Now we just have to initialize our playfield and use the first list in our playfield array:
```python
def init():
    [...]
    reset_playfield(0)
```

## load fonts and live icons and print score, lives and claim
We will finish the static output of our game in this commit to show you how to write texts and use fonts in pygame
[(Diff view)](/YogaSurfTech/pyqix/commit/f3e6a95223fdd42b85f3a31e7622e4fdafb94cfd).

We first define some more constants to keep our code readable. The first 4 constants are used by `print_at()` method to make it possible to center the output. Then we have 3 entries for our different sized fonts. Also we need a second color, so we add `YELLOW` as a new index:
```python
CENTER = 3
CENTER_X = 1
CENTER_Y = 2
NO_BLIT = 4     # just return the textual dimensions
FONT_NORMAL = 0
FONT_LARGE = 1
FONT_SCORE = 2
[...]
YELLOW = 2
```
Here is our global list of fonts:
```python
fonts = None
```
We need two graphics for displaying the number of lives. Also we need a variable for current player, max number of players and for each player its number of lives, and points. Last but not least we add 3 more variables, for initial number of lives, where to blit the live-icons and at last a super simple example of a list-comprehension (again, if you want to understand this further, look at [Excerpt 2](/YogaSurfTech/pyqix/wiki/Excerpt-2:-What-are-lists-in-Python%3F)).
```python
active_live = None
inactive_live = None
[...]
current_player = 0
max_player = 2
# ------- per player --------
[...]
player_lives = [0, 0]  # num lives of both players
points = [0, 0]
# ---------------------
start_player_lives = 3
live_coord = (234, 14)
highscore = [(30000, "QIX") for i in range(10)]
```
Here is our central method of printing text. It is again a wrapper around pygame´s font method, but with some small, nice details:
* we return the final dimensions of the printed text (width and height)
* we can center the text horizontal or vertically (or both)
* we are first creating a temporary surface with the text and the blit this surface to the "game screen"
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
In `paint_score` you see the print_at method in action: as the score is aligned to the right side, we need to calculate the coordinates according to the width of the score in this way we need to use the above mentioned `NO_BLIT`-constant.
```python
def paint_score():
    print_at("%d  %s" % (highscore[0][0], highscore[0][1]), (0, 13),
             txt_color=color[YELLOW], center_flags=CENTER_X, anti_aliasing=0)
    for score in range(max_player):      # paint score for both player
        dim = print_at(str(points[score]), (0, 0), color[WHITE], center_flags=NO_BLIT, use_font=FONT_SCORE)
        coords = (232 - dim[0] / X_SCALE, 16 + score * 11)
        print_at(str(points[score]), coords, color[WHITE], use_font=FONT_SCORE)
```
Another usecase of the print_at method to show the claimed area in a centered way by using `CENTER_X`. here we also display the live-icons. Qix shows you all lives as dark red, and highlights the current one as white:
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
We just call our two new methods in `paint_game()`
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
    active_live = pygame.transform.scale(active_live, (int((3.0/256) * WIDTH), int((3.0/256) * HEIGHT)))
    inactive_live, _ = hal_load_image(os.path.join('data', 'qix_live_r.png'))
    inactive_live = pygame.transform.scale(inactive_live, (int((3.0/256) * WIDTH), int((3.0/256) * HEIGHT)))
    [...]
```
## Endresult Day 2:
[See complete file  here](/YogaSurfTech/pyqix/blob/6c9174cc4c5d3e0546e6384e8c4875256788921c/pyqix.py)
So we have now set our stage. Everything is in place to start with the first interactive part: The player itself. 