## enable two player mode
We prepared the whole game for two player mode and now, after finishing most of the other features, we can implement the last changes so the game is playable with two alternating players. The state of the qix and the playfield are stored for each player. So we need just to add swapping the player and modify some other details
[(Diff view)](/YogaSurfTech/pyqix/commit/845abbdfa6f1ffac8677a5e44d0f79baf0b17516):
First, we add in revive_player that we change the current_player variable:
```python
def revive_player():
    global dead_count_dir, player_coords, players_path, player_lives, current_player
    if player_lives[current_player] > 0:
        player_lives[current_player] -= 1
        reset_player_pos()
    if game_mode == GM_GAME:
        current_player = (current_player + 1) % max_player
    if player_lives[current_player] > 0:
        dead_count_dir = -1
        reset_player_pos()
        reset_sparx(current_player)
    else:
        current_player = (current_player + 1) % max_player  # switch back to current player for correct playfield
        set_game_mode(GM_GAMEOVER)
```
in our `reset()`-function we add the number of players the game should start with. This is then stored in `max_player`:
```python
def reset(num_player):
    global current_player, credit, player_lives, player_coords, move_mode, fuse, max_qix, qix_coords, \
        trigger_up, trigger_down, trigger_fast, fire_slow, fire_fast, up, down, left, right, \
        is_dead, dead_counter, dead_count_dir, path_mode, max_player
    max_player = num_player
    [...]
    for index in range(max_player):
        reset_playfield(index)
        init_qix(index)
        reset_sparx(index)
```
Last change is to set the correct number in `reset()`
```python
def release_key(key):
    [...]
    if key == pygame.K_1:  # "1"-key
        if credit > 0:
            reset(1)
    if key == pygame.K_2:  # "2"-key
        if credit > 1:
            reset(2)
```
That is all we need to make the game playable with two players. Invite a friend and compete against Qix.
## enable level progression
Until now the game does not support any levels, you can just try to fill up the playfield, but you can not succeed. This we will change now. So after filling 75% or more, the level will be cleared and a new round starts. In between the levels is a separate screen calculating and displaying the bonus (if you exceed 75%). Afterwards the game starts a new Level. From the 3rd level you have to deal with 2 Qix but you can shorten the level by separating them
[(Diff view)](/YogaSurfTech/pyqix/commit/87514146540b8745ef92495d5018d94e30a2fcf9):

So we introduce a new game mode, a variable to store each players claimed area, the current level the players are in and the percentage needed for completing a level (you can set it to `15`, to test this commit):
```python
GM_LEVEL_ADVANCE = "advance"
[...]
area_poly = [0, 0]
[...]
level = [1, 1] # current level
[...]
percentage_needed = 75
```
The reset_sparx function will now be modified by setting the speed in relation to the level: every 4 Levels we increase the speed by 1:
```python
def reset_sparx(index_player, player_pos=None):
    [...]
    all_sparx = [[x1, y1, -1.0 * (1 + level[index_player] // 4), 0, False, [], []],
                 [x1, y1,  1.0 * (1 + level[index_player] // 4), 0, False, [], []]]
```
We are printing out the current claimed area and the percentage needed, instead of hardcoded values:
```python
def paint_claimed_and_lives():
    [...]
    print_at(str(area_poly[current_player]) + "%  "+str(percentage_needed)+"%", (0, 29),
             txt_color=color[YELLOW], center_flags=CENTER_X, anti_aliasing=0)
```
in `paint_game()`-function we add a section for our new game mode. It basically just calculates the bonus and prints a message and waits 230 frames, after this it adds the bonus, resets the level(see implementation below) and sets the game mode back to `GM_GAME`:
```python
def paint_game():
    [...]
    if game_mode == GM_LEVEL_ADVANCE:
        if paint_game.wait_counter == -1:  # waits for the wipe
            paint_game.wait_counter = frame_counter
        frames = frame_counter - paint_game.wait_counter
        paint_claimed_and_lives()
        reset_playfield(current_player)
        paint_playfield()
        bonus = (area_poly[current_player] - percentage_needed) * 1000
        if bonus < 0:
            bonus = 0
        print_at("PERCENTAGE", (80, 90))
        print_at("THRESHOLD", (80, 100))
        print_at("BONUS", (80, 110))
        print_at(str(area_poly[current_player]) + "%", (157, 90))
        print_at(str(percentage_needed) + "%", (157, 100))
        print_at(str(area_poly[current_player] - percentage_needed) + " X 1000", (157, 110))
        print_at(str(bonus), (115, 130))
        if frames > 230:
            points[current_player] += bonus
            set_game_mode(GM_GAME)
            init_level(current_player)
```
In move_player we need to check on splitting the polygon if in every half is a Qix located. If so, we need to set the game mode to `GM_LEVEL_ADVANCE`. Also we need to set our variable `area_poly` to the correct value and check if we accumulated equal or more than the threshold:
```python
def move_player(movement):
    [...]
                 # 2nd: check which poly is new playfield(the one with the qix inside)
                if max_qix[current_player] > 1 and is_inside(poly1, qix_coords[current_player][0][0]) \
                        != is_inside(poly1, qix_coords[current_player][1][0]):
                    level[current_player] += 1
                    set_game_mode(
                        GM_LEVEL_ADVANCE)  # check for epic split between both qixes
                    return player_coords[current_player]
                else:
                    if is_inside(poly1, qix_coords[current_player][0][0]):
                        playfield[current_player] = poly1
                        split_poly = poly2
                    else:
                        playfield[current_player] = poly2
                        split_poly = poly1
          [...]
                area_poly[current_player] = 100 - int(
                    100 * abs(calc_area(playfield[current_player])) / abs(calc_area(new_playfield)))
          [...]
                if area_poly[current_player] >= percentage_needed:
                    level[current_player] += 1
                    set_game_mode(GM_LEVEL_ADVANCE)
```
As we have to re-initialize our levels now we create a new function `init_level()`. Which needs to be called before each level starts:
```python
def init_level(index_player):
    global playfield, old_polys, old_poly_colors, players_path, max_qix, area_poly, dead_counter, move_mode, \
        dead_count_dir, dead_counter, is_dead
    reset_playfield(index_player)
    player_coords[index_player] = player_start
    reset_sparx(index_player)
    area_poly[index_player] = 0
    move_mode = [MM_GRID, MM_SPEED_SLOW]
    if level[index_player] > 2:
        max_qix[index_player] = 2
        init_qix(index_player=index_player)
```
We are calling now the `init_level()` function in our `reset()`-function to initialize the complete level.
```python
def reset(num_player):
    global current_player, credit, player_lives, move_mode, fuse, max_qix, qix_coords, \
        trigger_up, trigger_down, trigger_fast, fire_slow, fire_fast, up, down, left, right, \
        is_dead, dead_counter, dead_count_dir, path_mode, max_player, level
    [...]
    level = [1, 1]
    [...]    
    player_lives = [start_player_lives, start_player_lives]
    for index in range(max_player):
        init_qix(index)
        init_level(index)
    [...]
```

## adding sound
[(Diff view)](/YogaSurfTech/pyqix/commit/c14c7a2c8d5c3b886bd4afc08c65c3832eab99fe)

```python
sfx_samples = {}
sfx_current_playing = ""  # type: str
```

```python
def paint_game():
    [...]
    if game_mode == GM_LEVEL_ADVANCE:
    [...]
       play_sound('background')
    if game_mode == GM_GAMEOVER:
    [...]
    play_sound('')
```

```python
def revive_player():
    [...]
    if player_lives[current_player] > 0:
        dead_count_dir = -1
        reset_player_pos()
        play_sound("spawn", 0)
```

```python
def kill_player(qix_kill):
    [...]
    play_sound("kill", 0)
```

```python
def move_fuse():
    if move_mode[0] != MM_GRID:  # handle fuse movement
        play_sound('fuse')
```

```python
def move_player(movement):
    [...]
                if area_poly[current_player] >= percentage_needed:
                    level[current_player] += 1
                    set_game_mode(GM_LEVEL_ADVANCE)
                    play_sound('', -1)
```

```python
def handle_movement():
    [...]
    if game_mode == GM_GAME:
        if is_dead:
            dead_counter += dead_count_dir * SKIP_TICKS
            if dead_counter <= 0:
                dead_count_dir = 0
                is_dead = False
                play_sound('background')
    [...]
                    if candidate == player_coords[current_player] and not half_frame_rate:
                        move_fuse()
                    else:
                        play_sound("background")
```

``` python
def init_level(index_player):
    [...]
    play_sound('')
```

```python
def reset(num_player):
    [...]
    play_sound('spawn')
```

```python
def init():
    global window_surface, screen, logo, fonts, game_over, active_live, inactive_live, player_lives, player_coords,\
        move_mode, fuse, sprt_fuse, sprt_sparx, sprt_supersparx, highscore, max_qix, qix_coords
    [...]
    for name in ["background", "fuse", "fill_fast", "fill_slow", "kill", "spawn", "win"]:
        sfx_samples[name] = pygame.mixer.Sound(os.path.join('data', 'sfx', 'qix_' + name + '.wav'))
```

```python
def play_sound(sfx_name, repeat=-1):
    global sfx_current_playing
    if sfx_name != sfx_current_playing:
        if sfx_current_playing != '':
            sfx_samples[sfx_current_playing].stop()
        sfx_current_playing = sfx_name
        if sfx_current_playing != '':
            sfx_samples[sfx_current_playing].play(repeat)
```

## implementing slow poly filler
[(Diff view)](/YogaSurfTech/pyqix/commit/c1bf21d0646fc0b895d7ef5fa7278d7074b4a130)
```python
GM_FILL = "fill_poly"
[...]
poly_fillrate = int(GAME_WIDTH * GAME_HEIGHT / 256)
current_poly_fillrate = poly_fillrate
poly_fill_color_index = 0
pixel_amount = 0
buckets = []
[...]
freeze_time = 0
```

```python
def init_stepwise_poly(arg_poly):
    """ initialized the data structure to fill the polygon one part at a time
    :param arg_poly: The polygon to fill
    :return: the list with the different buckets to fill separately
    """
    global current_poly_fillrate
    retval = []
    horiz = []
    vert = []
    last_line_horizontal = None
    for index in range(len(arg_poly)):
        p1 = arg_poly[index]
        p2 = arg_poly[(index + 1) % len(arg_poly)]
        dx, dy = vector_sub(p2, p1)
        if dx != 0 and dy != 0:
            print("Something wrong.. not AA-poly:(%s / %s)" % (p1, p2))
        elif dx != 0:
            if last_line_horizontal is True:
                horiz[-1] = (horiz[-1][0], p2)  # the xco of the second point will be updated with the xco of new endp
            else:
                horiz.append((p1, p2))
            last_line_horizontal = True
        elif dy != 0:
            if last_line_horizontal is False:
                vert[-1] = (vert[-1][0], p2)
            else:
                vert.append((p1, p2))
            last_line_horizontal = False
    horiz.sort(key=lambda el: min(el[0][1], el[1][1]))
    vert.sort(key=lambda el: min(el[0][0], el[1][0]))
    already_visited = set()
    total_pixel_count = 0
    for index in range(0, len(vert)-1):
        x_start = vert[index][0][0]
        x_end = -1
        if x_start not in already_visited:
            for next_vert in range(index + 1, len(vert)):
                if vert[next_vert][0][0] != x_start:
                    x_end = vert[next_vert][0][0]
                    break
            bucket = {'x_start': x_start, 'x_end': x_end, 'lines': []}
            is_on_poly = False
            y_start = -1
            total_length = 0
            for horiz_line in horiz:
                x_horiz_start = min(horiz_line[0][0], horiz_line[1][0])
                x_horiz_end = max(horiz_line[0][0], horiz_line[1][0])
                if x_horiz_start <= x_start and x_horiz_end >= x_end:
                    if is_on_poly:
                        y_end = max(horiz_line[0][1], horiz_line[1][1])
                        bucket['lines'].append((y_start, y_end))
                        total_length += (y_end - y_start)
                        is_on_poly = False
                    else:
                        y_start = horiz_line[1][1]  # both yco are same on a horizontal line
                        is_on_poly = True
            total_pixel_count += (x_end - x_start) * total_length
            bucket['vertical_pixel_count'] = total_length
            bucket['total_pixel_count'] = total_pixel_count
            current_poly_fillrate = poly_fillrate
            if total_pixel_count / poly_fillrate < 3:   # at least 3 frames for filling a poly
                current_poly_fillrate = max(1, total_pixel_count / 3)
            retval.append(bucket)
            already_visited.add(x_start)
    return retval
```

```python
def paint_stepwise_poly(arg_buckets, increment):
    """ Paints the poly only until increment (no of pixels)
    :param arg_buckets: The bucket structure[x1,x2 and list of y1/y2 pairs] to fill stepwise the polygon
    :param increment: the number of pixels to paint
    :return: False: there are more pixel to paint; True: The whole polygon was painted
    """
    remaining_pixels = increment
    bucket = None
    for bucket in arg_buckets:
        if increment > bucket['total_pixel_count']:
            x1 = bucket['x_start']
            x2 = bucket['x_end']
            for line in bucket['lines']:
                y1 = line[0]
                y2 = line[1]
                path = [(x1, y1), (x1, y2), (x2, y2), (x2, y1)]
                hal_fill_poly(path, color[poly_fill_color_index])
                remaining_pixels -= (x2 - x1) * (y2 - y1)
        else:
            break
    if increment < bucket['total_pixel_count']:   # paint fractional part
        pixel_count = 0
        for xco in range(bucket['x_start'], bucket['x_end']):
            for vert_line in bucket['lines']:
                hal_draw_rect((xco, vert_line[0]), (xco+1, vert_line[1]), color[poly_fill_color_index])
                pixel_count += (vert_line[1] - vert_line[0])
            if pixel_count > remaining_pixels:
                break
    return increment >= arg_buckets[-1]['total_pixel_count'] - 1
```

```python
def paint_game():
    [...]
    if game_mode == GM_FILL:
        fill_finished = paint_stepwise_poly(buckets, pixel_amount)
        draw_list(split_poly, color[GREY])
        if fill_finished:
            exit_poly_fill()

    paint_playfield()

    if game_mode == GM_GAME or game_mode == GM_FILL:
        if enter_fill_poly.old_mode == GM_GAME:
            paint_claimed_and_lives()
        paint_sparx()
        paint_playerpath()
        paint_player()
        paint_qix()
```

```python
def enter_fill_poly(candidate):
    global game_mode, move_mode, pixel_amount, playfield, split_poly, buckets, poly_fill_color_index, \
        players_path, freeze_time
    # 1st: split playfield
    poly1, poly2 = split_polygon(playfield[current_player], list(players_path))
    # 2nd: check which poly is new playfield(the one with the qix inside)
    if max_qix[current_player] > 1 and is_inside(poly1, qix_coords[current_player][0][0]) \
            != is_inside(poly1, qix_coords[current_player][1][0]):
        level[current_player] += 1
        set_game_mode(GM_LEVEL_ADVANCE)  # check for split between both qixes
        play_sound('', -1)
        return player_coords[current_player]
    else:
        if is_inside(poly1, qix_coords[current_player][0][0]):
            playfield[current_player] = poly1
            split_poly = poly2
        else:
            playfield[current_player] = poly2
            split_poly = poly1
    buckets = init_stepwise_poly(split_poly)
    poly_fill_color_index = CYAN
    pixel_amount = 0
    sfx_name = 'fill_fast'
    # 3rd: check for fill color (path_mode stays until MM_FILL ends)
    if path_mode == MM_SPEED_SLOW:
        poly_fill_color_index = DARKRED
        sfx_name = 'fill_slow'
    enter_fill_poly.old_mode = getattr(enter_fill_poly, 'old_mode', game_mode)
    game_mode = GM_FILL
    move_mode[0] = MM_GRID
    freeze_time = get_time() + 150 + random.random() * 250
    play_sound(sfx_name, -1)
    return candidate
```

```python
exit_poly_fill():
    global points, area_poly, path_mode, players_path
    set_game_mode(getattr(enter_fill_poly, 'old_mode', GM_GAME))
    # calc points, add color and handle supersparx on path
    fill_color = CYAN
    slow_multiplier = 1
    if path_mode == MM_SPEED_SLOW:
        fill_color = DARKRED
        slow_multiplier = 2
    playfield_area = abs(calc_area(playfield[current_player]))
    complete = abs(calc_area(new_playfield))
    new_poly_area = abs(calc_area(split_poly))
    old_percentage = (playfield_area + new_poly_area) * 100 / complete
    new_percentage = playfield_area * 100 / complete
    new_points = int((old_percentage - new_percentage) * 100) * slow_multiplier
    points[current_player] += new_points
    area_poly[current_player] = 100 - int(100 * abs(calc_area(playfield[current_player]))
                                          / abs(calc_area(new_playfield)))
    old_poly_colors[current_player].append(color[fill_color])
    old_polys[current_player].append(split_poly)
    check_super_sparx_after_polysplit(players_path, all_sparx)
    path_mode = None
    players_path = []
    if area_poly[current_player] >= percentage_needed:
        level[current_player] += 1
        set_game_mode(GM_LEVEL_ADVANCE)
        play_sound('', -1)
    else:
        play_sound('background', -1)
```

```python
def move_player(movement):
    [...]
    candidate = enter_fill_poly(candidate)
```


```python
def handle_movement():
    global path_mode, is_dead, dead_counter, dead_count_dir, pixel_amount, \
            entry_accumulator, new_highscore_entry, entry_index, highscore
    [...]
    if game_mode == GM_FILL:
        if get_time() > freeze_time:
            pixel_amount += current_poly_fillrate
```


```python
reset(num_player):
    [...]
    enter_fill_poly.old_mode = GM_GAME
```

[See complete file here](/YogaSurfTech/pyqix/blob/c1bf21d0646fc0b895d7ef5fa7278d7074b4a130/pyqix.py) 
## End result day 8
<img src="/YogaSurfTech/pyqix/blob/master/screenshots/day_08.png?raw=true"/>