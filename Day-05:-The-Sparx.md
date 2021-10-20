## adding sparx: initialization, load and paint
[(Diff view)](/YogaSurfTech/pyqix/commit/7c491ed9248e8a9412205be1b0696f039ad3bab3)
```python
all_sparx = []  # sparx:x, y, speed, supersparx(=1, normal sparx = 0), IsIOnPlayerPath, PointToStopFlip, PolyToWanderFlip
sprt_sparx = []
```

```python
def calc_1d_path(poly_path, close=True):
    """calculates the total length of the path"""
    retval = 0
    for p1, p2 in pairwise(poly_path):  # calc deltas and sum up
        retval += abs(p1[0] - p2[0])
        retval += abs(p1[1] - p2[1])
    if close:
        retval += abs(poly_path[-1][0] - poly_path[0][0])
        retval += abs(poly_path[-1][1] - poly_path[0][1])
    return retval
```

```python
def reset_sparx(index_player, player_pos=None):
    global all_sparx
    if player_pos is None:
        player_pos = player_coords[index_player]
    x1, y1 = calc_vertex_from_1d_path(playfield[index_player], player_pos,
                                      int(calc_1d_path(playfield[index_player]) / 2))
    all_sparx = [[x1, y1, -1 , 0, False, [], []],
                 [x1, y1,  1, 0, False, [], []]]

```

```python
def paint_sparx():
    for sparc in all_sparx:
        show_sprite(sprt_sparx, sparc[:2])
```

```python
def paint_playerpath():
    [...]
    paint_sparx()
```

```python
def init():
    global window_surface, screen, logo, fonts, active_live, inactive_live, player_lives, player_coords, move_mode,\
        fuse, sprt_fuse
[...]
    for index in range(14):
        tmp, size = hal_load_image(os.path.join('data', 'sparx', 'sparx_%02d.png' % (index + 1)))
        tmp = pygame.transform.scale(tmp, (max(int(size[2] * X_SCALE), 1), max(int(size[3] * Y_SCALE), 1)))
        tmp.set_colorkey(Color(0))
        sprt_sparx.append(tmp)
        [...]
        reset_sparx(0)
```

## move sparx
[(Diff view)](/YogaSurfTech/pyqix/commit/196c64b61ad51d99832f56987f2f0ae148d164ba)
```python
def cut_path(arg_poly, arg_start, arg_end, direction=1):
    """returns shortest path from start to end laying on arg poly
    Condition: start and end are on poly
    :param arg_poly: the list of points forming the axis aligned polygon
    :param arg_start: start point of the new path
    :param arg_end:   end point of the new path
    :param direction:   direction how to count through the poly (value will be clamped to +1/-1)
    :return:  list of points forming the axis aligned path starting with point start and ending with point end
    """
    retval = []
    start_index = find_intersect_index(arg_poly, arg_start, close=True)
    end_index = find_intersect_index(arg_poly, arg_end, close=True)
    swapped = False
    if len(start_index) > 0 and len(end_index) > 0:
        start_index = start_index[0]
        end_index = end_index[0]
        if direction >= 0:
            direction = 1
            while end_index < start_index:
                end_index += len(arg_poly)
            start_index += 1
            end_index += 1
        if direction < 0:
            direction = -1
            while end_index > start_index:
                end_index -= len(arg_poly)
        retval.append(arg_start)
        for index in range(start_index, end_index, direction):
            retval.append(arg_poly[index % len(arg_poly)])
        retval.append(arg_end)
        if swapped:
            retval.reverse()
    return retval
```

```python
def revive_player():
        [...]
        reset_sparx(current_player)
```

```python
def move_sparx():
    for sparc in all_sparx:  # handle sparx movement
        old_val = sparc[0:2]
        search_polys = [playfield[current_player]]
        search_polys.extend(old_polys[current_player][::-1])
        for single_poly in search_polys:
            sparc[0:2] = calc_vertex_from_1d_path(single_poly, sparc[0:2], sparc[2], close=True)
            if old_val != sparc[0:2]:
                delta_path = cut_path(single_poly, old_val, sparc[0:2], sparc[2])
                collision_with_player = find_intersect_index(delta_path, player_coords[current_player], close=False)
                if len(collision_with_player) != 0:
                    kill_player()
                break
```

```python
def move_player(movement):
[...]
move_sparx()
```
## implement super sparx (following player on roaming lines)
[(Diff view)](/YogaSurfTech/pyqix/commit/6cdac8fb0a826d2d108d3577c496075c31d9559d)
```python
sprt_supersparx = []
[...]
split_poly = None
```

```python
def reset_sparx(index_player, player_pos=None):
    [...]
    all_sparx = [[x1, y1, -1, 1, False, [], []],
                 [x1, y1,  1, 1, False, [], []]]
```

```python
def paint_sparx():
    for sparc in all_sparx:
        sprites = sprt_sparx
        if sparc[3]:
            sprites = sprt_supersparx
        show_sprite(sprites, sparc[:2])
```

```python
def move_sparx():
    for sparc in all_sparx:  # handle sparx movement
        if sparc[4]:  # supersparc has found players path before so it follows it
            sparc[0:2] = calc_vertex_from_1d_path(players_path, sparc[0:2], abs(sparc[2]), close=False)
            if sparc[0:2] == player_coords[current_player]:  # supersparx catches player!
                kill_player()
                sparc[0:2] = players_path[0]  # for debug mode reset to path start
        else:
            old_val = sparc[0:2]
            if len(sparc[5]) == 0:  # supersparc speed was flipped and is now in between old polys to find a way out
                search_polys = [playfield[current_player]]
                search_polys.extend(old_polys[current_player][::-1])
            else:
                search_polys = [sparc[6]]
            for single_poly in search_polys:
                sparc[0:2] = calc_vertex_from_1d_path(single_poly, sparc[0:2], sparc[2], close=True)
                if old_val != sparc[0:2]:
                    delta_path = cut_path(single_poly, old_val, sparc[0:2], sparc[2])
                    collision_with_player = find_intersect_index(delta_path, player_coords[current_player], close=False)
                    if len(collision_with_player) != 0:
                        kill_player()
                    resume_supersparx_normal(delta_path, sparc)
                    check_playerpath_supersparx(old_val, sparc)
                    break
```

```python
def move_player(movement):
    [...]
        if move_mode[0] == MM_GRID:  # Check if a sparc is located between old_pos and current_pos
            delta_path_ccw = cut_path(playfield[current_player], player_coords[current_player], candidate, 1)
            delta_path_cw = cut_path(playfield[current_player], player_coords[current_player], candidate, -1)
            delta_path = delta_path_ccw
            if calc_1d_path(delta_path_ccw, False) > calc_1d_path(delta_path_cw, False):
                delta_path = delta_path_cw
            for sparc in all_sparx:
                collision_with_player = find_intersect_index(delta_path, sparc[0:2], close=False)
                if len(collision_with_player) != 0:
                    kill_player()
                    break
    [...]
    split_poly = poly2
    [...]
    check_super_sparx_after_polysplit(players_path, all_sparx)
```

```python
def check_playerpath_supersparx(old_val, sparc):
    if sparc[3] == 1 and len(players_path) > 0:
        collision_with_path = find_intersect_index([old_val, sparc[0:2]], players_path[0], close=False)
        if len(collision_with_path) != 0:  # found players path: set up sparx to follow it
            sparc[0:2] = players_path[0]
            sparc[4] = True  # this is a supersparc on players path
```

```python
def check_super_sparx_after_polysplit(arg_players_path, arg_sparx):
    for sparc in arg_sparx:  # DONE: supersparx handling on old players Path: avoid sudden flip
        if sparc[4]:
            sparc[4] = False  # deactivate sparx on player's-path-mode
            poly_orientation = math.copysign(1, calc_area(arg_players_path))
            sparx_move = math.copysign(1, sparc[2])
            if poly_orientation != sparx_move:  # Case A or C? => Move sparx along last created poly to turn around
                sparc[5] = arg_players_path[0]  # resetting on start point
                sparc[6] = split_poly   # in Case C split_poly is reversed, so speed runs correctly
            else:  # Case B or D? = resume normal mode
                sparc[5] = []
                sparc[6] = []
```

```python
def resume_supersparx_normal(delta_path, sparc):
    if len(sparc[5]) != 0:  # super sparx movement: check for ending flip mode
        flip_supersparx = find_intersect_index(delta_path, sparc[5], close=False)
        if len(flip_supersparx) != 0:
            sparc[4] = False
            sparc[5] = []
            sparc[6] = []
```

```python
def init():
    global window_surface, screen, logo, fonts, active_live, inactive_live, player_lives, player_coords, move_mode,\
        fuse, sprt_fuse, sprt_sparx, sprt_supersparx
    [...]
    for index in range(16):
        tmp, size = hal_load_image(os.path.join('data', 'super_sparx', 'super_sparx_%02d.png' % (index + 1)))
        tmp = pygame.transform.scale(tmp, (max(int(size[2] * X_SCALE), 1), max(int(size[3] * Y_SCALE), 1)))
        tmp.set_colorkey(Color(0))
        sprt_supersparx.append(tmp)
```

```python
```

## spawning of more sparx after 37 sec.
[(Diff view)](/YogaSurfTech/pyqix/commit/b9225f976a3fa0e6587c343e0c23f584b402f47d)
```python
sparx_respawn = 0  # counts up 37 seconds until next pair of spark is respawned
sparx_super_spawn = 1  # number of sparx spawned until they mutate to supersparx
sparx_super_counter = sparx_super_spawn  # counts down how many sparx are spawned until they mutate to supersparx
```

```python
def get_time():
    """in-game time calculated calculated by 1/60th sec tics as updates in game logic"""
    return frame_counter * SKIP_TICKS
```

```python
def reset_sparx(index_player, player_pos=None):
    global all_sparx, sparx_respawn, sparx_super_counter
    [...]    
    sparx_respawn = 0
    sparx_super_counter = sparx_super_spawn
    [...]    
    all_sparx = [[x1, y1, -1, 0, False, [], []],
                 [x1, y1,  1, 0, False, [], []]]

```

```python
def tick_sparc_respawn():
    global all_sparx, sparx_respawn, sparx_super_counter, all_sparx
    sparx_respawn += 1
    if sparx_respawn > 37:
        sparx_respawn = 0
        sparx_super_counter -= 1
        tmp_playfield = new_playfield
        coords = ((tmp_playfield[0][0] + tmp_playfield[2][0]) / 2, tmp_playfield[0][1])
        spark_left = [coords[0], coords[1], all_sparx[-2][2], 0, False, [], []]
        spark_right = [coords[0], coords[1], all_sparx[-1][2],0, False, [], []]
        all_sparx.append(spark_left)
        all_sparx.append(spark_right)
        if sparx_super_counter < 0:  # this will be repeated until player dies or level is completed
            for sparc in all_sparx:
                sparc[3] = 1
```

```python
def paint_score():
    print_at("%d  %s" % (highscore[0][0], highscore[0][1]), (0, 13),
             txt_color=color[YELLOW], center_flags=CENTER_X, anti_aliasing=0)
    for score in range(max_player):      # paint score for both player
        dim = print_at(str(points[score]), (0, 0), color[WHITE], center_flags=NO_BLIT, use_font=FONT_SCORE)
        coords = (232 - dim[0] / X_SCALE, 16 + score * 11)
        print_at(str(points[score]), coords, color[WHITE], use_font=FONT_SCORE)
        xco1 = min((17.0 + 3 * sparx_respawn), GAME_WIDTH/2)
        xco2 = max((238.0 - 3 * sparx_respawn), GAME_WIDTH/2)
        if xco1 < xco2:
            hal_draw_rect((xco1, 37), (xco2, 38), color[MIDRED])
```

```python
def gameloop():  # https://dewitters.com/dewitters-gameloop/
    [...]
    one_sec_tick = get_time() + 1000
    [...]
            if get_time() - one_sec_tick > 0:
                if not is_dead and player_lives[current_player] > 0:
                    tick_sparc_respawn()
                one_sec_tick = get_time() + 1000
    [...]
```
## End result day 5
<img src="/YogaSurfTech/pyqix/blob/master/screenshots/day_05.png?raw=true"/>