## qix movement and killing player
Today we finally create the game´s name patron: the Qix. 
If you played the game up to the 3rd level (for which I congratulate you, because it is not easy to reach!) you recognize that the game supports up to 2 Qix, so we will start also directly to support more than one Qix. The solution is (as so often in python), to use a list 
We start as always with defining the variables we need, then paint it and later deal with the movement and game-logic
[(Diff view)](/YogaSurfTech/pyqix/commit/e46bfb59dff50dd0e877e8313dad4a642a0101c0):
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
qix_color_index = [0,0]
```
The Qix moves randomly, so the first thing we need is a function to create a arbitrary vector of length 1:
```python
def get_random_vector(arg_max, arg_min=0.0):  # TODO :optimize: rnd_x and get y by pythagoras; length is always 1.0 then
    retval = [random.random() - .5, random.random() - .5]
    length = math.sqrt(retval[0] * retval[0] + retval[1] * retval[1])
    factor = random.random() * (arg_max - arg_min) + arg_min
    retval[0] = (retval[0] / length) * factor
    retval[1] = (retval[1] / length) * factor
    return retval
```
We are using a small function which cycles through the 3 colors of the qix with a probability of 7%. The current color is stored in the global variable `qix_color_index`. As we latter need to support 2 Qix, the argument `index` marks which Qix color we may increase
```python
def qix_change_color(index):
    global qix_color_index
    qix_colors = [MIDRED, BLUE, GREEN]
    if random.random() * 100 < 7:
        qix_color_index[index] = (qix_color_index[index] + 1) % len(qix_colors)
    return color[qix_colors[qix_color_index[index]]]
```
Here we paint our Qix: The qix lines are consisting of 5 elements: 2 times X and Y coordinate pair and a color.
```python
def paint_qix():
    for q in range(max_qix[current_player]):  # paint qixes
        for qix in qix_coords[current_player][q]:
            qix_lst = [(qix[0], qix[1]), (qix[2], qix[3])]
            draw_list(qix_lst, qix[4], False)
```
We need to call our `paint_qix()`-function in our general `paint_game()`:
```python
def paint_game():
    [...]
    paint_qix()
```
Here is our movement defined. Actually we move the qix only every 3rd frame (around every 20th of a second). Which I analyzed from a recorded MAME session. we are creating a new line by using the below described function `qix_move` and add the return value into our list of qix coordinates in `qix_coords` . If player is roaming a line we check, if any of our lines collides with `players_path`
```python
def move_qix():
    global frame_counter, qix_coords, point_of_death
    if frame_counter % 3 == 0:  # handle qix movement
        for q in range(max_qix[current_player]):
            qix = qix_move(q)
            qix.append(qix_change_color(q))
            qix_coords[current_player][q] = qix_coords[current_player][q][1:]
            qix_coords[current_player][q].append(qix)
            if move_mode[0] != MM_GRID:
                for line in qix_coords[current_player][q]:
                    collision = check_line_vs_poly(line[:2], line[2:], players_path, close=False, sort=False)
                    if len(collision) != 0:
                        kill_player()

```
This function searches for new targets for the moving endpoints of the qix line(segment). It searches for a single point, which must be inside the playfield and then tries to find a second point, which is also inside the playfield. If this does not work for 5 tries, the distance between the two points is reduced.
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
The function `calc_velocities(..)` calculates the speed offsets for the qix movement. It returns a single vector with x/y offset, to be added to the position:
```python
def calc_velocities(pt_start, pt_goal):
    dx, dy = vector_sub(pt_goal, pt_start)
    length = math.sqrt(dx ** 2 + dy ** 2)
    speed_factor = (random.random() * (qix_max_speed - qix_min_speed) + qix_min_speed)
    retval = [speed_factor * dx / length, speed_factor * dy / length]
    return retval
```
This is just a small function to check if both points are inside the playfield:
```python
def check_collisions(points_to_check):
    pt1 = is_inside(playfield[current_player], points_to_check[0], (0, 0))
    pt2 = is_inside(playfield[current_player], points_to_check[1], (0, 0))
    return pt1, pt2
```
So this method takes the current most current qix line and moves its endpoints to the previously defined targets and checks for collisions with `playfield` or `players_path`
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
We are starting to move the Qix already during the "reborn" Animation of the Styx:
```python
def handle_movement():
    [...]
        if dead_count_dir < 0:
            move_qix()
    [...]
    move_qix()
```
As the initialization of the qix is rather complex we put all the code into a separate function. It just fills the coordinates with 7 Qix-lines 
```python
def init_qix(index_player):
    global qix_coords, qix_speed
    for q in range(max_qix[index_player]):
        qix_speed[q] = [get_random_vector(15, 5), get_random_vector(15, 5)]
        qix_coords[index_player][q] = []
        for index in range(0, 7):
            qix_coords[index_player][q].append(
                [(GAME_WIDTH * 0.45) + index * qix_speed[q][0][0], (GAME_HEIGHT * 0.45) + index * qix_speed[q][0][1],
                 (GAME_WIDTH * 0.45) + index * qix_speed[q][1][0], (GAME_HEIGHT * 0.45) + index * qix_speed[q][1][1],
                 color[qix_color_index[q]]])
            qix_change_color(q)
        qix_speed[q] = [get_random_vector(15, 5), get_random_vector(15, 5)]
```
Here we just call the qix for player 1 and 2:
```python
def init():
   global window_surface, screen, logo, fonts, active_live, inactive_live, player_lives, player_coords, move_mode,\
        fuse, sprt_fuse, sprt_sparx, sprt_supersparx, max_qix, qix_coords    
    [...]
    max_qix = [1, 1]
    qix_coords = [[[], []], [[], []]]  # 2 qixes with x x/y coordinate of qix
    init_qix(0)
    init_qix(1)
```
So here is now your final opponent: The Qix is moving and can already kill you! But if you are killed by the Qix the game shows you exactly where the Qix striked and creates some "bubbles" around the location. This happens during the death animation, so we are adding this now to our Qix.

## adding death bubble anim to qix death
A game is a lot about graphical representation and the fun with such an old game like Qix is, that you see this in its purest form as there is no distraction and everything is at its place by pure necessity. That is also true for the "death bubbles" we are adding now. While the code is not too complicated, it adds to the graphical understanding of a player who gots killed as the animation shows the area where the Qix touched the `players_path`. Because during the game you may not look at all of your path, so you may not see the deadly strike of the Qix and you may assume an error in the game. It is of vital importance to show the player exactly why he lost a live.
[(Diff view)](/YogaSurfTech/pyqix/commit/448a0e0c6bf35c3b5f819e004ec3258cfb32d5a6)
We are defining our global variables to keep the state of our elements:
```python
point_of_death = (0, 0)
+killed_by_qix = False
+dead_bubbles = []   # the three death bubbles: each one has center, rad, outline, [list of black lines erasing circles]
+bubble_radius = [2, 4]
+dead_range = 16
+dead_anim_segments = 12  # death animation segments: 6 segments for showing 3 bubbles and rest for pause and resolving
+dead_anim_pause = 2  # pause between showing bubbles and resolving them
```
We create a function to draw circles, luckily pygame already has such a function. As we are supporting different horizontal and vertical resolutions we draw an ellipse(which mostly resembles a circle).
```python
def hal_draw_circle(arg_color, center, radius, fill=1):
    fill = int(min(fill, min(radius * X_SCALE, radius * Y_SCALE)))
    rect = (((center[0] - radius) * X_SCALE), int((center[1] - radius) * Y_SCALE),
            radius * 2 * X_SCALE, radius * 2 * Y_SCALE)
    pygame.draw.ellipse(screen, arg_color, rect, fill)
```
In our death_anim function we need to add painting the bubbles if the dead was caused by the Qix:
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
Here we generate a list of line coordinates which are moving around a square and connecing the opposite of the square. The idea is to delete the square by drawing black lines over the circles. As we shuffle the list, it results in a dissolve pattern 
````python
def generate_lines(center, width):
    retval = []
    for x in range(0, width):
        retval.append((vector_add(center, (x, -width)), vector_add(center, (-x, width))))
    for y in range(-width, width, 1):
        retval.append((vector_add(center, (width, y)), vector_add(center, (-width, -y))))
    for x in range(width, 0, -1):
        retval.append((vector_add(center, (x, width)), vector_add(center, (-x, -width))))
    random.shuffle(retval)
    return retval
````
if the player is killed we need now to deliver an argument to state if it was killed by the Qix, if so we initialize the `dead_bubbles` with their locations and dissolve line patterns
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
As we changed the signature of `kill_player(qix_kill)` by adding the required argument if player was killed by Qix, we need to add a `False` to all previous calls to `kill_player`
```python
def move_fuse():
    [...]
    kill_player(False)
```
On killing the player with the Qix, we need to define the `point_of_death` where the Qix actually touched the player (or more probable, the `players_path`)
```python
def move_qix():
    global frame_counter, qix_coords, point_of_death
    [...]
    point_of_death = get_first_collision(collision)
    kill_player(True)
```
Again, as we changed the signature of `kill_player(qix_kill)` by adding the required argument if player was killed by Qix, we need to add a `False` to all previous calls to `kill_player`
```python
def move_sparx():
    [...]
    kill_player(False)
    [...]
    kill_player(False)
```
here too:
```python
def move_player(movement):
    [...]
    kill_player(False)
```
[See complete file here](/YogaSurfTech/pyqix/blob/448a0e0c6bf35c3b5f819e004ec3258cfb32d5a6/pyqix.py) 
And you know what? The _gameplay_ is finished! All elements are implemented. You can now play it. But what about the resulting days? The next 4 days we spend in completing the _game_.  This is always the hardest part, as you already have solved all the interesting gameplay qirks and challenges, now you need to focus on completing your project by moving all (boring) details into the right positions. In our case these are for example:
- game over and restart
- highscore 
- levels
- allow 2-players to compete 
- adding sound
- title screen

So we will spent the next 4 days polishing the game to be as complete as the original arcade game!
## End result day 6
<img src="/YogaSurfTech/pyqix/blob/master/screenshots/day_06.png?raw=true"/>