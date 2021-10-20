## implementing game over and restart of game
[(Diff view)](/YogaSurfTech/pyqix/commit/9dbdabbb4a76c7e16472b92f07cd02ab483e6fd2)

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


```python
def set_game_mode(mode):
    global game_mode
    game_mode = mode

```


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


```python
def revive_player():
```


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


```python
def handle_movement():
    global path_mode, is_dead, dead_counter, dead_count_dir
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
            if fire_fast and path_mode == MM_SPEED_SLOW:
                path_mode = MM_SPEED_FAST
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


```python
def reset_playfield(index_player):
    global playfield, old_polys, old_poly_colors, players_path
    playfield[index_player] = new_playfield
    old_polys[index_player] = []  # the polys which were the borders before (need for sparx movement)
    old_poly_colors[index_player] = []  # the colors of the polys (fast or slow)
    players_path = []  # the path the player will draw on screen
```


```python
def reset():
    global current_player, player_lives, player_coords, move_mode, fuse, max_qix, qix_coords, \
        fire_slow, fire_fast, up, down, left, right, is_dead,dead_counter, dead_count_dir, path_mode
    current_player = 0
    reset_playfield(0)
    player_lives = [start_player_lives, start_player_lives]
    player_coords = [player_start, player_start]
    move_mode = [MM_GRID, MM_SPEED_SLOW]
    path_mode = None  # line mode for drawing current path
    fuse = [0, 0, 0, False]  # fuse hunts player, if he draws a line and stops[x,y,sleep_timer,visible]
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

```python
def init():
    global window_surface, screen, logo, fonts, game_over, active_live, inactive_live, \
        sprt_fuse, sprt_sparx, sprt_supersparx
    [...]
    game_over, _ = hal_load_image(os.path.join('data', 'qix_game_over.png'))
    game_over = pygame.transform.scale(game_over,  (int(91 * X_SCALE), int(17 * Y_SCALE)))
    [...]
    set_game_mode(GM_GAMEOVER)
```

```python
def release_key(key):
    [...]
    if key == pygame.K_1:  # "1"-key
        reset()
    if key == pygame.K_2:  # "2"-key
        reset()
```

```python
def gameloop():
if not is_dead and player_lives[current_player] > 0 and game_mode==GM_GAME:
                    tick_sparc_respawn()
    [...]
```

```python
if __name__ == '__main__':
    [...]     
    print("<1>, <2> start one player game")
```


## implementing credits
[(Diff view)](/YogaSurfTech/pyqix/commit/c3d1e47269172e3920c37ebf336f6ca334537866)

```python
credit = 0
```


```python
def paint_game():
    [...]
    if game_mode == GM_GAMEOVER:
        [...]
        print_at("CREDITS", (0, 22), txt_color=color[YELLOW], center_flags=CENTER_X, anti_aliasing=0)
        print_at("%02i" % credit, (0, 29), txt_color=color[YELLOW], center_flags=CENTER_X, anti_aliasing=0)
```


```python
def reset():
    global current_player, credit, player_lives, player_coords, move_mode, fuse, max_qix, qix_coords, \
        fire_slow, fire_fast, up, down, left, right, is_dead,dead_counter, dead_count_dir, path_mode
    [...]
    credit -= 1
```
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
```python
if __name__ == '__main__':
    [...]
    print("<5>, <6> throw in 1 / 2 credits")
```

## implementing display of highscore table
[(Diff view)](/YogaSurfTech/pyqix/commit/de504b9834076328ffeb07282e53012a0f193b86)
```python
GM_HIGHSCORE = "highscore"
```


```python
def set_game_mode(mode):
    global game_mode
    game_mode = mode
    paint_game.wait_counter = -1
```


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

## implementing highscore entryscreen and load/initialize and save highscore table via json
[(Diff view)](/YogaSurfTech/pyqix/commit/1ffc5747f7e004d0ad6bd2109273c63163ad4448)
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

```python
def paint_highscore_entry():
    paint_highscore()
    print_at("SIGN UP", (104, 72))
    print_at("MOVE JOYSTICK UP OR DOWN", (48, 216))
    print_at("PRESS FAST TO ENTER", (66, 226))
    print_at(new_highscore_entry, (116, 196), color[WHITE], use_font=FONT_LARGE)
```

```python
def paint_game():
    [...]
    if game_mode == GM_GAMEOVER:
        if paint_game.wait_counter == -1:
            paint_game.wait_counter = frame_counter
        paint_playfield()
        print_at("CREDITS", (0, 22), txt_color=color[YELLOW], center_flags=CENTER_X, anti_aliasing=0)
        print_at("%02i" % credit, (0, 29), txt_color=color[YELLOW], center_flags=CENTER_X, anti_aliasing=0)
        hal_blt(game_over, game_over_coord)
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

```python
def handle_movement():
    global path_mode, is_dead, dead_counter, dead_count_dir,\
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
                            fp = open(highscore_file, "w")
                            json.dump(highscore, fp)
                            fp.close()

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

```python
def reset():
    global current_player, credit, player_lives, player_coords, move_mode, fuse, max_qix, qix_coords, \
            trigger_up, trigger_down, trigger_fast, fire_slow, fire_fast, up, down, left, right, \
            is_dead,dead_counter, dead_count_dir, path_mode
    [...]
    trigger_up = trigger_down = trigger_fast = fire_slow = fire_fast = up = down = left = right = is_dead = False
```

```python
def init():
    global window_surface, screen, logo, fonts, game_over, active_live, inactive_live, \
        sprt_fuse, sprt_sparx, sprt_supersparx, highscore
    [...]
    if os.path.exists(highscore_file):
        fp = open(highscore_file, "r")
        highscore = json.load(fp)
        fp.close()
```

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


```python
def gameloop():  # https://dewitters.com/dewitters-gameloop/
    global frame_counter, trigger_up, trigger_down, trigger_fast
    [...]
            handle_movement()
            trigger_up = trigger_down = trigger_fast = False
    [...]
```

```python
```


```python
```

```python
```


```python
```

## End result day 7
<img src="/YogaSurfTech/pyqix/blob/master/screenshots/day_07.png?raw=true"/>