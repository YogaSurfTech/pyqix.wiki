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
The First thing we need to do is to import the **regular expression** module. Regular expressions ("RegEx") are a complete universe and I totally cannot explain it in any ways to do their importance justice. But on a first glimpse they seem like magic or total nonsense. But make no mistake: If you want to parse files you should use RegEx. They make parsing much simpler and dense: instead of a single line of Regex you may write hundred lines of error-prone, hard to read code parsing and splitting strings and try to make sense out of it and it will be slower than the super optimized RegEx engines.  So for learning regex you can use [https://regexone.com] and for building regex I usually use [https://regex101.com] as it shows you a very good analysis of your matches and groups.
Then we have the filename of our attract script, the contents of it in `attract_script`, the `draw_buffer` keeping the state of our attract mode, the `attract_index` pointing to the last executed line of our attract_script and `attract_sleep` which signals the attract execution to wait for some events (see below how this works):
```python
import re
[...]
attract_file = os.path.join('data', 'attract_script.txt')
attract_script = []  # contents of the attract script
draw_buffer = []  # keeps the content of the screen for several frames
attract_index = 0  # current line of processed attractmode script
attract_sleep = False  # pause attract mode script until False
```
This method is responsible for reading the commands of the script, line by line and converts them into function calls of our python program. It also shows you a very first step into _functional_programming_: the arguments of the function are: 
* the current scriptline (a string)
* a function to be called with the result of the regex parsing
* the regex 

This function then returns whatever the `funct` argument will return when it is called. Yes, you hear right: we give a function as an argument to another function and then call this argument. If the regex does not match, it just returns `None`.  What kind of functions are we supplying as second argument? The following functions, which will extract the script lines data from the regex result.
```python
def extract_node(script_line, funct, regex):
    regex = re.compile(regex)
    result = regex.match(script_line)
    if result is not None:
        return funct(result)
    return None
```
This is the first function to extract a `TXT`-command. 

A RegEx is something like a wildcard matcher on steroids (even this is an unfair simplification). For example you may used in a CMD window a command like `dir *.exe` which will output all files in this directory ending with ".exe". A RegEx can do similar things but with multiple matches and types. For example see this RegEx: `r'sleep\s*(\d+).*'` it matches the string "sleep", 0 or more whitespaces and 1 or more *d*igits. As the digits are in brackets you can get the number in a "group" from the `regex_match` object. vakid examples would be "sleep 5",  "sleep100" or "sleep    1985". Nonmatching commands would be "Sleep 100"(uppercase S), "sllleeeepp 12" (does not start with sleep) or ""sleep x100" (after whitespaces must be digits).


So after this super short and insufficient introduction into RegEx, the `read_text_node()`-function extracts the x and y coordinates and the string and returns a list of another function, `text_attract` and its arguments(`text, (x, y)`) as a list: 
```python
def read_text_node(regex_match):
    x = int(regex_match.group(1))
    y = int(regex_match.group(2))
    text = regex_match.group(5)
    return [text_attract, text, (x, y)]
```
here is the sleep node which RegEx expresion we saw above: we return the function sleep and the calculated time to wait: 
```python
def read_sleep_node(regex_match):
    global attract_sleep
    until = get_time() + int(regex_match.group(1)) * SKIP_TICKS
    attract_sleep = True
    return [sleep, until]
```
The next command is the wipe command responsible for clearing the screen by "wiping it from one side to the other it supports for directions and different speeds depending on the duration of the wipe:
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
Here is now the method we returned from our `read_text_node()`-function: It just prints a text at the given coordinates and returns `False`:
```python
def text_attract(text, coords):
    print_at(text, coords, use_font=FONT_NORMAL)
    return False
```
The sleep function was returned by our `read_sleep_node()`-function. This function checks if the given time is reached and sets the global variable `attract_sleep` to `True` and returns `True`, otherwise `False`
```python
def sleep(until):
    global attract_sleep
    if get_time() > until:
        attract_sleep = False  # continue attract script
        return True
    return False
```
The `paint_attract_mode()`-function gets a major overhaul: First it declares the `draw_buffer` global, so it modifies it. Then it paints the normal game elements(, if visible) and then it iterates through the elements in `draw_buffer` (these are the list objects we created in our functions above) and calls them. If the called function returns `True`, its index will be stored in the list `remove_indexes` and after all `draw_buffer` entries are called we reverse the list `remove_indexes` and  remove the entries from the `draw_buffer`. So our functions are controlling if they want to be removed from the attract mode. For example the `sleep()`-function will be called until the time is over then it will be removed from the `draw_buffer` and the global variable `attract_sleep` is set to `True`, continuing the parsing of the next comands:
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
here is the `paint_wipe()`-function, which will paint a growing black rectangle. If the rectangle covers the specified area, it returns `True` but it clears the `draw_buffer` before, effectively clearing the screen.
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
Now we get to the method which binds all the previous functions together. Here happens the parsing of the attract mode script and the filling of the `draw_buffer`. Also we define our script language via a dictionary. Each entry of the dictionary consists of 
* a RegEx extracting the needed parameters
* a function to be called if the regex matches(either directly, directly via `draw_buffer`, or it is the function added as argument to `extract_node`)
* a number of control flags giving more information about the nature of the command and how it should be processed.

The first thing is the definition of the 4 control flags as constants which characterizes our script commands and how the parser should deal with it: 

For example the command `high_score_table` does not need to be parsed further by a RegEx, as it does not have any parameters, so we can define this command as `DIRECT_TO_BUFFER` indicating that the function `paint_highscore` (which we already created 2 days ago) is just added to the `draw_buffer`. 

`LEAVE_LOOP` means the parser will stop parsing new lines after this command, which is usually true for `sleep` and `wipe` command, as they perform some action which usually takes some time. So during this time the `attract_sleep` variable is set to `True` and controlled by any function (usually the last) in our `draw_buffer`

`ADD_TO_BUFFER` means the return value of the function `extract_node` should be added to the `draw_buffer`

`DIRECT_CALL` will directly executes the given function. A good example is `CLS` (implemented in next commit) for clearing the playfield. This command is executed immediately and will not put into the `draw_buffer`

So our general procedure is now:
1. check if `attract_sleep` is `False`(otherwise return)
1. get the next script line
1. check if it is parseable by checking every command in the dictionary `tokens`
1. if token is found, deal with the script_line according to the control flags (add item directly to `draw_buffer`, call `extract_node`)
1. if the `LEAVE_LOOP`control flag was set, leave this function otherwise restart from step 1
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
This is a helper method, which tracks the ending of the script and re-initializes the attractmode again if the last line was reached. this allows the attract mode to loop endlessly.
```python
def next_scriptline():
    global attract_index
    script_line = attract_script[attract_index].strip()
    attract_index += 1
    if attract_index >= len(attract_script):
        init_attractmode()
    return script_line
```
During the initialization we need to clear the `draw_buffer` and reset the two controlling variables `attract_index` and `attract_sleep` to their starting values:
```python
def init_attractmode():
    global player_lives, scores, move_mode, max_qix, max_player, \
        attract_sleep, attract_index, element_visibility, element_movement, draw_buffer
    draw_buffer = []
    [...]
    attract_index = 0
    attract_sleep = False
    [...]
```
In the init function we just add the commands to read the contents of the `attract_file` into `attract_script`
```python
def init():
    global window_surface, screen, logo, fonts, game_over, active_live, inactive_live, player_lives, player_coords,\
        move_mode, fuse, sprt_fuse, sprt_sparx, sprt_supersparx, highscore, max_qix, qix_coords, attract_script
    [...]
    with open(attract_file) as fp:
        attract_script = fp.readlines()
    init_attractmode()
```
Now our attract mode displays the copyright message, waits 4 seconds then clears the screen by wiping up and displays the high score table. You can modify the attract_script and it displays other messages, more messages, you can wipe the screen faster, slower or from other directions without changing _any_ line of python code. To make the attrat mode more interesting,  we add more commands in the next commit.
## adding script commands for first part:
In this commit we add 6 different commands to finish the first part of the attract mode. These commands are:
* CLS (clear playfield)
* DEL (removes text from screen)
* FAST (roams Styx fast)
* GO (moves Styx on playfield)
* SLOW (roams Styx slow)
* X (respawn)

The mechanics are the same as we set them up before, we just add code for these new commands
[(Diff view)](/YogaSurfTech/pyqix/commit/c78a30a249f31ca64021cedd2de98dea5bbb8845):

We make a small modification that the player is not revived in attract mode as this usually is controlled by the script:
```python
def death_anim():
    [...]
    if dead_counter > max_count and game_mode != GM_ATTRACT_MODE: # all lines out of the screen?
```
The DEL node will remove a `print_at` text from the `draw_buffer`. It checks all entries for function and the outputted text, so we can remove text from our output again.
```python
def read_del_node(regex_match):
    text = regex_match.group(1)
    for index in range(len(draw_buffer)):
        t = draw_buffer[index]
        if t is not None and len(t) == 3 and t[0] == text_attract and t[1] == text:
            del draw_buffer[index]
            break
```
This method converts a vector with x and y coordinates to a string describing the direction as text. We need this for the GO command:
```python
def get_direction(delta):
    retval = ""
    if delta[0] > 0:
        retval = "right"
    if delta[0] < 0:
        retval = "left"
    if delta[1] > 0:
        retval = "down"
    if delta[1] < 0:
        retval = "up"
    return retval
```
Here we read the `GO` command, which is also used for `FAST` and `SLOW` and which will instruct the attract mode to move the Styx to a certain place. So far only direct, perpendicular lines are supported. This will return the `move_styx()`-function which we will define below:
```python
def read_goto_node(regex_match):
    global attract_sleep
    speed = direction = None
    mode = regex_match.group(1)
    if mode == "SLOW":
        speed = "slow"
    if mode == "FAST":
        speed = "fast"
    vec_target = (int(regex_match.group(2)), int(regex_match.group(3)))
    vec_delta = vector_sub(vec_target, player_coords[current_player])
    direction = get_direction(vec_delta)
    attract_sleep = True
    return [move_styx, direction, speed, vec_target]
```
The `X` command (like in "x marks the spot") let the Styx spawn at the given position. It sets up the normal spawning process we implemented earlier and returns a sleep function for 1.5 sec. 
```python
def read_x_node(regex_match):
    global dead_counter, dead_count_dir, is_dead, attract_sleep, move_mode
    x = int(regex_match.group(1))
    y = int(regex_match.group(2))
    player_coords[current_player] = [x, y]
    dead_counter = calc_max_exploding_line_steps()
    dead_count_dir = -1
    is_dead = True
    play_sound('spawn')
    element_visibility[VIS_STYX] = True
    attract_sleep = True
    move_mode[0] = MM_GRID
    return [sleep, 1500]
```
This method is the implementation of the GO, FAST and SLOW commands. It "simulates" the pressing of the buttons so that the normal game logic will move the Styx. It then checks if the target was reached and switches of the buttons, sets the Styx to the position and returns `True` to deactivate itself from the `draw_buffer`:
```python
def move_styx(direction, speed, target):
    global up, down, right, left, fire_slow, fire_fast, attract_sleep, player_coords
    up = down = right = left = fire_slow = fire_fast = False
    if speed == "fast":
        fire_fast = True
    if speed == "slow":
        fire_slow = True
    if direction == "up":
        up = True
    if direction == "down":
        down = True
    if direction == "left":
        left = True
    if direction == "right":
        right = True
    if get_direction(vector_sub(target, player_coords[current_player])) != direction or direction == "":
        attract_sleep = False
        up = down = right = left = fire_slow = fire_fast = False
        player_coords[current_player] = target
        return True
    else:
        attract_sleep = True
        return False
```
Another small modification: we disable the adding of the bonus and the level advance during attract mode :
```python
def exit_poly_fill():
    [...]
    if game_mode != GM_ATTRACT_MODE:
        scores[current_player] += bonus
    [...]
    if area_poly[current_player] >= percentage_needed and game_mode != GM_ATTRACT_MODE:
    [...]
```
In revive_player we avoid the switch between player 1 and 2:
```python
def revive_player():
    [...]
    if game_mode != GM_ATTRACT_MODE:
        current_player = (current_player + 1) % max_player
```
And here are our new token definition for our new commands. Note the different usage of the command flags in CLS or DEL all other commands are using `LEAVE_LOOP | ADD_TO_BUFFER` which means the attract script will pauseuntil the action is finished(in these cases the movement or revival of Styx):
```python
def handle_attract_movement():
    [...]
    tokens = {
        "TXT": (r'TXT,\s*\(\s*(\d+)\s*,\s*(\d+)\s*\)\s*-\s*\(\s*(\d+),\s*(\d+)\s*\),\s*"(.+)"',
                read_text_node, ADD_TO_BUFFER),
        "CLS": (r'', reset_playfield, DIRECT_CALL),
        "DEL": (r'DEL,\s*\(\s*\"(.+?)\"\s*\)\.*', read_del_node, 0),
        "GO": (r'(GO|FAST|SLOW),\s*\(\s*(\d+)\s*,\s*(\d+)\s*\)\.*', read_goto_node, LEAVE_LOOP | ADD_TO_BUFFER),
        "SLOW": (r'(GO|FAST|SLOW),\s*\(\s*(\d+)\s*,\s*(\d+)\s*\)\.*', read_goto_node, LEAVE_LOOP | ADD_TO_BUFFER),
        "FAST": (r'(GO|FAST|SLOW),\s*\(\s*(\d+)\s*,\s*(\d+)\s*\)\.*', read_goto_node, LEAVE_LOOP | ADD_TO_BUFFER),
        "X": (r'X,\s*\(\s*(\d+)\s*,\s*(\d+)\s*\)\.*', read_x_node, LEAVE_LOOP | ADD_TO_BUFFER),  # returns a sleep cmd
    [...]
```
In `handle_movement()` we rearrange all if clauses as elif, as the game mode should be handled only once and the game mode for `GM_LEVEL_ADVANCE` is added to do nothing and the default is the usual game logic previous handled by `GM_GAME` but now the `GM_ATTRACT_MODE` is handled by this as well.
```python
def handle_movement():
    [...]
    elif game_mode == GM_LEVEL_ADVANCE:
        return
    else:
        if is_dead:
    [...]
```
We add a default parameter into reset_playfield to use the CLS method during attract mode. as the CLS will directly call reset_player() it cannot provide a parameter.
```python
def reset_playfield(index_player=-1):
    [...]
    if index_player < 0:
        index_player = current_player
    [...]
```
we just removed some unused global declarations which are not needed anymore as these are handled in `reset()`-function
```python
def init_level(index_player):
    global playfield, old_polys, old_poly_colors, players_path, max_qix, area_poly, move_mode
```
we deactivate the background sound during attract mode:
```python
def play_sound(sfx_name, repeat=-1):
    [...]
    if sfx_name != 'background' or game_mode != GM_ATTRACT_MODE:
        sfx_samples[sfx_current_playing].play(repeat)
```
The last two changes are to deactivate the Styx controls during attract mode, so that the user cannot interfere with the Styx: We just encapsulated the controls in this if clause:
```python
def press_key(key):
    [...]
    if game_mode != GM_ATTRACT_MODE:
    [...]

```
And the same for `release_key()`:
```python
def release_key(key):
    [...]
    if game_mode != GM_ATTRACT_MODE:
    [...]
```
[See complete file here](/YogaSurfTech/pyqix/blob/c78a30a249f31ca64021cedd2de98dea5bbb8845/pyqix.py). So now we have the first two parts of the attract mode finished, the claim tutorial and the highscore table. Tomorrow we will add the last two parts of the attract mode by adding the last commands for our scripting language.
## End result day 9
<img src="/YogaSurfTech/pyqix/blob/master/screenshots/day_09.png?raw=true"/>