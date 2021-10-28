## adding script commands for second ("opponents") part
The second part shows all opponents in the game in a non-game scenario. The Items are animated, walk a little bit, then stop and a litte text explains what they are. We have nearly all tools available to do this but we need two more commands:
* INIT (initializes game object)
* WAIT (pauses script until target reaches destination point)
The Qix will not be animated now, as this is implemented in the next commit so we show only a message:
[(Diff view)](/YogaSurfTech/pyqix/commit/9e25663ede21b5b49b02828e14a2572739a64009)
This is a small helper function to convert the script argument into the correct constant to enable the different game opponents:
```python
def extract_game_element(regex_match):
    item = regex_match.group(1)
    index = VIS_QIX
    if item == "qix":
        index = VIS_QIX
    if item == "sparx":
        index = VIS_SPARX
    if item == "fuse":
        index = VIS_FUSE
    return index
```
This method returns the waiting function for a sparx or fuse to reach a specific point:
```python
def read_wait_node(regex_match):
    item = regex_match.group(1)
    x = int(regex_match.group(2))
    y = int(regex_match.group(3))
    return [script_wait, item, [x, y]]
```
This function initializes the sparx or qix. Note that it does the initialization directly not by delivering a function.
```python
def read_init_node(regex_match):
    global element_visibility, element_movement
    index = extract_game_element(regex_match)
    if index == VIS_QIX:
        init_qix(index_player=current_player)
    if index == VIS_SPARX:
        reset_sparx(current_player, player_pos=player_start)
    element_visibility[index] = not element_visibility[index]
    element_movement[index] = element_visibility[index]
```
Here is the function to wait for an opponent to reach a specified position. It is added to the `draw_buffer` and checks the item's position on every call and returns `True` and awakens the script again so it will continue: 
```python
def script_wait(entity, position):
    global attract_sleep, all_sparx, fuse
    entity_pos = [0, 0]
    if entity == "fuse":
        entity_pos = fuse[:2]
    if entity == "sparx":
        entity_pos = all_sparx[0][:2]
    if vector_equal(entity_pos, position, epsilon=2.5):  # TODO: is not exact
        if entity == "sparx":
            all_sparx[0][2] = all_sparx[1][2] = 0   # if target reached, set speed = 0
        if entity == "fuse":
            fuse[2] = fuse_sleep * 0.95    # if target reached, set wait time to 95%
        attract_sleep = False
        return True
    else:
        attract_sleep = True
        return False
```
Here are our two new commands defined: `INIT` will execute everything inside `read_init_node` as it was described above, while `WAIT` adds the `script_wait()`-function to the `draw_buffer` and leaves the reading loop, so the script execution will wait until the opponent reached its target:
```python
def handle_attract_movement():
    [...]
        "INIT": (r'INIT\s*\(\s*(qix|sparx|fuse)\s*\)\.*', read_init_node, 0),
        "WAIT": (r'WAIT\s*\(\s*(sparx|fuse)\s*,\s*(\d+)\s*,\s*(\d+)\s*\).*',
                 read_wait_node, LEAVE_LOOP | ADD_TO_BUFFER),
    [...]
```
And that is it. Now you can enjoy the second part of the attract mode were your opponents are demonstrated. Unfortunately the Qix is not shown as we implement this functionality in our next commit

## finishing attract mode by completing 3rd part (demogame)
The last part is the most impressive one: a complete game prerecorded and performed by the computer itself. However, as the Qix is randomly controlled, how can we use a pre-recorded path? For this we need to remote-control the qix as well. So we implement two last commands:
* KILL kill styx
* move_qix remote control qix by coordinates from a  json file

[(Diff view)](/YogaSurfTech/pyqix/commit/920661c9e97ca85a7df2f3f484eb7299b46026fd)
To remote control ou qix we need to add some new global variables. This is first the `qix_rc`, containing the movement data of the qix, then `qix_rc_counter` which counts the frames the qix does not change its direction and then `qix_rc_index` which points to the current qix movement in `qix_rc`:
```python
qix_rc = []  # remote control data for attractmode
qix_rc_counter = 0
qix_rc_index = 0
```
Now we need to add in all qix-related -functions an if clause to check if the `qix_rc` is set:
```python
def qix_change_color(index):
    [...]
    if qix_rc is not None:
        return qix_rc[qix_rc_index]["color"]
```
Here we read the delivered json file and initialize the `qix_rc`. We also transform the colors from strings to colorvalues by a simple look-up  dictionary:
```python
def read_qixroute_node(regex_match):
    retval = []  # (point1, v1, point2, v2, framecount, color)
    # regex =r'(\s*\(\s*(\d+)\s*,\s*(\d+)\s*\)\s*,\s*\(\s*([\+\-]?\d+)\s*,\s*([\+\-]?\d+)\s*\)\s*;\s*\(\s*(\d+)\s*,
    # \s*(\d+)\s*\)\s*,\s*\(\s*([\+\-]?\d+)\s*,\s*([\+\-]?\d+)\s*\)\s*(;)?)?\s*(RED|BLUE|GREEN|END)?\s*((\d+)\s
    # [fF]rames)?'
    color_2_index = {"BLUE": BLUE, "GREEN": GREEN, "RED": RED}
    with open(os.path.join("data", regex_match.group(1)), ) as fp:
        retval = json.load(fp)
    for item in retval:
        item["color"] = color[color_2_index[item["color"]]]
    element_visibility[VIS_QIX] = element_movement[VIS_QIX] = True
    init_qix(index_player=current_player, remote_control=retval)
```
The `kill_player()`-function sets a default to the qix_kill parameter to allow the script command to kill the Styx.
```python
def kill_player(qix_kill=True):
```
This method moves the qix with the data from `qix_rc`. It adds the current velocities from the data to the current positions and waits the given number of frames until its moves to the next data set by incrementing `qix_rc_index`
```python
def qix_move_rc():
    global qix_rc_counter, qix_rc_index
    pt1 = [qix_coords[current_player][0][-1][0] + qix_rc[qix_rc_index]["v1"][0],
           qix_coords[current_player][0][-1][1] + qix_rc[qix_rc_index]["v1"][1]]
    pt2 = [qix_coords[current_player][0][-1][2] + qix_rc[qix_rc_index]["v2"][0],
           qix_coords[current_player][0][-1][3] + qix_rc[qix_rc_index]["v2"][1]]
    qix_rc_counter += 1
    if qix_rc_counter == qix_rc[qix_rc_index]["framecount"]:
        qix_rc_counter = 0
        qix_rc_index += 1
        if qix_rc_index == len(qix_rc):
            qix_rc_index -= 1  # stay on last entry (for getting  color after return)
            element_movement[VIS_QIX] = False  # disable move
    return [pt1[0], pt1[1], pt2[0], pt2[1]]
```
Again, we branch here if the `qix_rc`is not `None`
```python
def qix_move(q):
    [...]
    if qix_rc is not None:
        return qix_move_rc()
    [...]
```
The last two script commands: `KILL` will directly call the `kill_player()`-function and `move_qix` will read the given file and stores it into `qix_rc`. Both commands are not manipulating the `draw_buffer`
```python
def handle_attract_movement():
    [...]
    "KILL": (r'', kill_player, DIRECT_CALL),
    [...]
    "move_qix": (r'move_qix\((.+)\)', read_qixroute_node, LEAVE_LOOP)
    [...]
```
In the following  function we add the `qix_rc`-method to the qix initialization:
```python
def init_qix(index_player=-1, remote_control=None):
    global qix_coords, qix_speed, qix_rc, qix_rc_counter, qix_rc_index
    if index_player == -1:
        index_player = current_player
    if remote_control is None:
        qix_rc = None
        [...]
    else:
        qix_rc = remote_control
        qix_rc_counter = 0
        qix_rc_index = 0
        for q in range(max_qix[index_player]):
            qix_speed[q] = [qix_rc[0]["v1"][0], qix_rc[0]["v1"][1],
                            qix_rc[0]["v2"][0], qix_rc[0]["v2"][1]]
            qix_coords[index_player][q] = []
            for index in range(0, 7):
                qix_coords[index_player][q].append(
                    [qix_rc[0]["p1"][0], qix_rc[0]["p1"][1],
                     qix_rc[0]["p2"][0], qix_rc[0]["p2"][1],
                     qix_rc[0]["color"]])
```
And now we have a working Attract Mode! We are near to our goal. There is a last commit to make ourpygame project even more similar to the arcade and this is the wipe screen during game start and game over:
## add wipe on starting a new game or advancing a level
If you look closely you will recognize that the game does not directly start on pressing the start button, but there is a brief animation clearing the screen in a left to right wipe. As we already implemented the wipe function for our attract mode, this time we use this function in our game(while before we used our game functions in our attract mode)
[(Diff view)](/YogaSurfTech/pyqix/commit/dcdecddf6276b8c63cb9c43bbf4f8414e4c343f6):
We need a (last) global variable to signal that we want to start the game (after the wipe)
```python
start_game_wipe = 0 # signaling a starting game during the wipe
```
We are using a second _static_ variable like the `wait_counter` to have the start_time recorded for the wipe:
```python
def set_game_mode(mode):
    [...]
    paint_game.wait_counter = paint_game.start_time = -1
```
Into our `paint_wipe()`-function we add the call to reset the game after the wipe:
```python
def paint_wipe(direction, duration, start_time, arg_start, arg_end, fullscreen=False):
    global attract_sleep, draw_buffer, start_game_wipe
    [...]
        if start_game_wipe != 0:
            reset(start_game_wipe)
            start_game_wipe = 0
    [...]
```
The `paint_game()`-function has a big change but it adds basically only 3 lines with setting the `paint_game.start_time` and calling the `paint_wipe()`-function with custom parameters(please consult the diff, as I have shorten the changes here for brevity):
```python
def paint_game():
    [...]
    if game_mode == GM_LEVEL_ADVANCE:
        if paint_game.wait_counter == -1:  # waits for the wipe
            paint_game.wait_counter = frame_counter
            paint_game.start_time = get_time()  # stores the start time of the wipe
        frames = frame_counter - paint_game.wait_counter
        paint_claimed_and_lives()
        if frames < 75 and paint_game.start_time != -1:
            if paint_wipe("right", 50 * SKIP_TICKS, paint_game.start_time, 0, 0):
                paint_game.start_time = -1
                reset_playfield(current_player)
        else:
            paint_playfield()
            [...]
            if frames > 230:
                if paint_game.start_time == -1:
                    paint_game.start_time = get_time()
                if paint_wipe("up", 50 * SKIP_TICKS, paint_game.start_time, 0, 0):
                    scores[current_player] += bonus
                    set_game_mode(GM_GAME)
                    init_level(current_player)
                    play_sound('background')
    if game_mode == GM_GAMEOVER:
        [...]
        if (frame_counter - paint_game.wait_counter) > 2.5 * TPS:
            if paint_game.start_time == -1:
                paint_game.start_time = get_time()
            if paint_wipe("right", 45 * SKIP_TICKS, paint_game.start_time, 0, 0):
                reset_playfield(current_player)
                set_game_mode(GM_HIGHSCORE_ENTRY)
    [...]
    if game_mode == GM_HIGHSCORE:
    [...]
        if (frame_counter - paint_game.wait_counter) > 2.5 * TPS:
            if paint_game.start_time == -1:
                paint_game.start_time = get_time()
            if paint_wipe("up", 45 * SKIP_TICKS, paint_game.start_time, 0, 0):
                init_attractmode()
```
as soon as the `start_game_wipe` in not 0, we stop progressing in our attract script:
```python
def handle_attract_movement():
    [...]
    if not attract_sleep and start_game_wipe == 0: # do not process more events if start_game_wipe was set
```
This is the method to start the game: It stops movement from attract_mode and sets the `start_game_wipe` variable. Then it adds the paint_wipe to the `draw_buffer` to wipe away the attract mode:
```python
def start_game_anim(player_count):
    global element_movement, start_game_wipe
    element_movement = [False, False, False, False]  # stop everything
    start_game_wipe = player_count
    draw_buffer.append([paint_wipe, "right", 15 * SKIP_TICKS, get_time(), 0, 0, True])
```
Last thing to do is to call the `start_game_anim()`-function if you press the start buttons:
```python
def release_key(key):
    [...]
    if key == pygame.K_1:  # "1"-key
        if credit > 0 and game_mode == GM_ATTRACT_MODE:
            start_game_anim(1)
    if key == pygame.K_2:  # "2"-key
        if credit > 1 and game_mode == GM_ATTRACT_MODE:
            start_game_anim(2)
```
## End result day 10
[See complete file here](/YogaSurfTech/pyqix/blob/dcdecddf6276b8c63cb9c43bbf4f8414e4c343f6/pyqix.py).
Now the game is finished! Enjoy a game with friends, try to get beat the highscore and modify the project to your own wishes!
<img src="/YogaSurfTech/pyqix/blob/master/screenshots/day_10.png?raw=true"/>