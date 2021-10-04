## create, init and paint playfield
[(Diff view)](/YogaSurfTech/pyqix/commit/cada0d7c0964abb04fcf96180a2f5e298ed782c8)
Qix does not have many colors, so we will define constants to make our code more readable. Every constant is an index into our list of colors:
<pre>
WHITE = 1
</pre>
then we define the colors from the game. I actually took them from a screenshot of Mame:
<pre>
color = [(0, 0, 0), (255, 255, 255), (255, 255, 73), (217, 92, 74), (128, 128, 128)]
# ------- per player --------
playfield = [[], []]  # the array of vertex, holding the borders of the game</pre>
<pre>
def hal_draw_line(arg_screen, arg_color, point_1, point_2,):
    pygame.draw.line(arg_screen, arg_color, point_1, point_2)
</pre>
<pre>
def draw_list(p_list, arg_color, closed=True):
    upper_limit = len(p_list)
    if not closed:
        upper_limit -= 1
    for index in range(0, upper_limit):
        hal_draw_line(screen, arg_color,
                      p_list[index],
                      p_list[(index + 1) % len(p_list)])
</pre>
<pre>
def paint_playfield():
    draw_list(playfield[0], color[WHITE])
</pre>

<pre>
def paint_game():
    [...]
    paint_playfield()
</pre>
<pre>
def new_playfield():
    x1, y1 = (int(16 * X_SCALE), int(39 * Y_SCALE))
    x2, y2 = (int(240 * X_SCALE), int(239 * Y_SCALE))
    return [(x1, y1), (x1, y2), (x2, y2), (x2, y1)]
</pre>

<pre>
def reset_playfield(index_player):
    global playfield
    playfield[index_player] = new_playfield()
</pre>

<pre>
def init():
    [...]
    reset_playfield(0)
</pre>
## load fonts and live icons and print score, lives and claim

<pre>
CENTER = 3
CENTER_X = 1
CENTER_Y = 2
NO_BLIT = 4     # just return the textual dimensions
FONT_NORMAL = 0
FONT_LARGE = 1
FONT_SCORE = 2
[...]
YELLOW = 2
</pre>

<pre>
fonts = None
</pre>

<pre>
active_live = None
inactive_live = None
[...]frame_counter = 0  # counts the frames (updating qix not every frame)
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
</pre>

<pre>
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
</pre>

<pre>
def paint_score():
    print_at("%d  %s" % (highscore[0][0], highscore[0][1]), (0, 13),
             txt_color=color[YELLOW], center_flags=CENTER_X, anti_aliasing=0)
    for score in range(max_player):      # paint score for both player
        text = fonts[FONT_SCORE].render(str(points[score]), 0, color[WHITE])
        text_pos = text.get_rect()
        text_pos.left = 232 - text_pos.width / X_SCALE
        text_pos.top = (16.0 + score * 11)
        hal_blt(text, text_pos)
</pre>

<pre>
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
</pre>

<pre>
def paint_game():
    [...]
    paint_score()
    [...]
    paint_claimed_and_lives()
</pre>

<pre>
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
</pre>
