## qix movement and killing player
[(Diff view)](/YogaSurfTech/pyqix/commit/e46bfb59dff50dd0e877e8313dad4a642a0101c0)
```python
qix_coords = [[[], []], [[], []]]  # x/y, x/y coordinates  of qix lines for each player
max_qix = [1, 1]  # number of qixes (in later levels are 2 if you manage to split them you win the level)
[...]
qix_target = [(0, 0), (0, 0)]
qix_speed = [[], []]   # x/y x/y , d1/d2, speed and duration(until direction change) of qix lines
qix_change_counter = 0
qix_min_change = 3
qix_max_change = 15
qix_min_speed = 1
qix_max_speed = 10
qix_color_index = 0
```

```python
def get_random_vector(arg_max, arg_min=0.0):  # TODO :optimize: rnd_x and get y by pythagoras; length is always 1.0 then
    retval = [random.random() - .5, random.random() - .5]
    length = math.sqrt(retval[0] * retval[0] + retval[1] * retval[1])
    factor = random.random() * (arg_max - arg_min) + arg_min
    retval[0] = (retval[0] / length) * factor
    retval[1] = (retval[1] / length) * factor
    return retval
```

```python
def qix_change_color():
    global qix_color_index
    qix_colors = [MIDRED, BLUE, GREEN]
    if random.random() * 100 < 7:
        qix_color_index = (qix_color_index + 1) % len(qix_colors)
    return color[qix_colors[qix_color_index]]
```

```python
def paint_qix():
    for q in range(max_qix[current_player]):  # paint qixes
        for qix in qix_coords[current_player][q]:
            qix_lst = [(qix[0], qix[1]), (qix[2], qix[3])]
            draw_list(qix_lst, qix[4], False)
```

```python
def paint_player():
    [...]
    paint_qix()
```

```python
def move_qix():
    global frame_counter, qix_coords, point_of_death
    if frame_counter % 3 == 0:  # handle qix movement
        for q in range(max_qix[current_player]):
            qix = qix_move(q)
            qix.append(qix_change_color())
            qix_coords[current_player][q] = qix_coords[current_player][q][1:]
            qix_coords[current_player][q].append(qix)
            if move_mode[0] != MM_GRID:
                for line in qix_coords[current_player][q]:
                    collision = check_line_vs_poly(line[:2], line[2:], players_path, close=False, sort=False)
                    if len(collision) != 0:
                        kill_player()

```

```python
def qix_set_target():
    retval = []
    min_max = new_playfield
    while True:
        pt1 = [random.random()*(min_max[2][0] - min_max[0][0]),
               random.random()*(min_max[2][1] - min_max[0][1])]
        if is_inside(playfield[current_player], pt1, (0, 0)):
            break
    retval.append(pt1)
    # find point2 in max dist of around 1/4 of screen
    max_dist = (GAME_WIDTH / 4, GAME_HEIGHT / 4)
    loop_counter = 0
    while True:
        pt2 = get_random_vector(1.0, 1.0)
        pt2 = vector_add(pt1, (pt2[0] * random.random() * max_dist[0], pt2[1] * random.random() * max_dist[1]))
        if is_inside(playfield[current_player], pt2, (0, 0)):
            break
        loop_counter += 1
        if loop_counter > 5:
            max_dist = (max_dist[0] - 2, max_dist[1] - 2)
    retval.append(pt2)
    return retval
```

```python
def check_collisions(points_to_check):
    pt1 = is_inside(playfield[current_player], points_to_check[0], (0, 0))
    pt2 = is_inside(playfield[current_player], points_to_check[1], (0, 0))
    return pt1, pt2
```

```python
def qix_move(q):
    """
    Rules for qix movement:
    1. change direction every n frames
    2. check for collision of moving pts
    3. check for distance between dots.
    4. check for line collision.
    if any of the above occurred do:
      - move dot back to where it was before
      - create new direction and check again
    Calculates the new qix point by moving it by speed and checking for collision with playfield and adjusting
    speed and position accordingly
    :return: the final coordinates of new qix point
    """
    global qix_speed, qix_target, qix_change_counter
    retval = []
    dx = abs(qix_coords[current_player][q][-1][0] - qix_coords[current_player][q][-1][2])
    dy = abs(qix_coords[current_player][q][-1][1] - qix_coords[current_player][q][-1][3])
    qix_change_counter -= 1
    if dx > GAME_WIDTH/4 or dy > GAME_HEIGHT/4:
        pass
    loop_detect = 0
    vel_candidates = [(0, 0), (0, 0)]
    pt_candidates = [(0, 0), (0, 0)]
    if qix_change_counter < 0 or (dx**2 + dy**2) > ((GAME_WIDTH/4)**2 + (GAME_HEIGHT/4)**2):
        qix_target = qix_set_target()
        qix_change_counter = random.random() * (qix_max_change - qix_min_change) + qix_min_change
        qix_speed[q][0] = calc_velocities(qix_coords[current_player][q][-1][:2], qix_target[0])
        qix_speed[q][1] = calc_velocities(qix_coords[current_player][q][-1][2:], qix_target[1])
    vel_candidates[0] = (qix_speed[q][0][0], qix_speed[q][0][1])
    vel_candidates[1] = (qix_speed[q][1][0], qix_speed[q][1][1])
    pt_candidates[0] = vector_add(qix_coords[current_player][q][-1], vel_candidates[0])
    pt_candidates[1] = vector_add(qix_coords[current_player][q][-1][2:], vel_candidates[1])
    candidates = check_line_vs_poly(pt_candidates[0], pt_candidates[1], playfield[current_player], True)
    pt1_collision, pt2_collision = check_collisions(pt_candidates)
    while not pt1_collision \
            or not pt2_collision \
            or len(candidates) > 0:  # collision of moved point occurred?
        loop_detect += 1
        if loop_detect > 10:
            break
        qix_target = qix_set_target()
        qix_change_counter = random.random() * qix_max_change + qix_max_change
        vel_candidates[0] = calc_velocities(pt_candidates[0], qix_target[0])
        vel_candidates[1] = calc_velocities(pt_candidates[1], qix_target[1])

        pt_candidates[0] = vector_add(qix_coords[current_player][q][-1], vel_candidates[0])
        pt_candidates[1] = vector_add(qix_coords[current_player][q][-1][2:], vel_candidates[1])
        candidates = check_line_vs_poly(pt_candidates[0], pt_candidates[1], playfield[current_player], True)
        pt1_collision, pt2_collision = check_collisions(pt_candidates)
    qix_speed[q][0] = vel_candidates[0]
    qix_speed[q][1] = vel_candidates[1]
    retval.append(pt_candidates[0][0])
    retval.append(pt_candidates[0][1])
    retval.append(pt_candidates[1][0])
    retval.append(pt_candidates[1][1])
    return retval
```

```python
def handle_movement():
    [...]
        if dead_count_dir < 0:
            move_qix()
    [...]
    move_qix()
```

```python
def init():
    [...]
    max_qix = [1, 1]
    qix_coords = [[[], []], [[], []]]  # 2 qixes with x x/y coordinate of qix
    init_qix(0)
    init_qix(1)
```

```python
def init_qix(index_player=-1, remote_control=None):
    global qix_coords, qix_speed, qix_rc, qix_rc_counter, qix_rc_index
    if index_player == -1:
        index_player = current_player
    qix_rc = None
    for q in range(max_qix[index_player]):
        qix_speed[q] = [get_random_vector(15, 5), get_random_vector(15, 5)]
        qix_coords[index_player][q] = []
        for index in range(0, 7):
            qix_coords[index_player][q].append(
                [(GAME_WIDTH * 0.45) + index * qix_speed[q][0][0], (GAME_HEIGHT * 0.45) + index * qix_speed[q][0][1],
                 (GAME_WIDTH * 0.45) + index * qix_speed[q][1][0], (GAME_HEIGHT * 0.45) + index * qix_speed[q][1][1],
                 color[qix_color_index]])
            qix_change_color()
        qix_speed[q] = [get_random_vector(15, 5), get_random_vector(15, 5)]
```

## adding death bubble anim to qix death
[(Diff view)](/YogaSurfTech/pyqix/commit/448a0e0c6bf35c3b5f819e004ec3258cfb32d5a6)
```python
point_of_death = (0, 0)
+killed_by_qix = False
+dead_bubbles = []   # the three death bubbles: each on e has center, rad, outline, [list of black lines erasing circles]
+bubble_radius = [2, 4]
+dead_range = 16
+dead_anim_segments = 12  # death animation segments: 6 segments for showing 3 bubbles and rest for pause and resolving
+dead_anim_pause = 2  # pause between showing bubbles and resolving them
```

```python
def hal_draw_circle(arg_color, center, radius, fill=1):
    fill = int(min(fill, min(radius * X_SCALE, radius * Y_SCALE)))
    rect = (((center[0] - radius) * X_SCALE), int((center[1] - radius) * Y_SCALE),
            radius * 2 * X_SCALE, radius * 2 * Y_SCALE)
    pygame.draw.ellipse(screen, arg_color, rect, fill)
```

```python
def death_anim():
    """shows the player animation in dependency of dead_counter (rays of diagonal lines)
       is calculating the number of max dead_counter (to make all lines disappear)
    """
    global dead_counter, killed_by_qix
    [...]
    if killed_by_qix:
        p1 = vector_add(point_of_death, (-1, -1))
        p2 = vector_add(point_of_death, (1, 1))
        hal_draw_rect(p1, p2, color[WHITE])
        bubble_count = 0
        anim_phase = min((dead_counter / float(max_count)), 1.0) * dead_anim_segments
        for bubble in dead_bubbles:
            bubble_count += 1
            if anim_phase > bubble_count + 1:
                hal_draw_circle((255, 255, 255), bubble[0], bubble[1], bubble[2])
        if anim_phase > 6 + dead_anim_pause:
            draw_lines = int(((anim_phase - (6 + dead_anim_pause)) / (dead_anim_segments - 6 - dead_anim_pause))
                             * len(dead_bubbles[0][3]))
            for index in range(0, draw_lines):
                for b in range(0, 3):
                    hal_draw_line(dead_bubbles[2 * b][3][index][0], dead_bubbles[2 * b][3][index][1], (0, 0, 0))
    [...]
    killed_by_qix = False
    [...]

```


```python
def kill_player(qix_kill):
    global is_dead, dead_count_dir, killed_by_qix, dead_bubbles
    is_dead = True
    dead_count_dir = 1
    killed_by_qix = qix_kill
    if killed_by_qix:
        dead_bubbles = []
        index = 0
        if point_of_death == player_coords[current_player]:
            lines = generate_lines(player_coords[current_player], bubble_radius[1])
            dead_bubbles.append((player_coords[current_player], bubble_radius[1], 1, lines))
            dead_bubbles.append((player_coords[current_player], bubble_radius[0], 1, lines))
            index += 1
        for bubble in range(index, 3):
            center = vector_add(get_random_vector(dead_range), point_of_death)
            center = [int(center[0]), int(center[1])]
            lines = generate_lines(center, bubble_radius[1])
            dead_bubbles.append((center, bubble_radius[1], 1, lines))
            dead_bubbles.append((center, bubble_radius[0], 1, lines))
```

```python
def move_fuse():
    [...]
    kill_player(False)
```

```python
def move_qix():
    [...]
    point_of_death = get_first_collision(collision)
    kill_player(True)
```

```python
def move_sparx():
    [...]
    kill_player(False)
    [...]
    kill_player(False)
```

```python
def move_player(movement):
    [...]
    kill_player(False)
```
[See complete file here](/YogaSurfTech/pyqix/blob/448a0e0c6bf35c3b5f819e004ec3258cfb32d5a6/pyqix.py) 
## End result day 6
<img src="/YogaSurfTech/pyqix/blob/master/screenshots/day_06.png?raw=true"/>