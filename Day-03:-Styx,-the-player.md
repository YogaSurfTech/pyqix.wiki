## initialize and paint player
Today we will add a very big chunk of code because the player movement will be the foundation for the opponents as well. All Items follow a similar pattern:
1. define the variables in our global section you need
1. paint the object you are implementing in our `paint_game()`-function
1. define the movement (or behaviour)
1. initializes the variables in our `init()`-function

[(Diff view)](/YogaSurfTech/pyqix/commit/28d417a927e63b735a7d9041fe28057696897524)

That said, we start with the definition of a new color-constant for the red color, then a variable to hold our players position (as we have two players this is a list of two lists where each inner list contains an X- and an Y-coordinate). We add the player´s size and the starting position (on the center of the lower side):
```python
RED = 6
[...]
player_coords = [[], []] # an x/y coordinate
[...]
player_size = 3.0
player_start = [128, 239]
```
Now we need a new functions to paint rectangles as the center of the Styx is a white pixel or rectangle (depending on the scaling). Note here that pygames rect function expects a format of `x,y,width and height`, while I usually go with `x1,y1,x2,y2`. This is just a matter of personal preference and both forms are equivalent:
```python
def hal_draw_rect(point_1, point_2, arg_color):
    point_1 = (point_1[0] * X_SCALE, point_1[1] * Y_SCALE)
    point_2 = (point_2[0] * X_SCALE, point_2[1] * Y_SCALE)
    pygame.draw.rect(screen, arg_color, (point_1[0], point_1[1], point_2[0] - point_1[0], point_2[1] - point_1[1]))
```
We store our coordinates as lists or tuples of integers. Mathematically these are called *vectors*. Here we define just two small operations on them, we will use a lot: Addition and subtraction:
```python
def vector_add(v1, v2):
    return [v1[0] + v2[0], v1[1] + v2[1]]


def vector_sub(v1, v2):
    return [v1[0] - v2[0], v1[1] - v2[1]]
```
With all these functions in place we can now continue our 2nd step, to *paint* the Styx. This is actually pretty easy: we define a list of four coordinates resembling a square rotated by 45 degrees with a white 1-pixel-width center:
```python
def paint_player():
    pos = player_coords[current_player]
    player = [vector_add(pos, (-player_size, 0)), vector_add(pos, (0, player_size)),
              vector_add(pos, (player_size, 0)), vector_add(pos, (0, -player_size))]
    draw_list(player, color[RED], True)
    if X_SCALE > 1.0:
        hal_draw_rect(vector_add(pos, (-1, -1)), vector_add(pos, (1, 1)), color[WHITE])
    else:
        hal_draw_rect(pos, vector_add(pos, (1, 1)), color[WHITE])  # add single pixel (pygame draws a 3x3 rect on w=0)
```
Having the `paint_player()` function finished we are calling it in our `paint_game()` function, to make it visible:
```python
def paint_game():
    [...]
    paint_player()
```
We skip the 3rd step of defining the movement (as this is getting slightly complicated, see next commit) and directly jump to our 4th step of initializing the variables of our 1st step. We initialize livecounter and the starting positions for both players, knowing that we will add a two-player-mode later:
 
```python
def init():
    global window_surface, screen, logo, fonts, active_live, inactive_live, player_lives, player_coords
    [...]
    player_lives = [start_player_lives, start_player_lives]
    player_coords = [player_start, player_start]
```
If you start the game know you can see the Styx on its starting position, but unfortunately nothing is moving, so we should fix this as the next step!
## move player on playfield
To move the player we need some stuff:
* the build in math-module  to calculate square roots and getting the sign of a number
* itertools to create later a function to iterate a list pairwise

[(Diff view)](/YogaSurfTech/pyqix/commit/02b8fefc5660d0527d1d1fdc76dbabe31fbc9c6f)
```python
import math
import itertools
```
As we want to control the Styx by keys we need to keep the pressed keys in a list called `pressed_keys` and also use booleans for the four directions. We set these booleans to `False`:
```python
pressed_keys = []  # sequence of pressed keys and current state
[...]
up = down = left = right = False
```
Here we define another vector function which tells us if two vectors are equal:
```python
def vector_equal(v1, v2, epsilon=0.00001):
    delta = (v1[0] - v2[0])**2 + (v1[1] - v2[1])**2
    return delta < epsilon
```
here we create a function to traverse a list in pairwise motion, so if we have a list of `(A,B,C,D)` we will get `(A,B), (B,C), (C,D)`.
We will use this function whenever we iterate over a list of points which form a path. The function `itertools.tee` will return 2 iterators, we will move the second iterator forward by 1 with the `next()`-function and then create wit the `zip()`-function a new list with both elements of the iterators.
```python
def pairwise(iterable):
    """s -> (s0,s1), (s1,s2), (s2, s3), ..."""
    a, b = itertools.tee(iterable)
    next(b, None)
    return zip(a, b)
```
Now we are heading deeper into the geometrical functions we need. I will explain them in deeper detail in the [Excerpt 3: Mathematics of Qix](/YogaSurfTech/pyqix/wiki/Excerpt-3:-Mathematics-of-Qix(and-other-2d-games..)). This one is for calculating the distance of a point to a line(-segment). Remember mathematically lines are endless, but here we are always thinking of limited linesegments which are only existing between the two given points:
```python
def distance_point_line(pt, l1, l2, sqrt=True):
    """returns distance between point and line segment
    optionally omits calculating square root if only comparison is needed
    :param pt: 1st point
    :param l1: 1st point of line segment
    :param l2: 2nd point of line segment
    :param sqrt: if false returns squared distance
    :return: (squared) distance between points
    """
    a = pt[0] - l1[0]  # var A = x - x1;
    b = pt[1] - l1[1]  # var B = y - y1;
    c = l2[0] - l1[0]  # var C = x2 - x1;
    d = l2[1] - l1[1]  # var D = y2 - y1;
    dot = a * c + b * d
    len_sq = c * c + d * d
    param = -1
    if len_sq != 0:  # in case of 0 length line
        param = float(dot) / len_sq

    if param < 0:
        xx = l1[0]
        yy = l1[1]
    elif param > 1:
        xx = l2[0]
        yy = l2[1]
    else:
        xx = l1[0] + param * c
        yy = l1[1] + param * d

    dx = pt[0] - xx
    dy = pt[1] - yy
    retval = dx * dx + dy * dy
    if sqrt:
        retval = math.sqrt(retval)
    return retval
```
The next function will calculate the point(s) where two line segments are intersecting. This function is important for collision detection:
```python
def intersect_line(p1, p2, p3, p4, strict=False):
    """
    This function will intersect the two lines given by two points each
    boolean flag strict will determine if 2nd point belongs to line
    (so if line (( 0,  0) - (0,100) ) will intersect
    with line   (-50,100)- (50,100) )
    :param p1: 1st point of first line
    :param p2: 2nd point of first line
    :param p3: 1st point of second line
    :param p4: 2nd point of second line
    :param strict: if true excludes 2nd point of each line
    :return: returns point of intersection or
             () if no intersection or
             the two points, if parallel lines overlap
    """
    retval = ()
    t1 = t2 = 2.0
    d1 = (p2[0] - p1[0], p2[1] - p1[1])
    d2 = (p4[0] - p3[0], p4[1] - p3[1])
    det = float(d1[0] * d2[1] - d2[0] * d1[1])
    if det == 0:  # same direction => parallel lines? or same line?
        d3 = (p3[0] - p1[0], p3[1] - p1[1])  # delta between p1 and p3
        d4 = (p4[0] - p2[0], p4[1] - p2[1])  # delta between p2 and p4
        det2 = float(d1[0] * d3[1] - d3[0] * d1[1])  # determinant to check if delta3 is same as delta1
        det3 = float(d2[0] * d4[1] - d4[0] * d2[1])  # determinant to check if delta3 is same as delta1
        if det2 == 0 and det3 == 0:  # same line
            if d1[0] != 0:  # either d1[0] (dx must be >0 or dy >0 or its not a line)
                t1 = (float(p3[0] - p1[0]) / d1[0])  # calc factor on same line
                t2 = (float(p4[0] - p1[0]) / d1[0])
            elif d1[1] != 0:
                t1 = (float(p3[1] - p1[1]) / d1[1])
                t2 = (float(p4[1] - p1[1]) / d1[1])
            elif d2[0] != 0:  # p1 and p2 are same -> swap p1,p2 with p3,p4
                t1 = (float(p1[0] - p3[0]) / d2[0])
                t2 = (float(p2[0] - p3[0]) / d2[0])
            elif d2[1] != 0:
                t1 = (float(p1[1] - p3[1]) / d2[1])
                t2 = (float(p2[1] - p3[1]) / d2[1])
            else:  # p1 and p2 are same AND p3 and P4 are same: return p1 if they are all same
                if p1 == p3:
                    return p1
        else:  # parallel lines do not intersect
            return ()
        # either one of them is in limit[0..1] or they are on different sides..
        if min(t1, t2) <= 1.0 and max(t1, t2) >= 0.0:
            t1n = max(min(t1, t2), 0.0)
            t2n = min(max(t1, t2), 1.0)
            retval = ((p1[0] + t1n * d1[0], p1[1] + t1n * d1[1]),
                      (p1[0] + t2n * d1[0], p1[1] + t2n * d1[1]))
            if retval[0] == retval[1]:
                retval = retval[0]
    else:
        t1 = float(d2[0] * (p1[1] - p3[1]) - d2[1] * (p1[0] - p3[0])) / det
        t2 = float(d1[0] * (p1[1] - p3[1]) - d1[1] * (p1[0] - p3[0])) / det
        if strict:
            if 0.0 <= t1 < 1.0 and 0.0 <= t2 < 1.0:  # point has to be on line segment
                retval = (p3[0] + t2 * d2[0], p3[1] + t2 * d2[1])
        else:
            if 0.0 <= t1 <= 1.0 and 0.0 <= t2 <= 1.0:  # point has to be on line segment
                retval = (p3[0] + t2 * d2[0], p3[1] + t2 * d2[1])
    return retval
```
The next function will determine of a point is inside or outside of a defined polygon.
```python
def is_inside(polygon, candidate, outside_point=(), strict=True):
    """
    will determine, if a given candidate point is inside the polygon
    parameters:
        polygon (list of two dimensional points)
        candidate a 2D-Point which is in question to be in or outside of the poly
        outside_point a point guaranteed to be on the outside, if not given,
                     method will calculate one(slower)
        strict controls, if boundary lines belong to the polygon (False) or not (True)
    returns True, if candidate is inside polygon
            False, if candidate is outside of polygon
    """
    on_line = False
    for index in range(0, len(polygon)):
        vertex1 = polygon[index]
        vertex2 = polygon[(index + 1) % len(polygon)]
        intersect = intersect_line(vertex1, vertex2,  # TODO: use Point-line intersection, not line-line..
                                   candidate, candidate, strict=True)
        if len(intersect) > 0:  # intersection was found
            on_line = True
    if on_line:
        return not strict
    if len(outside_point) != 2:  # if outside_point is not given, create one
        max_x = max_y = min_x = min_y = 0  # calc polys bounding box
        for vertex in polygon:
            if vertex[0] > max_x:
                max_x = vertex[0]
            if vertex[0] < min_x:
                min_x = vertex[0]
            if vertex[1] > max_y:
                max_y = vertex[0]
            if vertex[1] < min_y:
                min_y = vertex[0]
        delta = (max_x - min_x, max_y - min_y)  # diagonal of bounding box
        outside_point = (max_x + delta[0], max_y + delta[1])  # move outside
    intersection_count = 0
    for index in range(0, len(polygon)):
        vertex1 = polygon[index]
        vertex2 = polygon[(index + 1) % len(polygon)]
        intersect = intersect_line(vertex1, vertex2,
                                   outside_point, candidate, strict=True)
        if len(intersect) > 0:  # intersection was found
            if isinstance(intersect[0], float):
                # if type(intersect[0]) == type(float(0)):
                intersection_count += 1
    return (intersection_count % 2) == 1
```
This function will find the linesegment of a list linesegemnts where a given point is on. This function we need (for example)to find the linesegment the player is currently resting. As this function is called a lot it deals only with  axis aligned linesegments so only strictly horizontal or vertical lines are supported.
```python
def find_intersect_index(arg_poly, point, candidates=None, close=True):
    """
    find the line segment on which a given point resides
    :param arg_poly: the list of points forming the (counter-circular) axis aligned polygon
    :param point: the point which should be searched
    :param candidates: a part of poly array to avoid traversing all segments
    :param close:  True, if the polygon is closed(like playfield)or
                   False if the polygon is open (like path)
    :return:  the indexes into arg_poly (multiple entries if point is on a vertex)
    """
    retval = []
    upper_limit = len(arg_poly)
    if not close:
        upper_limit -= 1
    if candidates is None:
        candidates = range(0, upper_limit)
    for index_src in candidates:
        index_dst = (index_src + 1) % len(arg_poly)
        xl = min(arg_poly[index_src][0], arg_poly[index_dst][0])
        xh = max(arg_poly[index_src][0], arg_poly[index_dst][0])
        yl = min(arg_poly[index_src][1], arg_poly[index_dst][1])
        yh = max(arg_poly[index_src][1], arg_poly[index_dst][1])
        if xl <= (point[0]) <= xh and yl <= (point[1]) <= yh:
            retval.append(index_src)
    return retval
```
This is a helper function to deal with the return of the `intersect_line()`-function
```python
def get_first_collision(collision, ignore_pt=(-1, -1)):
    """examines a collision result and returns either the ignore_pt, if collision only happened in
    ignore_pt or the other point of the collision"""
    candidate = ignore_pt  # reset candidate to default value and check the collision
    for collide in collision:
        if type(collide[0]) == tuple:  # result is a line-> take vertex which is not ignore_point
            for vertex in collide:
                if not vector_equal(vertex, ignore_pt):
                    candidate = vertex
                    break
        elif type(collide[0]) == float:  # result is a single point; only valid, if not ignore_point
            if not vector_equal(collide, ignore_pt):
                candidate = collide
                break
    return candidate
```
Here we check if a line intersects with a polygon. It returns the intersection points optionally sorted by distance to `p1`:
```python
def check_line_vs_poly(p1, p2, poly_path, close=True, sort=True):
    """collides a line with a polygon
    returns a list of points or lines(collinear) with collisions"""
    retval = []
    for p3, p4 in pairwise(poly_path):  # check each line segment
        res = intersect_line(p1, p2, p3, p4)
        if len(res) > 0:
            retval.append(res)
    if close:
        res = intersect_line(p1, p2, poly_path[-1], poly_path[0])  # don't forget the closing line..
        if len(res) > 0:
            retval.append(res)

    def local_distance(px):
        if type(px[0]) == tuple:
            dist = distance_point_line(p1, px[0], px[1])
        else:
            dist = (px[0] - p1[0]) ** 2 + (px[1] - p1[1]) ** 2
        return dist

    if sort:
        retval.sort(key=local_distance)
    return retval
```
So where do we need all these functions? In our `move_player()`-function! Here everything comes together. We got an argument `movement` which is a vector to which our Styx wants to travel, however certain conditions can apply:
* the direction is outside of our playfield (no movement allowed)
* the direction is into the playfield (no movement allowed for now)
* direction is according to the linesegment the styx is located on, but it moves beyond the limits of the line-segment (stop at end of linesegment)
So the first lines check if there is any movement at all, otherwise it returns directly as no change happened. Otherwise it uses the `find_intersect_index()`-function to find the line-segemnt the Styx is located on (`possible_moves`) and creates a copy of the player-coordinates called `candidate` and adds the movement vector to it, so the candidate is pointing now to the new position.
Now we check if we are moving into the playfield or exceeding the line-segment limits, if so it resets the Players position to the last corner: 
```python
def move_player(movement):
    if [0, 0] == movement:
        return player_coords[current_player]
    # get all lines our player stands on..(max. 2, if player stays on corner)
    possible_move = []
    possible_move = find_intersect_index(playfield[current_player], player_coords[current_player])
    candidate = list(player_coords[current_player])
    candidate = vector_add(candidate, movement)

    if len(possible_move) > 0:  # Player is standing on grid
        new_result = find_intersect_index(playfield[current_player], candidate)
        if len(list(set(possible_move) & set(new_result))) == 0:
            # we are leaving the segment, either by overshooting ... or starting a new line
            # go single pixel into direction of candidate
            short_candidate = list(player_coords[current_player])
            if movement[0] != 0:
                short_candidate[0] += math.copysign(1, movement[0])
            if movement[1] != 0:
                short_candidate[1] += math.copysign(1, movement[1])
            if is_inside(playfield[current_player], short_candidate, strict=True):
                candidate = player_coords[current_player]
            else:  # just overshooting..clip it to last corner point
                # intersecting movement with playfield
                tmp = [playfield[current_player][possible_move[0] - 1]]
                for mv in possible_move:
                    tmp.append(playfield[current_player][mv])
                tmp.append(playfield[current_player][(possible_move[-1] + 1) % len(playfield[current_player])])
                collision = check_line_vs_poly(player_coords[current_player], candidate, tmp, close=False)
                candidate = get_first_collision(collision, ignore_pt=player_coords[current_player])
    return candidate
```
ok after this rather abstract mathematically movement of the Styx, we got to some easier place: the actual definition of the `movement` argument. Depending if the left, right, up or down button is pressed, we add or substract 1 from either the X- or Y-coordinate, then if we still have players live left, we will call `move_player`:
```python
def handle_movement():
    movement = [0, 0]
    if left:
        movement[0] -= 1
    if right:
        movement[0] += 1
    if up:
        movement[1] -= 1
    if down:
        movement[1] += 1
    if player_lives[current_player] > 0:
        player_coords[current_player] = move_player(movement)
```
How do we know if a key is pressed? We store them in the list of `pressed_keys` and set the boolean flags according to the last keys. The reason for this is that people sometimes press multiple buttons at the same time, so if you press up, then left up may still be pressed but we are more interested in the left as you pressed it later also if you release left, we may to continue to move up again.
```python
def press_key(key):
    global pressed_keys, left, right, up, down
    if key in [pygame.K_LEFT, pygame.K_RIGHT, pygame.K_UP, pygame.K_DOWN]:
        pressed_keys.append(key)
    if key in [pygame.K_LEFT, pygame.K_RIGHT, pygame.K_UP, pygame.K_DOWN]:
        left = right = up = down = False
    if key == pygame.K_LEFT and pygame.K_RIGHT not in pressed_keys:
        left = True
    if key == pygame.K_RIGHT and pygame.K_LEFT not in pressed_keys:
        right = True
    if key == pygame.K_UP and pygame.K_DOWN not in pressed_keys:
        up = True
    if key == pygame.K_DOWN and pygame.K_UP not in pressed_keys:
        down = True
```
to keep track of the correct content of `pressed_keys`, we remove the released keys here:
```python
def release_key(key):
    global pressed_keys, left, right, up, down
    if key in [pygame.K_LEFT, pygame.K_RIGHT, pygame.K_UP, pygame.K_DOWN]:
        pressed_keys.remove(key)
    status = False
    if len(pressed_keys) > 0:
        status = True
        key = pressed_keys[-1]
    left = right = up = down = False
    if key == pygame.K_LEFT and pygame.K_RIGHT not in pressed_keys:
        left = status
    if key == pygame.K_RIGHT and pygame.K_LEFT not in pressed_keys:
        right = status
    if key == pygame.K_UP and pygame.K_DOWN not in pressed_keys:
        up = status
    if key == pygame.K_DOWN and pygame.K_UP not in pressed_keys:
        down = status
```
in our gameloop we will now call the eventhanlding functions as soon as pygame is reporting a key-event:
```python
def gameloop(): 
   [...]
                if event.type == KEYDOWN:
                    press_key(event.key)
                if event.type == KEYUP:
                    release_key(event.key)
            handle_movement()
  [...]
```
At last we update the printed message to give users an instruction how to move the Styx:
```python
    print("Controls:")
    print("The standard MAME keyset is used:")
    print("Cursor keys are Joystick")
```
Now you should be able to move the Styx around the (still) rectangular playfield. Note that if you change the window or game resolution, the time to cross a side of the playfield stays always the same, this is important as the game should always guarantee the same timing.
## move player roaming 2 move modes
For creating the roaming mode we need to setup a state model to keep track of the current state of the Styx. Then we will add the remaining color constants, as we will use most of them now anyway. After this we add the three new global variables: 
* `players_path` keeping the coordinates of the roaming path
* `half_frame_rate` for allowing the Styx to move only every second frame for slow speed
* `move_mode` keeping track if Styx is located on grid (playfield), or horizontal or vertical roaming
* boolean flags for fast and slow keys

[(Diff view)](/YogaSurfTech/pyqix/commit/bac9d407654e144bfaa1904d44402fbaa23d19aa)
```python
MM_GRID = "grid"         # MoveModes
MM_SPEED_FAST = "fast"
MM_SPEED_SLOW = "slow"
MM_VERTICAL = "free_vertical"
MM_HORIZONTAL = "free_horizontal"
[...]
GREY = 5
[...]
BLUE = 7
GREEN = 8
DARKRED = 9
CYAN = 10
[...]
players_path = []  # the path the player will draw on screen
[...]
move_mode = [] # holds state and sub_state(for movement) of the general game
[...]
fire_slow = fire_fast = up = down = left = right = False
```
The paint function is easy as we have setup the infrastructure already in previous commits. We just need to select the color according the slow or fast move mode:
```python
def paint_playerpath():
    idx = DARKRED  # paint playerpath
    if move_mode[1] == MM_SPEED_FAST:
        idx = CYAN
    draw_list(players_path, color[idx], False)
```
Then we need to add the call to our `paint_game()`-function:
```python
def paint_game():
    [...]
    paint_playerpath()
    paint_player()
```
The biggest change are in the `move_player()`-function. Please examine the diff-view as we modified greater parts of the function. We start to add a `global` section to modify the variables and then checking for odd framecounter _and_ SLOW motion so we exit early and implement a working half speed move. After this we check if the player still is located on the playfield ("GRID") and search via  `find_intersect_index()`-function for the occupied line segment.    

Inside the movement code we now allow the creation of the `players_path`: if the player moves inside the playfield we are setting up `move_mode` and `players_path`

we add a complete new clause if the player is roaming. Here we check for path-path collision (movement is not possible) and path-playfield collision (will be handled in next commit):
```python
def move_player(movement):
    global move_mode, players_path, half_frame_rate
    half_frame_rate = False
    [...]
    if move_mode[0] != MM_GRID and move_mode[1] == MM_SPEED_SLOW and frame_counter % 2 == 1:
        half_frame_rate = True
        return player_coords[current_player]  # process slow movement with half of the framerate to avoid floats    [...]
    [...]
    if move_mode[0] == MM_GRID:
        possible_move = find_intersect_index(playfield[current_player], player_coords[current_player])
    [...]
 if is_inside(playfield[current_player], short_candidate, strict=True) and (fire_slow or fire_fast):
                # initialize a new PATH
                move_mode[0] = MM_HORIZONTAL
                if movement[0] == 0:
                    move_mode[0] = MM_VERTICAL
                move_mode[1] = MM_SPEED_FAST
                if fire_slow:
                    move_mode[1] = MM_SPEED_SLOW
                path_mode = move_mode[1]
                # todo: check that  player_path and candidate do not overlap with playfield partially
                #       (will trigger empty polygon fill)
                collision = check_line_vs_poly(player_coords[current_player], short_candidate,
                                               playfield[current_player], close=True, sort=False)
                start_point = get_first_collision(collision, ignore_pt=player_coords[current_player])
                players_path = [start_point, start_point]
                possible_move = []  # allows to jump into next outer if for free roaming
    [...]
    if len(possible_move) == 0:  # Player is roaming a new line
        if fire_slow or fire_fast:
            old_movemode = move_mode[0]
            if movement[0] != 0:
                move_mode[0] = MM_HORIZONTAL
                movement[1] = 0
            elif movement[1] != 0:
                move_mode[0] = MM_VERTICAL
            if old_movemode != move_mode[0]:  # change of direction -> store coord
                players_path.pop()  # remove last coords as they are current position
                players_path.append((player_coords[current_player][0], player_coords[current_player][1]))
                players_path.append((player_coords[current_player][0], player_coords[current_player][1]))
            else:
                players_path.pop()
                players_path.append((player_coords[current_player][0], player_coords[current_player][1]))
            # check for inter path collision
            collision = check_line_vs_poly(player_coords[current_player], candidate, players_path, close=False)
            candidate_tmp = get_first_collision(collision, ignore_pt=player_coords[current_player])
            if not vector_equal(candidate_tmp, player_coords[current_player]) and \
                    not vector_equal(candidate_tmp, players_path[0]):  # player touches his own path: do not move
                candidate = list(player_coords[current_player])
            players_path.pop()
            players_path.append((candidate[0], candidate[1]))
            # check for playfield collision
            collision = check_line_vs_poly(player_coords[current_player], candidate, playfield[current_player],
                                           close=True)
            candidate_tmp = get_first_collision(collision, ignore_pt=player_coords[current_player])
            if not vector_equal(candidate_tmp, player_coords[current_player]) and \
                    not vector_equal(candidate_tmp, players_path[0]):
                players_path.pop()  # player touches playfield => split field and end free_mode
                players_path.append((candidate_tmp[0], candidate_tmp[1]))
                players_path = [(int(x[0]), int(x[1])) for x in players_path]  # conv playerpath to int (fill algo)
                candidate = players_path[-1]

        else:  # in roaming mode only move if fast or slow button is pressed
            candidate = list(player_coords[current_player])
        # we are not allowing moving outside the playfield
    if not is_inside(playfield[current_player], candidate, strict=False):
        candidate = player_coords[current_player]
```
after the complicated `move_player()`-function we now just need to finish the setup by initializing the `move_mode`
```python
def init():
    global window_surface, screen, logo, fonts, active_live, inactive_live, player_lives, player_coords, move_mode
    [...]
    move_mode = [MM_GRID, MM_SPEED_SLOW]
```
handling pressing the fast and slow-keys:
```python
def press_key(key):
    global pressed_keys, left, right, up, down, fire_slow, fire_fast
    [...]
    if key == pygame.K_LALT:
        fire_slow = True
    if key == pygame.K_LCTRL:
        fire_fast = True
```
handling the release of these keys:
```python
def release_key(key):
    global pressed_keys, left, right, up, down, fire_slow, fire_fast
    [...]
    if key == pygame.K_LALT:
        fire_slow = status
    if key == pygame.K_LCTRL:
        fire_fast = status
```
and update the welcome message to show the keys:
```python
if __name__ == '__main__':
    [...]
    print("<CTRL> is FAST button")
    print("<ALT> is SLOW button")
    [...]
```
Now you can move the Styx in two different modes: on the playfield and free roaming in 2 different speeds, but after roaming, you cannot return to moving along the grid. This is the next and last change for today.

## splitting playfield after roaming
The last step for today is detecting and handling, if the player ends roaming mode and update the playfield accordingly. As soon as the Styx collides in roaming mode with the playfield again, the playerspath will be uesd to split the playfield into two polygons. one will be the new playfield and the second will be filled as "claimed"in a color which shows the slow or fast mode.
[(Diff view)](/YogaSurfTech/pyqix/commit/eb2f37b1b1c278984b402df9d95d2bb3b7329a6c)

So we start to define two lists for keeping the claimed polygons and their color:
```python
old_polys = [[], []]
old_poly_colors = [[], []]
```
Now we need to create some more functions for supporting. First we need a function to draw polygons. Pygame offers this to us so we will use this for the moment(we just transform into our game-resolution as we did this with all other coordinates):
```python
def hal_fill_poly(point_list, arg_color):
    if len(point_list) > 2:
        transformed = [(pnt[0] * X_SCALE, pnt[1] * Y_SCALE) for pnt in point_list]
        pygame.draw.polygon(screen, arg_color, transformed)
```
as you can split a polygon on its vertices, you create sometimes duplicate vertexes which create zero-length lines. To avoid dealing with these edgecases we wemove all duplicates:
```python
def remove_double_vertex(polygon):
    """
    will remove all double vertexes in a polygon list TODO use faster ALGO
    to avoid problems in intersect_line, if no line, but the same point
    is given double points will always arise if you start a new path on a corner
    """
    removals = []
    old_v = (-1, -1)
    for index in range(len(polygon) - 1, 0, -1):
        if polygon[index][0] == old_v[0] and polygon[index][1] == old_v[1]:
            removals.append(index)
        old_v = polygon[index]
    for index in removals:
        del polygon[index]
    return polygon
```
This method will later calculate the area covered by a polygon.
```python
def calc_area(polygon):
    retval = 0
    for index in range(0, len(polygon)):
        v1 = polygon[index]
        v2 = polygon[(index + 1) % len(polygon)]
        retval += (v1[0] * v2[1] - v1[1] * v2[0])
    return retval / 2.0
```
Here is qix heart: the routine to split a polygone by a path. The method is actually simple if you think of it:
`players_path` collides at exactly 2 points with playfield: the start and the end, so we just need to check on which linesegments these two points lie, the polygon by splicing it at these coordinates and adding `players_path` to make sure we are always having the correct (counterclockwise) sequence we may need to reverse which is done in the middle part of the function. after this we just assemble the new polygons, remove the duplicate vertexes and return the result:
```python
def split_polygon(arg_poly, path):
    """
     this is one of the heart routines of qix, the splitPolygon method,
     which will be called if a new polygon must be drawn. It returns 2 Polygons:
        the one which should be filled
        the other one which is the new free space(with the qix in it..)
    """
    poly1 = []
    poly2 = []
    # 1st: get line from poly of start point
    start_index = find_intersect_index(arg_poly, path[0])[0]
    # 2nd: get line from poly from end point
    end_index = find_intersect_index(arg_poly, path[-1])[0]
    # construct 2 new polys by splitting the poly on start and end edges and
    # inserting the path in both polys
    if start_index > end_index:
        start_index, end_index = end_index, start_index
        path.reverse()
    # check path orientation by scalar product(?) if starts on same segment
    if start_index == end_index:
        dx_path = path[-1][0] - path[0][0]
        dy_path = path[-1][1] - path[0][1]
        dx_poly = arg_poly[(start_index + 1) % len(arg_poly)][0] - arg_poly[start_index][0]
        dy_poly = arg_poly[(start_index + 1) % len(arg_poly)][1] - arg_poly[start_index][1]
        if dx_path * dx_poly + dy_path * dy_poly < 0:
            start_index, end_index = end_index, start_index
            path.reverse()
    seg1 = arg_poly[0:start_index + 1]
    seg2 = arg_poly[start_index + 1:end_index + 1]
    seg3 = arg_poly[end_index + 1:]

    path1 = list(path)
    poly1.extend(seg1)
    poly1.extend(path1)
    poly1.extend(seg3)

    path2 = list(path)
    path2.reverse()
    poly2.extend(path2)
    poly2.extend(seg2)
    poly1 = remove_double_vertex(poly1)
    poly2 = remove_double_vertex(poly2)
    return poly1, poly2
```
We are adding the drawing of the `old_polys` into the `paint_playfield()`-function. the `enumerate()` function returns the index and the element of a list. We need to use the index to find the correct color stored in our `old_poly_colors` list. Then we draw a nice white outline around our `old_polys`:
```python
def paint_playfield():
    for idx, iter_poly in enumerate(old_polys[current_player]):
        hal_fill_poly(screen, old_poly_colors[current_player][idx], iter_poly)
    for iter_poly in old_polys[current_player]:
        draw_list(iter_poly, color[WHITE])
    [...]
```

Again, the biggest change is done in the `move_player()`-function. We already were detecting the 2nd collision with our playfield and now we add the code to 
1. split the playfield
2. check which of the resulting polys should be claimed (for the moment we just take the second)
3. calculate points, add color clear `players_path` and reset `move_mode`:
```python
def move_player(movement):
    global move_mode, players_path, half_frame_rate, old_polys, old_poly_colors, scores, playfield
    [...]
            if not vector_equal(candidate_tmp, player_coords[current_player]) and \
                    not vector_equal(candidate_tmp, players_path[0]):
                players_path.pop()
                players_path.append((candidate_tmp[0], candidate_tmp[1]))
                players_path = [(int(x[0]), int(x[1])) for x in players_path]
                candidate = players_path[-1]
                # 1st: split playfield
                poly1, poly2 = split_polygon(playfield[current_player], list(players_path))
                players_path = [(int(x[0]), int(x[1])) for x in players_path]
                candidate =  players_path[-1]
                # 1st: split playfield
                poly1, poly2 = split_polygon(playfield[current_player], list(players_path))
                old_playfield_area = abs(calc_area(playfield[current_player]))
                # 2nd: check which poly is new playfield(the one with the qix inside)
                playfield[current_player] = poly1
                old_polys[current_player].append(poly2)
                # 3rd: calc points, add color and handle supersparx on path
                i = CYAN
                slow_factor = 1
                if path_mode == MM_SPEED_SLOW:
                    i = DARKRED
                    slow_factor = 2
                playfield_area = abs(calc_area(playfield[current_player]))
                complete = abs(calc_area(new_playfield))
                old_percentage = old_playfield_area * 100 / complete
                new_percentage = playfield_area * 100 / complete
                new_points = int((old_percentage - new_percentage) * 100) * slow_factor
                points[current_player] += new_points
                old_poly_colors[current_player].append(color[i])
                path_mode = None
                players_path = []
                move_mode[0] = MM_GRID
     [...]

```

```python
def handle_movement():
    global path_mode
    [...]
    spd_idx = 1
    if fire_fast and path_mode == MM_SPEED_SLOW:
        path_mode = MM_SPEED_FAST
    if fire_slow and move_mode[0] != MM_GRID and path_mode == MM_SPEED_SLOW:
        spd_idx = 0
    if left:
        movement[0] -= player_speed[spd_idx]
    if right:
        movement[0] += player_speed[spd_idx]
    if up:
        movement[1] -= player_speed[spd_idx]
    if down:
        movement[1] += player_speed[spd_idx]
```

## Endresult Day 3:
[See complete file here](/YogaSurfTech/pyqix/blob/eb2f37b1b1c278984b402df9d95d2bb3b7329a6c/pyqix.py). Wow! This was a huge step forward! We created a huge number of methods which are (and will be in the future) quite useful. The core of our gameplay is already there. To make a game out of it, we need opponents. For today you can enjoy drawing and conquering ??% of the area ..
<img src="/YogaSurfTech/pyqix/blob/master/screenshots/day_03.png?raw=true"/>
