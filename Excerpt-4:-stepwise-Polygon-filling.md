# Filling a polygon step-by-step
back in the days of our Qix game computers were so slow that filling a polygon was a very slow task. So slow, that you could watch the computer doing it. Filling an arbitrary poylgon took a few sec. depending on the size of the area to fill. So we want to emulate this effect by using a stepwise poly-fill algorithm in Qix, instead of using the instant polygon filling method provided by *pygame*. In our case we will fill the polygon horizontal from left to right.

Note however, that we do a **profound simplification** here: We can only fill **axis aligned polygons** with only horizontal and vertical lines.

The Polygon fill algorith splits the polygon in so called *buckets* where each bucket contains a vertical slice of constant height boxes. These constant height boxes we fill with vertical lines one line at a time.

See this polygon as an example:

<img src="https://raw.githubusercontent.com/YogaSurfTech/pyqix/master/screenshots/stepwise_poly.svg" width="30%"/>

The example shows that we will have 12 buckets(colored alternating), every bucket contains:
- an x-start-coordinate
- an x-end coordinate 
-  a list of "boxes" (actually we just need the y-coordinate and the length). 

Note also there is no overlapping of buckets. Every x-coordinate is occupied by a single bucket (with 1 or more "boxes" inside).

So how do we create these buckets?
## Splitting the polygon in horizontal segments:
For this we need to create two lists: 
- horizontal lines
- vertical lines

Both lists are sorted by their starting minimal y- resp. x-coordinate. First we go through each line in our polygon and calculate the difference between the two points, then we sort the line according to their orientation (either dx or dy is zero, otherwise the line is not pure horizontal or vertical):
```python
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
```

We now step through every vertical line (sorted from left to right) and check if any horizontal lines(which are sorted from top-to-bottom) intersects our vertical line by simply comparing the y-coordinate. If so, we record this y-coordinate as `y_start` and set `is_on_poly = True`, if we find a second horizontal line(we have to, otherwise the polygon is not a valid), we have found the end of the vertical line segment and calculate the length and we add both found y-coordinates to our bucket. Then we continue stepping through the horizontal lines adding more vertical line segments if the horizontal lines happen to intersect our vertical line.

As all lines are either horizontal or vertical we need to do this only once per bucket (there is a little more bookkeeping and checking for bordercases):
```python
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
            [...]
            retval.append(bucket)
            already_visited.add(x_start)
```

## Painting the buckets:
Having the datastructure in place, painting the polygon stepwise is straight forward:

We have already calculated the number of all pixels occupied by the polygon `total_pixel_count` and we now count during each paint up to this number up by a constant add called the `fillrate`.

 Then we go through the list of buckets and paint the complete buckets which are fit into the amount of pixel to be painted (`increment`) as a rectangle and then paint the fractional part as a number of vertical lines until we exceeded the requested amount of pixels: 
```python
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
```