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

Both lists are sorted by their starting minimal y- resp. x-coordinate 

We now step through every vertical line (sorted from left to right) and check if any horizontal lines(which are sorted from top-to-bottom) intersects our vertical line by simply comparing the y-coordinate. If so, we record this y coordinate, if we find a second horizontal line, we have found the end of the vertical line segment and calculate the length and we add this to our bucket. Then we continue stepping through the horizontal lines.

As all lines are either horizontal or vertical we need to do this only once per bucket. 

## Painting the buckets:
tbd