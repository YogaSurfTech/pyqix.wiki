## controlling visibility and movement for all game elements
Today we start to implement the Attract Mode of Qix. In this game mode the game itselfs explains and demonstrates the basic game mechanics and describes them with text on screen to the player. From a programmatic view it consists of a lot of carefully timed calls to already existing functions in the form of:
```python
if ABC < time > XYZ :
   do_this()
if DEF < time > UVW:
   do_that()
[...]
``` 
This is first super boring and second nothing to learn new. So I decided to make this a little bit more interesting by using a self-made QIX-script-language and write a small parser to modify the Attract Mode in this script language. This language looks like this:
```
# Layout 1:
TXT, (72, 56)-(190,61), "COPYRIGHT 1981 BY"
TXT, (68, 64)-(193,69), "TAITO AMERICA CORP"
sleep 240
wipe up (16 Frames) from 32 to 30
high_score_table
```
So this is not a turing-complete programming language, but for a fixed sequence of events it does the job. So in the next 2 days we will develop a small regex-based parserwhich will support us to build the Attract Mode to show a non-interactive demo of the game.
The Attract Mode itself is constructed of 4 different parts:
1. Intro screen, showing the Styx and claiming fast and slow areas
2. A small demonstration of the opponents
3. display of highscore table
4. a small demo game showing a typical qix game

So to start easy and small we first introduce a global control to enable and disable the visibility and movement of Qix, Styx, Sparx and Fuse
[(Diff view)](/YogaSurfTech/pyqix/commit/51a346f3ec231a7c89661f2379a6518fdc339348):

While the Diff view shows a lot of modified lines, actually we mostly add on paint_* and move_* functions an if-clause to check the global flags we declared on top. Here we define for better readability 4 new constants as indexes into our two new lists of 4 booleans for controlling the visibility and movement: 
```python
BLACK = VIS_QIX = FONT_NORMAL = 0
WHITE = VIS_SPARX = FONT_LARGE = CENTER_X = 1
DARKGREY = VIS_FUSE = FONT_SCORE = CENTER_Y = 2
YELLOW = VIS_STYX = CENTER = 3
[...]
element_visibility = [False, False, False, False]  # tracks visibility of qix, sparks, fuse and styx
element_movement = [False, False, False, False]  # tracks movement of qix, sparks, fuse and styx
```
For the highscore we disable the STYX as we do not want to show it during the `paint_highscore()`-function:
```python
def paint_highscore():
    element_visibility[VIS_STYX] = False
    [...]
```
We display the sparx only if the controlfield is true:
```python
def paint_sparx():
    if element_visibility[VIS_SPARX]:
    [...]
```
The same is valid for the fuse:
```python
def paint_playerpath():
    [...]
    if fuse[3] and element_visibility[VIS_FUSE]:  # paint fuse
        show_sprite(sprt_fuse, fuse[:2])
```
.. and the Qix..
```python
def paint_qix():
    if element_visibility[VIS_QIX]:
        [...]
```
.. and the player itself:
```python
def paint_player():
    if element_visibility[VIS_STYX]:
        [...]
```
The same we do for controlling the movement. Here we check if the fuse should be moved:
```python
def move_fuse():
    if element_movement[VIS_FUSE]:
        [...]
```
here we check the Qix..
```python
def move_qix():
    global frame_counter, qix_coords, point_of_death
    if element_movement[VIS_QIX]:
        [...]
```
 and the sparx. 
```python
def move_sparx():
    if element_movement[VIS_SPARX]:
        [...]
```
Last point is to initialize the visibility and movement controls in our `reset()`-function:
```python
def reset(num_player):
    global current_player, credit, player_lives, move_mode, fuse, max_qix, qix_coords, \
        trigger_up, trigger_down, trigger_fast, fire_slow, fire_fast, up, down, left, right, \
        is_dead, dead_counter, dead_count_dir, scores, max_player, level,\
        element_visibility, element_movement
        [...]
    element_visibility = [True, True, True, True]
    element_movement = [True, True, True, True]
```
While this did not any new visible features to our project, it is the basic foundation for the next steps.
## build attractmode basic infrastructure and static message
For this commit we start easy again by adding the general functions and infrastructure we need for our attract mode[(Diff view)](/YogaSurfTech/pyqix/commit/80262de67a63a846d0d8b5828f31b2eaba6443df):

For our start this is the additional game mode `GM_ATTRACT_MODE`...
```python
GM_ATTRACT_MODE = "attract_mode"
```
.. and the corresponding `paint_attract_mode()`-function. If you are wondering why we call all other gameelements when we just want to have the text visible, I can tell you that we will use our visibility control implemented in our last commit to avoid displaying these elements:
```python
def paint_attract_mode():
    paint_playerpath()
    paint_player()
    paint_sparx()
    paint_qix()
    print_at("COPYRIGHT 1981 BY", (72, 56))
    print_at("TAITO AMERICA CORP", (68, 64))
```
We call our `paint_attract_mode()`-function in our `paint_game()`-function, if our game is in attract mode. If the game is over, we make sure to re-initialize our attract_mode:
```python
    if GM_ATTRACT_MODE in [game_mode, enter_fill_poly.old_mode]:
        print_at("CREDITS", (0, 22), txt_color=color[YELLOW], center_flags=CENTER_X, anti_aliasing=0)
        print_at("%02i" % credit, (0, 29), txt_color=color[YELLOW], center_flags=CENTER_X, anti_aliasing=0)
        paint_attract_mode()
[...]
        paint_highscore()
        if (frame_counter - paint_game.wait_counter) > 2.5 * TPS:
            init_attractmode()
```
We do not have anything to do in our attract_mode movement for now so we just create a stub..
```python
def handle_attract_movement():
    pass
```
.. and call it from our `handle_movement()`.function
```python
def handle_movement():
    [...]
    if game_mode == GM_ATTRACT_MODE:
        handle_attract_movement()
```
Now we need to initialize our attractmode similar to initializing the game but by making all game elements invisible:
```python
def init_attractmode():
    global player_lives, scores, playfield, move_mode, max_qix, max_player, \
        element_visibility, element_movement
    max_player = 2
    player_lives = [3, 3]
    scores = [195654, 71280]
    max_qix = [1, 1]
    init_qix(0)
    reset_playfield(0)
    reset_sparx(0, player_pos=player_start)
    move_mode = [MM_GRID, 0]
    set_game_mode(GM_ATTRACT_MODE)
    enter_fill_poly.old_mode = GM_ATTRACT_MODE
    element_visibility = [False, False, False, False]
    element_movement = [False, False, False, False]
```
As the last step we need to be able start a new game not only in gameover or highscore mode, but also in attract mode:
```python
def release_key(key):
    [...]
    if key == pygame.K_1: # "1"-key
        if credit > 0 and game_mode in [GM_GAMEOVER, GM_HIGHSCORE, GM_ATTRACT_MODE]:
            reset(1)
    if key == pygame.K_2:  # "2"-key
        if credit > 1 and game_mode in [GM_GAMEOVER, GM_HIGHSCORE, GM_ATTRACT_MODE]:
            reset(2)
```
Now you should be seeing the title and copyright message of the Qix while not playing a game.
While this is duller than the change of Game over sign and highscore list we will make this happen in our next step:
## implement scripts first commands:
Now we have set up the infrastructure and functions, we will create the first qix-script and will "execute" it in our attract mode. To make this work we need to:
* load the qix-script
* read it line-by-line
* recognize commands
* implement a parsing of these commands to extract parameters
* create functions to perform these commands or store them in a "draw-buffer"
For example a `TXT` command in our script message will be displayed on screen. So this means we need to store this message (and the coordinates!) in our `draw_buffer` and show them for a specified amount of time (which is done by the `sleep` command). In this commit we build  the first commands and the parsing and management structure to maintain the  `draw_buffer`. The 4 commands we implement are:
* TXT
* sleep
* wipe
* highscore

[(Diff view)](/YogaSurfTech/pyqix/commit/2daf6106fa9bc0b4014611330a610a8095b79aad):
```python
import re
[...]
attract_file = os.path.join('data', 'attract_script.txt')
attract_script = []  # contents of the attract script
draw_buffer = []  # keeps the content of the screen for several frames
attract_index = 0  # current line of processed attractmode script
attract_sleep = False  # pause attract mode script until False
```

```python
def extract_node(script_line, funct, regex):
    regex = re.compile(regex)
    result = regex.match(script_line)
    if result is not None:
        return funct(result)
    return None
```

```python
def read_text_node(regex_match):
    x = int(regex_match.group(1))
    y = int(regex_match.group(2))
    text = regex_match.group(5)
    return [text_attract, text, (x, y)]
```

```python
def read_sleep_node(regex_match):
    global attract_sleep
    until = get_time() + int(regex_match.group(1)) * SKIP_TICKS
    attract_sleep = True
    return [sleep, until]
```

```python
def read_wipe_node(regex_match):
    direction = regex_match.group(1)
    duration = int(regex_match.group(2))
    wipe_start = wipe_end = 0
    if regex_match.groups()[4] is not None:
        wipe_start = int(regex_match.groups()[4])
    if regex_match.groups()[7] is not None:
        wipe_end = int(regex_match.groups()[7])
    return [paint_wipe, direction, duration * SKIP_TICKS, get_time(), wipe_start, wipe_end]
```

```python
def text_attract(text, coords):
    print_at(text, coords, use_font=FONT_NORMAL)
    return False
```

```python
def sleep(until):
    global attract_sleep
    if get_time() > until:
        attract_sleep = False  # continue attract script
        return True
    return False
```

```python
def paint_attract_mode():
    global draw_buffer
    paint_playerpath()
    paint_player()
    paint_sparx()
    paint_qix()
    remove_indexes = []
    for index in range(len(draw_buffer)):
        elem = None
        if index < len(draw_buffer):  # wipe will clear the draw_buffer therefore we need to check
            elem = draw_buffer[index]
        if elem is not None:
            if len(elem) == 1:
                elem[0]()
            else:
                if elem[0](*elem[1:]):
                    remove_indexes.append(index)
    if len(draw_buffer) > 0:
        remove_indexes.reverse()
        for index in remove_indexes:
            del draw_buffer[index]
```

```python
def paint_wipe(direction, duration, start_time, arg_start, arg_end, fullscreen=False):
    global attract_sleep, draw_buffer
    retval = False
    progress = (get_time() - start_time) / float(duration)
    if progress >= 1:
        attract_sleep = False
        draw_buffer = []
        retval = True
    else:
        attract_sleep = True
    rect = new_playfield
    rect = [[rect[0][0] + 1, rect[0][1] + 1], [rect[2][0] - 1, rect[2][1] - 1]]
    if fullscreen:
        rect = [[0, 0], [GAME_WIDTH, GAME_HEIGHT]]
        arg_start = arg_end = 0
    dx = (rect[1][0] - rect[0][0] - arg_start - arg_end) * progress
    dy = (rect[1][1] - rect[0][1] - arg_start - arg_end) * progress
    if direction == "up":
        rect[1][1] = rect[1][1] - arg_start
        rect[0][1] = rect[1][1] - dy
    if direction == "down":
        rect[0][1] = rect[0][1] + arg_start
        rect[1][1] = rect[0][1] + dy
    if direction == "left":
        rect[1][0] = rect[1][0] - arg_start
        rect[0][0] = rect[1][0] - dx
    if direction == "right":
        rect[1][0] = rect[1][0] + arg_start
        rect[1][0] = rect[0][0] + dx
    hal_draw_rect(rect[0], rect[1], color[BLACK])
    return retval
```

```python
def handle_attract_movement():
    leave_loop = False
    DIRECT_CALL = 1       # the function will directly be called and not put into the buffer
    ADD_TO_BUFFER = 2     # the return value is added to the display buffer
    LEAVE_LOOP = 4        # after processing this line, the script will leave the read loop
    DIRECT_TO_BUFFER = 8  # the function should be directly added to display buffer
    tokens = {
        "TXT": (r'TXT,\s*\(\s*(\d+)\s*,\s*(\d+)\s*\)\s*-\s*\(\s*(\d+),\s*(\d+)\s*\),\s*"(.+)"',
                read_text_node, ADD_TO_BUFFER),
        "high_score_table": (r'', paint_highscore, DIRECT_TO_BUFFER),
        "sleep": (r'sleep\s*(\d+).*', read_sleep_node,  LEAVE_LOOP | ADD_TO_BUFFER),  # returns sleep a method
        "wipe": (r'wipe (.+?) \((\d+) [Ff]rames\)\s*((from)\s+(\d+))?\s*((to)\s+(\d+))?',
                 read_wipe_node,  LEAVE_LOOP | ADD_TO_BUFFER),
    }
    if not attract_sleep:
        while True:
            script_line = next_scriptline()
            if not script_line.startswith("#"):
                for token_id in tokens.keys():
                    if script_line.startswith(token_id):
                        regex = tokens[token_id][0]
                        function = tokens[token_id][1]
                        flags = tokens[token_id][2]
                        if flags & LEAVE_LOOP:
                            leave_loop = True
                        if flags & DIRECT_CALL:
                            function()
                        elif flags & DIRECT_TO_BUFFER:
                            draw_buffer.append([function])
                        else:
                            retval = extract_node(script_line, function, regex)
                            if flags & ADD_TO_BUFFER:
                                draw_buffer.append(retval)
                        break
            if leave_loop:
                break
```

```python
def next_scriptline():
    global attract_index
    script_line = attract_script[attract_index].strip()
    attract_index += 1
    if attract_index >= len(attract_script):
        init_attractmode()
    return script_line
```

```python
def init_attractmode():
    global player_lives, scores, move_mode, max_qix, max_player, \
        attract_sleep, attract_index, element_visibility, element_movement, draw_buffer
    draw_buffer = []
    max_player = 2
    player_lives = [3, 3]
    scores = [195654, 71280]
	@@ -1589,13 +1732,15 @@ def init_attractmode():
    move_mode = [MM_GRID, 0]
    set_game_mode(GM_ATTRACT_MODE)
    enter_fill_poly.old_mode = GM_ATTRACT_MODE
    attract_index = 0
    attract_sleep = False
    [...]
```

```python
def init():
    global window_surface, screen, logo, fonts, game_over, active_live, inactive_live, player_lives, player_coords,\
        move_mode, fuse, sprt_fuse, sprt_sparx, sprt_supersparx, highscore, max_qix, qix_coords, attract_script
    [...]
    with open(attract_file) as fp:
        attract_script = fp.readlines()
    init_attractmode()
```
## adding script commands for first part:
[(Diff view)](/YogaSurfTech/pyqix/commit/8703647359c3bc1ab98d175cb304208ca36c7dd8)

## End result day 9
<img src="/YogaSurfTech/pyqix/blob/master/screenshots/day_09.png?raw=true"/>