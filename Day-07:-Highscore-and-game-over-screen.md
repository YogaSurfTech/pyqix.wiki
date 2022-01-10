## implementing game over and restart of game
Most game projects are dying exactly here: gameplay is finished but the motivation is low to complete the game, so people tend to stash the project and start on something new. So now we will add more small features and we try to learn more about programming games or python in general. So we start our day with an easy task to display a gameover message and being able to restart the game
[(Diff view)](/YogaSurfTech/pyqix/commit/6cb009fa394388be8be4f1b1ff140de15f93dae5):

For this we need to introduce a new variable called `game_mode` which holds the current mode the game is in. Currently we have only 2 gamemodes, game or game_over but later we may need more. Also we need a game_over logo and the fitting coordinates to show it:
```python
GM_GAME = "game"
GM_GAMEOVER = "game_over"
[...]
game_over = None
[...]
game_mode = GM_GAMEOVER
[...]
game_over_coord = (81, 98)
```
As the game_mode is from central meaning we want to have a function to set it (so it is easier to debug a game_mode change)
```python
def set_game_mode(mode):
    global game_mode
    game_mode = mode

```
Here is our modification of the paint method where we are painting different elements depending on our game mode
```python
def paint_game():
    hal_blt(logo, (24, 16))
    paint_score()
    if game_mode == GM_GAME:
        paint_playfield()
        paint_claimed_and_lives()
        paint_playerpath()
        paint_player()
        paint_sparx()
        paint_qix()
    if game_mode == GM_GAMEOVER:
        paint_playfield()
        paint_claimed_and_lives()
        hal_blt(game_over, game_over_coord)
```
During revive we need to set the mode to game over, if no live is available anymore:
```python
def revive_player():
    global dead_count_dir, player_coords, players_path, player_lives, current_player
    player_lives[current_player] -= 1
    if player_lives[current_player] > 0:
        dead_count_dir = -1
        reset_player_pos()
        reset_sparx(current_player)
    else:
        set_game_mode(GM_GAMEOVER)
```
The game mode is also very important for our `handle_movement()`-function where all our game-logic happens.  Basically we handle the movement only in mode `GAME`, in `GAME_OVER` we directly exit:
```python
def handle_movement():
    global move_mode, is_dead, dead_counter, dead_count_dir
    if game_mode == GM_GAME:
        if is_dead:
            dead_counter += dead_count_dir * SKIP_TICKS
            if dead_counter <= 0:
                dead_count_dir = 0
                is_dead = False
            if dead_count_dir < 0:
                move_qix()
        else:
            movement = [0, 0]
            if fire_fast and move_mode == MM_SPEED_SLOW:
                move_mode = MM_SPEED_FAST
            if left:
                movement[0] -= 1
            if right:
                movement[0] += 1
            if up:
                movement[1] -= 1
            if down:
                movement[1] += 1
            if player_lives[current_player] > 0:
                candidate = move_player(movement)
                if move_mode[0] == MM_VERTICAL or move_mode[0] == MM_HORIZONTAL:
                    if candidate == player_coords[current_player] and not half_frame_rate:
                        move_fuse()
                player_coords[current_player] = candidate
                move_sparx()
                move_qix()
```
Now we come to the interesting point: _restarting_ the game. For this we need to split our current `init()`-function into an initialization part and a reset part. Initialization is done only once (loading graphics, etc) and reset() will (re)initialize the game so it can start. First part is resetting the playfield, which needs to set `playfield` to the initial form, deleting `old_polys`, `old_poly_colors` and `players_path`:
```python
def reset_playfield(index_player):
    global playfield, old_polys, old_poly_colors, players_path
    playfield[index_player] = new_playfield
    old_polys[index_player] = []  # the polys which were the borders before (need for sparx movement)
    old_poly_colors[index_player] = []  # the colors of the polys (fast or slow)
    players_path = []  # the path the player will draw on screen
```
Here we reset the rest of the game, for exampel starting player, live counters, move_mode etc. We just cut out a lot of stuff from `init()`-function and place it here:
```python
def reset():
    global current_player, player_lives, player_coords, move_mode, fuse, max_qix, qix_coords, \
        fire_slow, fire_fast, up, down, left, right, is_dead, dead_counter, dead_count_dir, scores
    current_player = 0
    reset_playfield(0)
    player_lives = [start_player_lives, start_player_lives]
    player_coords = [player_start, player_start]
    move_mode = [MM_GRID, MM_SPEED_SLOW]
    fuse = [0, 0, 0, False]  # fuse hunts player, if he draws a line and stops[x,y,sleep_timer,visible]
    scores = [0, 0]
    reset_sparx(0)
    max_qix = [1, 1]
    qix_coords = [[[], []], [[], []]]  # 2 qixes with x x/y coordinate of qix
    init_qix(0)
    set_game_mode(GM_GAME)
    fire_slow = fire_fast = up = down = left = right = is_dead = False
    dead_counter = calc_max_exploding_line_steps()
    dead_count_dir = -1
    is_dead = True
```
And in `init()` we load and scale the game_over image and set the initial game mode to `GAME_OVER` (as an arcade game we do not give any freebies :) )
```python
def init():
    global window_surface, screen, logo, fonts, game_over, active_live, inactive_live, player_lives, player_coords\
           move_mode, fuse, sprt_fuse, sprt_sparx, sprt_supersparx, max_qix, qix_coords
    [...]
    game_over, _ = hal_load_image(os.path.join('data', 'qix_game_over.png'))
    game_over = pygame.transform.scale(game_over,  (int(91 * X_SCALE), int(17 * Y_SCALE)))
    [...]
    set_game_mode(GM_GAMEOVER)
```
As the game starts in game over mode, how do we start it? by pressing either "1" or "2" key 
```python
def release_key(key):
    [...]
    if key == pygame.K_1:  # "1"-key
        reset()
    if key == pygame.K_2:  # "2"-key
        reset()
```
A small detail: the Sparx respawn should not be counting down during game over:
```python
def gameloop():
if not is_dead and player_lives[current_player] > 0 and game_mode==GM_GAME:
                    tick_sparc_respawn()
    [...]
```
Here the additional description of our new functional keys:
```python
if __name__ == '__main__':
    [...]     
    print("<1>, <2> start one player game")
```

## implementing credits
We started already with the arcade simulation of starting a game, so we should continue here to simulate to add some coins and count up the credits. This is a very small detail and a low-hanging fruit [(Diff view)](/YogaSurfTech/pyqix/commit/04973f26acaa648439a3368d8c434993a05b8a41):
First we need another global variable for keeping track of the credits:
```python
credit = 0
```
If the game is over we display the credits:
```python
def paint_game():
    [...]
    if game_mode == GM_GAMEOVER:
        [...]
        print_at("CREDITS", (0, 22), txt_color=color[YELLOW], center_flags=CENTER_X, anti_aliasing=0)
        print_at("%02i" % credit, (0, 29), txt_color=color[YELLOW], center_flags=CENTER_X, anti_aliasing=0)
```
On restarting the game, we subtract a credit
```python
def reset():
    global current_player, credit, player_lives, player_coords, move_mode, fuse, max_qix, qix_coords, \
        fire_slow, fire_fast, up, down, left, right, is_dead,dead_counter, dead_count_dir, move_mode 
    [...]
    credit -= 1
```
If you can use credits we need to add them as well, luckily we just can simulate the insertion of a coin. We are orienting us (as all other keys already) on the de-facto MAME-standard by using "5" and "6" keys and stop on a limit of 30 coins (like the original arcade)
```python
def press_key(key):
    [...]
    if key == pygame.K_5:
        credit += 1
    if key == pygame.K_6:
        credit += 2
    if credit > 30:
        credit = 30
```
Now we check for sufficient credits before starting the game
```python
def release_key(key):
    [...]
    if key == pygame.K_1:  # "1"-key
        if credit > 0:
            reset()
    if key == pygame.K_2:  # "2"-key
        if credit > 2:
            reset()
```
And add the obligatory information into our printed message:
```python
if __name__ == '__main__':
    [...]
    print("<5>, <6> throw in 1 / 2 credits")
```

## implementing display of highscore table
Old arcades had always highscore tables so if you were good in a game, you could show-off to your friends (at least until the next power-cycle as they were usually not stored somewhere). We already added the list of highscores into the game at a very early commit, but only used the first entry. This will change now by this commit 
[(Diff view)](/YogaSurfTech/pyqix/commit/cf86a94b8d20e1db117c4e145459a4900a9ea11e):
Our goal is to flip on gameover between game over screen and the highscore list. 
We need another Game_mode to show the Highscore:
```python
GM_HIGHSCORE = "highscore"
```
We need to wait a certain amount of time for the change between game over screen and highscore table. This time we could store in a glbal variable, but to make things more interesting during the polish phase of the game, we add this variable as a "static" variable to the `paint_game()`-function. A static variable exists outside of the scope of a function so it keeps its value even after leaving or reentering the function. We are setting this variable to -1 here to signal a non-valid value:
```python
def set_game_mode(mode):
    global game_mode
    game_mode = mode
    paint_game.wait_counter = -1
```
Here is our paint function which is very straight forward: just print the text of the highscore list:
```python
def paint_highscore():
    print_at("qix KICKERS", (84, 60), color[WHITE], center_flags=CENTER_X, anti_aliasing=0, use_font=FONT_LARGE)
    print_at("SCORE", (59, 90), color[WHITE], center_flags=0x00, anti_aliasing=0, use_font=FONT_LARGE)
    print_at("INITIALS", (147, 90), color[WHITE], center_flags=0x00, anti_aliasing=0, use_font=FONT_LARGE)
    for index in range(10):
        pts, initials = highscore[index]
        dim = print_at(str(pts), (86, (109 + index * 7)), color[YELLOW], center_flags=NO_BLIT, anti_aliasing=0)
        print_at(str(pts), (100-dim[0]/X_SCALE, (109 + index * 7)), color[YELLOW], center_flags=0x00, anti_aliasing=0)
        print_at(str(initials), (168, (109 + index * 7) ), color[YELLOW], center_flags=0x00, anti_aliasing=0)
```
in `paint_game()` we are now utilizing the `paint_game.wait_counter` variable to measure the in-game time to wait 2.5 sec and then switch between game over and highscore, note that the static variable will always be resetted to -1 in `set_game_mode`:
```python
def paint_game():
    [...]
    if game_mode == GM_GAMEOVER:
        if paint_game.wait_counter == -1:
            paint_game.wait_counter = frame_counter
    [...]
        if (frame_counter - paint_game.wait_counter) > 2.5 * TPS:
            reset_playfield(current_player)
            set_game_mode(GM_HIGHSCORE)
    if game_mode == GM_HIGHSCORE:
        paint_game.wait_counter = getattr(paint_game, 'wait_counter', -1)  # waits for the wipe
        if paint_game.wait_counter == -1:
            paint_game.wait_counter = frame_counter
        paint_playfield()
        print_at("CREDITS", (0, 22), txt_color=color[YELLOW], center_flags=CENTER_X, anti_aliasing=0)
        print_at("%02i" % credit, (0, 29), txt_color=color[YELLOW], center_flags=CENTER_X, anti_aliasing=0)
        paint_highscore()
        if (frame_counter - paint_game.wait_counter) > 2.5 * TPS:
            set_game_mode(GM_GAMEOVER)    
```
And that is all! This was a very small addition but it gives us now a more active game over scenario.
## implementing highscore entryscreen and load/initialize and save highscore table via json
While displaying the highscore table is was a nice addition, we cannot enter it even if we reach a high enough score, which is pretty demotivating, so we will finish the day with implementing the entry screen after the game is over and loading and string the highscore table to motivate you to measure yourself with friends. Today we add a complete new game mode with a separate handling of inputs, displaying and also storing the high score list 
[(Diff view)](/YogaSurfTech/pyqix/commit/d93aab62ec7924651d008f945b3385ecab932ed6):
For reading and storing data from and to disk the most flexible format is json. The library will help us greatly and makes reading and storing the high score table a 2 liner. We define the new game mode and define the filename,  a string with three chars to store user input, the current character index, the list of characters to loop through and a variable to store the current user input. 
We also introduce three new booleans for signaling the moment the user hits one of the buttons we use for controlling the high score entry.
```python
import json
[...]
GM_HIGHSCORE_ENTRY = "highscore_entry"
[...]
highscore_file = os.path.join("data", "highscore.dat")
[...]
new_highscore_entry = "..."
entry_index = 0
entry_chars = "ABCDEFGHIJKLMNOPQRSTUVWXYZ 012345789<."
entry_accumulator = 0
trigger_up = trigger_down = trigger_fast = fire_slow = fire_fast = up = down = left = right = False
```
The paint method is straight forward: we paint the highscore and add three lines of instructions and then we paint the current user input:
```python
def paint_highscore_entry():
    paint_highscore()
    print_at("SIGN UP", (104, 72))
    print_at("MOVE JOYSTICK UP OR DOWN", (48, 216))
    print_at("PRESS FAST TO ENTER", (66, 226))
    print_at(new_highscore_entry, (116, 196), color[WHITE], use_font=FONT_LARGE)
```
We link the new game mode to be set after game over screen is and then we check if the player earned an entry and calls the `paint_highscore_entry()`-function, otherwise the state is directly changed to display the highscore.
```python
def paint_game():
    [...]
    if game_mode == GM_GAMEOVER:
        [...]
        if (frame_counter - paint_game.wait_counter) > 2.5 * TPS:
            reset_playfield(current_player)
            set_game_mode(GM_HIGHSCORE_ENTRY)
    if game_mode == GM_HIGHSCORE_ENTRY:
        paint_claimed_and_lives()
        if points[current_player] > highscore[-1][0]:
            paint_highscore_entry()
        else:
            set_game_mode(GM_HIGHSCORE)
```
Here we handle the userinput: up for moving to the next letter, down the previous one and fast for setting the letter and moving to the next. If three letters are given the Entry is inserted into the `highscore` list and saved to disk with the usage of the json module. After this the game state is set to showing the high score list.
```python
def handle_movement():
    global move_mode, is_dead, dead_counter, dead_count_dir,\
        entry_accumulator, new_highscore_entry, entry_index, highscore
    if game_mode == GM_HIGHSCORE_ENTRY:
        entry_accumulator += 1
        if entry_accumulator > TPS / 8 or trigger_down or trigger_up or trigger_fast:  # 1/4 second for letter updates
            entry_accumulator = direction = 0
            if up:
                direction = 1
            if down:
                direction = -1
            if trigger_fast:
                entry_index += 1
                if entry_index < 3:
                    lst_entry = list(new_highscore_entry)
                    lst_entry[entry_index] = lst_entry[entry_index - 1]
                    new_highscore_entry = ''.join(lst_entry)
                else:
                    entry_index = 0
                    for index in range(len(highscore)):
                        if highscore[index][0] < points[current_player]:
                            highscore.insert(index, [points[current_player], new_highscore_entry])
                            highscore = highscore[:10]
                            new_highscore_entry = "..."
                            points[current_player] = 0
                            with open(highscore_file, "w") as fp:
                                json.dump(highscore, fp)
                            break
                    set_game_mode(GM_HIGHSCORE)
            current_char = new_highscore_entry[entry_index]
            current_index = entry_chars.index(current_char)
            current_index = (current_index + direction) % len(entry_chars)
            lst_entry = list(new_highscore_entry)
            lst_entry[entry_index] = entry_chars[current_index]
            new_highscore_entry = ''.join(lst_entry)
    [...]
```
we reset the trigger boolean variables in our reset() function:
```python
def reset():
    global current_player, credit, player_lives, player_coords, move_mode, fuse, max_qix, qix_coords, \
            trigger_up, trigger_down, trigger_fast, fire_slow, fire_fast, up, down, left, right, \
            is_dead,dead_counter, dead_count_dir, move_mode 
    [...]
    trigger_up = trigger_down = trigger_fast = fire_slow = fire_fast = up = down = left = right = is_dead = False
```
In our `init()`-function we search for the highscore file and load it. If anything happens (jayson corrupt, read/write error), we catch the eception and initialize the standard highscore list.
```python
def init():
    global window_surface, screen, logo, fonts, game_over, active_live, inactive_live, \
        sprt_fuse, sprt_sparx, sprt_supersparx, highscore
    [...]
if os.path.exists(highscore_file):
        try:
            with open(highscore_file) as fp:
                highscore = json.load(fp)
        except OSError:
            highscore = [(30000, "QIX") for i in range(10)])
```
in `press_key()` we set additional to our up, down or fast variables also the trigger variables to signal that a button was just pressed:
```python
def press_key(key):
    global pressed_keys, left, right, up, down, fire_slow, fire_fast, trigger_up, trigger_down, trigger_fast, credit
    [...]
    if key == pygame.K_UP and pygame.K_DOWN not in pressed_keys:
        up = trigger_up = True
    if key == pygame.K_DOWN and pygame.K_UP not in pressed_keys:
        down = trigger_down = True
    [...]
    if key == pygame.K_LCTRL:
        fire_fast = trigger_fast = True
```
After handling the movement we reset the trigger variables So a trigger event is only handled once. Otherwise the letters would run much too fast during the input.
```python
def gameloop():  # https://dewitters.com/dewitters-gameloop/
    global frame_counter, trigger_up, trigger_down, trigger_fast
    [...]
            handle_movement()
            trigger_up = trigger_down = trigger_fast = False
    [...]
```
[See complete file here](/YogaSurfTech/pyqix/blob/d93aab62ec7924651d008f945b3385ecab932ed6/pyqix.py) 
## End result day 7
<img src="/YogaSurfTech/pyqix/blob/master/screenshots/day_07.png?raw=true"/>