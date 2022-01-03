## adding fuse: initialization, paint and move
After yesterdays marathon of functions we have today something much more simple: We will implement the fuse, which will start following the Styx on  `players_path`, if he stops for 1 second. the fuse is a random sprite of 8 different pictures which are added in this commit
([Diff view](/YogaSurfTech/pyqix/commit/133c328b166c90c40c7c1560f23513aaf6224873)):

For displaying the images randomly we first need to import the module `random`. According to our plan from yesterday, we now define the global variables we need the `fuse_sleep`, which is just a constant for the 1 sec delay, `fuse` is a list of variables we need to maintain the state and `sprt_fuse` is a list of images we load from disk and use for displaying:
```python
import random
[...]
max_player = 1
[...]
fuse_sleep = 1000  # time of players wait until fuse starts chasing the player in ms
fuse = [0, 0, 0, False]  # fuse hunts player, if he draws a line and stops[x,y,sleep_counter,visible]
sprt_fuse = []  # the array of the fuse sprites
[...]
```
Here we have a nice function we will later use as well which deals with a path of a polygon as if it is a 1-dimensional line. It makes moving an object according to a path very easy: 
```python
def calc_vertex_from_1d_path(poly_path, start_vertex, offset, close=True):
    """returns the dot according to (circular) 1d path + offset
       DONE: on overshooting after the end path is considered circular
        :param poly_path the polygon or path in question
        :param start_vertex vertex on poly_path to start
        :param offset distance to new vertex
        :param close poly_path is either circular(True) or a polyline(False)
    """
    retval = list(start_vertex)
    index = find_intersect_index(poly_path, start_vertex, close=close)
    if len(index):
        direction = int(math.copysign(1, offset))
        index = index[-1]
        p1 = start_vertex
        if offset < 0:
            index = (index + 1) % len(poly_path)
            offset = - offset
        while offset > 0:
            index2 = (index + direction) % len(poly_path)  # this wraps around even if close = false!
            p2 = poly_path[index2]
            dx, dy = vector_sub(p2, p1)
            subtract = (abs(dx)) + (abs(dy))
            if subtract < offset:       # segments length smaller than offset ?
                offset -= subtract      # subtract and continue on next segment
                index = index2
                p1 = poly_path[index]
                if not close and index2 == len(poly_path)-1:  # not closed and reached last line segment ?
                    retval[0] = p2[0]             # CLAMP the value to last vertex
                    retval[1] = p2[1]
                    offset = 0                    # exit while loop
            else:
                fx = min(dx, 1)
                if dx < 0:
                    fx = -1
                fy = min(dy, 1)
                if dy < 0:
                    fy = -1
                retval[0] = p1[0] + (offset * fx)
                retval[1] = p1[1] + (offset * fy)
                if len(find_intersect_index(poly_path, retval, close=close)) == 0:
                    wtf = True
                offset = 0              # exit while loop
    return retval
```
we are now modifying the `paint_playerpath()`-function to display the "burned" part where the fuse already moved. For this we use the `find_intersect_index()`-function with the position of the fuse(note the list splicing to isolate the coordinates) and draw then the different areas with different colors(the burned part is always colored darkgrey). And then we use a new function to paint the fuse image itself:
```python
def paint_playerpath():
[...]
    fuse_segment = find_intersect_index(players_path, fuse[:2], close=False)
    if len(fuse_segment) > 0:
        fuse_segment = fuse_segment[0] + 1
    else:
        fuse_segment = 0
    draw_list(players_path[:fuse_segment], color[DARKGREY], False)
    draw_list(players_path[fuse_segment:], color[idx], False)
    if fuse_segment < len(players_path):
        hal_draw_line(players_path[fuse_segment - 1], fuse[:2], color[DARKGREY])
        hal_draw_line(fuse[:2], players_path[fuse_segment], color[idx])
    if fuse[3]:  # paint fuse
        show_sprite(sprt_fuse, fuse[:2])
```
Here is the new function `show_sprite()` which displays a random image from a given list of images
```python
def show_sprite(img_stack, position):
    index = int(random.random() * len(img_stack))
    pos = (position[0] - img_stack[index].get_width() / 2 / X_SCALE,
           position[1] - img_stack[index].get_height() / 2 / Y_SCALE)
    hal_blt(img_stack[index], pos)
```
The movement is simple: check if player is not on GRID, check if fuse needs to sleep for a second (if so add up the counter), otherwise calculate the new position by using the `calc_vertex_from_1d_path()`-function. At the moment we are reseting the fuse to the start if it catches the player:
```python
def move_fuse():
    if move_mode[0] != MM_GRID:  # handle fuse movement
        if fuse[2] > fuse_sleep:  # TODO: add up time player is waiting on path
            fuse[3] = True
            fuse[0:2] = calc_vertex_from_1d_path(players_path, fuse[0:2], 1, close=False)
            if vector_equal(fuse[0:2], player_coords[current_player]):  # DONE: fuse catches player!
                fuse[0:2] = players_path[0]
        else:
            fuse[2] += SKIP_TICKS

```
in `move_player()` we need to set the fuse to the start of the players_path when Styx starts to roam and resets it again when to split the polygon.
```python
def move_player(movement):
    global move_mode, players_path, path_mode, half_frame_rate, fuse
[...]
fuse = [players_path[0][0], players_path[0][1], 0, False] # init fuse to hunt player
[...]
fuse[3] = False
[...]
fuse[:2] = players_path[0]
```
Now we add the call to `move_fuse()` in our `handle_movement()`-function. Note here how we use the half_frame_rate variable to call move_fuse not on odd frames when player is moving slow as we did not moved the player anyway:
```python
def handle_movement():
[...]
    if player_lives[current_player] > 0:
        candidate = move_player(movement)
        if move_mode[0] == MM_VERTICAL or move_mode[0] == MM_HORIZONTAL:
            if candidate == player_coords[current_player] and not half_frame_rate:
                move_fuse()
        player_coords[current_player] = candidate
```
As the last step we need to load our images for the fuse and set the fuse variable to proper initial values
```python
def init():
    global window_surface, screen, logo, fonts, active_live, inactive_live, player_lives, player_coords, move_mode,\
        fuse, sprt_fuse
[...]
    for index in range(8):
        tmp, size = hal_load_image(os.path.join('data', 'fuse', 'fuse_%d.png' % (index + 1)))
        tmp = pygame.transform.scale(tmp, (max(int(size[2] * X_SCALE), 1), max(int(size[3] * Y_SCALE), 1)))
        tmp.set_colorkey(Color(0))
        sprt_fuse.append(tmp)
[...]
fuse = [0, 0, 0, False] # fuse hunts player, if he draws a line and stops[x,y,sleep_timer,visible]
```
Now if you roam and wait a second, you will see the fuse hunting you, however if it reaches you, it will just restart.

## death anim and life counting
To make the fuse (and all later following opponents) a real threat, the player needs to die. We will implement this in this following commit and modify it on later steps. And again we are following our pattern of:
1. Define the variables in our global section you need
1. paint the object you are implementing 
1. define the movement (or behaviour)
1. initializes the variables in our init()-function

[(Diff view)](/YogaSurfTech/pyqix/commit/8f196526bb1d932a449a8561561c817c6a297ca3):

As you can see, step 1 involves the definition of some variables. `dead_counter` is a counter which counts up to show the killing animation and if you later decrease it it plays backwards for the revive animation. If you count up or down is controlled by the `dead_count_dir` variable which is either 1, or -1. The boolean `is_dead` controls if the player is painted or the killing animation and the last three variables are constants to define the animation:

```python
dead_counter = 0
dead_count_dir = 1  # direction of dead anim
is_dead = False
deathray_distance = 4  # distance between diagonal lines
no_of_deathrays = 8  # number of lines
deathray_prolong = .5  # how many pixels every line grows after each 
```
This method calculates according to the players position the longest path until all lines are out of screen
```python
def calc_max_exploding_line_steps():
    """  Calculates the number of steps for death_anim to play so that all lines left the screen
    :return: Number of steps so that no line segment is visible on screen anymore (to end dead animation)
    """
    max_steps = (max(  # what is the max number of steps to reach the border of screen
        min(player_coords[current_player][0], player_coords[current_player][1]),
        min(player_coords[current_player][1], GAME_WIDTH - player_coords[current_player][0]),
        min(GAME_HEIGHT - player_coords[current_player][1], GAME_WIDTH - player_coords[current_player][0]),
        min(GAME_HEIGHT - player_coords[current_player][1], player_coords[current_player][0]))
                 / deathray_distance) + no_of_deathrays
    max_steps += max_steps * float(deathray_prolong) / deathray_distance  # adapt the no of jmps for diagonal line segm
    return SKIP_TICKS * 2.0 * max_steps
```
Here  we are drawing the death animation in relation to the `dead_counter` variable and if it hits the previously calculated threshold (`max_count`), we revive the player (and flip the direction of the animation in `revive_player`):
```python
def death_anim():
    """shows the player animation in dependency of dead_counter (rays of diagonal lines)
       is calculating the number of max dead_counter (to make all lines disappear)
    """
    global dead_counter
    max_count = calc_max_exploding_line_steps()
    i_end = int(float(dead_counter)/SKIP_TICKS)
    if i_end < 10:
        i_start = 1
    else:
        i_start = i_end - no_of_deathrays
    for index in range(i_start, i_end):
        for d1, d2 in [(1, 1), (-1, -1), (-1, 1), (1, -1)]:  # d1/d2 are x/y-directions
            pt_end = (player_coords[current_player][0] + d1 * index * deathray_distance,
                      player_coords[current_player][1] + d2 * index * deathray_distance)
            p1 = (pt_end[0] - deathray_prolong * d1 * index, pt_end[1] + deathray_prolong * d2 * index)
            p2 = (pt_end[0] + deathray_prolong * d1 * index, pt_end[1] - deathray_prolong * d2 * index)
            hal_draw_line(p1, p2,(255, 255, 255))
    if dead_counter > max_count:  # all lines out of the screen?
        revive_player()
        dead_counter = calc_max_exploding_line_steps()
```

Here we are painting the player or if he is dead we call the above defined function `death_anim`
```python
def paint_player():
    if is_dead:
        death_anim()
    else:
        pos = player_coords[current_player]
        player = [vector_add(pos, (-player_size, 0)), vector_add(pos, (0, player_size)),
                  vector_add(pos, (player_size, 0)), vector_add(pos, (0, -player_size))]
        draw_list(player, color[RED], True)
        if X_SCALE > 1.0:
            hal_draw_rect(vector_add(pos, (-1, -1)), vector_add(pos, (1, 1)), color[WHITE])
        else:
            hal_draw_rect(pos, vector_add(pos, (1, 1)), color[WHITE])  # add single pixel (pygame draws a 3x3 rect on w=0)
```

The `revive_player` function checks for more lives to spare, substracts one, resets the player position and flips the animation direction to play it backwards:
```python
def revive_player():
    global dead_count_dir, player_coords, players_path, player_lives, current_player, game_mode
    if player_lives[current_player] > 0:
        player_lives[current_player] -= 1
        reset_player_pos()
        dead_count_dir = -1
```

If the player was on a roaming path we will reset the position to the start of the path setting upp the `move_mode` and making the fuse invisible again, otherwise there is nothing here to do.
```python
def reset_player_pos():
    global players_path
    if len(players_path) > 0:
        player_coords[current_player] = players_path[0]
        players_path = list()
        move_mode[0] = MM_GRID
        fuse[3] = False
```
Here we kill the player.. it is simple as that. We just set the `is_dead` to `True` and  the `dead_count_dir` to one for a dying animation 
```python
def kill_player():
    global is_dead, dead_count_dir
    is_dead = True
    dead_count_dir = 1
```
In our previous commit we just reset the fuse position to the start of the players_path, if the fuse reached the Styx. Now we can kill our player:
```python
def move_fuse():
[...]
        if vector_equal(fuse[0:2], player_coords[current_player]): # fuse catches player! 
               kill_player()
```
In handle movement we update `dead_counter` and check if it returned to below zero (which means the kill_anim played forward and backward) and then set `is_dead` to false again.
```python
def handle_movement():
    global move_mode, is_dead, dead_counter, dead_count_dir
    if is_dead:
        dead_counter += dead_count_dir * SKIP_TICKS
        if dead_counter <= 0:
            dead_count_dir = 0
            is_dead = False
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
```
[See complete file here](/YogaSurfTech/pyqix/blob/8f196526bb1d932a449a8561561c817c6a297ca3/pyqix.py). Now we have our first opponent hunting the Styx. The game cannot restart  so after losing 3 lives it just freezes and you need to complete restart the program, but before changing this we want to add more opponents. Tomorrow we will add the Sparx!
## End result day 4
<img src="/YogaSurfTech/pyqix/blob/master/screenshots/day_04.png?raw=true"/>