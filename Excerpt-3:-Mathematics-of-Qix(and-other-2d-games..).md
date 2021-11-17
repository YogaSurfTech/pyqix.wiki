For 2D-Games you need only simple mathand most of it has a geometrical representation. This is a very good opportunity to brush up your math skills. 
# Linear Algebra Part 1:

## a) Line - Line intersection:
The most important and central topic is line intersection or better line-*segment* intersection. As usually you are operating in games with line segments with a beginning and an end and not very often with unlimited lines.

<img src="https://raw.githubusercontent.com/YogaSurfTech/pyqix/master/screenshots/lineseg_intersect.svg" width="50%"/>

A line segment is usually defined as the two points limiting the segment. We are calling them P0 and P1. To draw a line you usually interpolate between these two position with the delta vector `D1 = P1-P0`. The line segment is then defined as: 
`P0 + t1 * D1` (for t between 0.0 and 1.0). 

<img src="https://raw.githubusercontent.com/YogaSurfTech/pyqix/master/screenshots/lineseg_intersect2.svg" width="50%"/>

So if you have two linesegments you just need to check if they intersect:

`V1 + t1 * D1 = V2 + t2 * D2`

This looks like an equation with 2 variables but actually in 2D these are 2 equations:
<pre>

(I):  V2X + t2 * D2X = V1X + t1 * D1X
(II): V2Y + t2 * D2Y = V1Y + t1 * D1Y
</pre>
if one line is complete horizontal(DY=0) or vertical(DX=0) you have to use eq. I or eq. II first:
<pre>
if (D1X!=0):
  t1 = (V2X + t2 * D2X - V1X) / D1X
</pre>
this `t1` can now be inserted and we can resolve this equation to `t2`:
<pre>
V2Y + t2 * D2Y = V1Y + ( (V2X + t2 * D2X - V1X) / D1X ) * D1Y
      t2 * D2Y = V1Y + ( (V2X + t2 * D2X - V1X) / D1X ) * D1Y - V2Y
      t2 * D2Y = V1Y + (  V2X / D1X + t2 * D2X / D1X - V1X / D1X ) * D1Y - V2Y
      t2 * D2Y = V1Y +    V2X / D1X * D1Y + t2 * D2X / D1X * D1Y - V1X / D1X * D1Y - V2Y
      t2 * D2Y - t2 * D2X / D1X * D1Y = V1Y +    V2X / D1X * D1Y - V1X / D1X * D1Y - V2Y
      t2 (D2Y - D2X / D1X * D1Y) = V1Y + V2X / D1X * D1Y - V1X / D1X * D1Y - V2Y
      t2 (D2Y * D1X - D2X *D1Y ) = V1Y + V2X / D1X * D1Y - V1X / D1X * D1Y - V2Y
      t2 = V1Y / (D2Y - D2X / D1X * D1Y) + V2X / D1X * D1Y / (D2Y - D2X / D1X * D1Y) - V1X / D1X * D1Y / (D2Y - D2X / D1X * D1Y) - V2Y / (D2Y - D2X / D1X * D1Y)

      t2 = (V1Y - V2Y)  +  (V2X - V1X ) / D1X * D1Y / (D2Y - D2X / D1X * D1Y)
</pre>
The last term can be transformed into a more common form called the **determinant**:
<pre>
      det = (D2Y - D2X / D1X * D1Y) <=>   D2Y*D1X - D2X*D1Y
      t2 = (V1Y -V2Y)  +  V2X - V1X ) / det  
</pre>
here is just the second case it the line is not complete vertical:
<pre>
else:
  t1 = (V2Y + t2 * D2Y - V1Y) / D1Y
  V2X + t2 * D2X = V1X + ( (V2Y + t2 * D2Y - V1Y) / D1Y ) * D1X
        t2 * D2X = V1X + ( (V2Y + t2 * D2Y - V1Y) / D1Y ) * D1X - V2X
        t2 * D2X = V1X + (  V2Y / D1Y + t2 * D2Y / D1Y - V1Y / D1Y ) * D1X - V2X
        t2 = V1X / (D2X - D2Y / D1Y * D1X) + V2Y / D1Y * D1X / (D2X - D2Y / D1Y * D1X) - V1Y / D1Y * D1X / (D2X - D2Y / D1Y * D1X) - V2X / (D2X - D2Y / 
D1Y * D1X)
        t2 = V1X / (D2X - D2Y / D1Y * D1X) + V2Y / D1Y * D1X / (D2X - D2Y / D1Y * D1X) - V1Y / D1Y * D1X / (D2X - D2Y / D1Y * D1X) - V2X / (D2X - D2Y / D1Y * D1X)
</pre>
Also here you can find the determinant at the end:
<pre>
        det = (D2X - D2Y / D1Y * D1X)
        t2 = V1X / det + V2Y / D1Y * D1X / det - V1Y / D1Y * D1X / det - V2X / det

        t1 = (V2Y + t2 * D2Y - V1Y) / D1Y
</pre>
The lines intersect if `t1` and `t2` both are between 0.0 and 1.0.
Here the trivial part of non parallel lines:
```python
    d1 = (p2[0] - p1[0], p2[1] - p1[1])
    d2 = (p4[0] - p3[0], p4[1] - p3[1])
    det = float(d1[0] * d2[1] - d2[0] * d1[1])
    t1 = float(d2[0] * (p1[1] - p3[1]) - d2[1] * (p1[0] - p3[0])) / det
    t2 = float(d1[0] * (p1[1] - p3[1]) - d1[1] * (p1[0] - p3[0])) / det
    if 0.0 <= t1 < 1.0 and 0.0 <= t2 < 1.0:  # point has to be on line segment
        return (p3[0] + t2 * d2[0], p3[1] + t2 * d2[1])
```

### parallel lines(det = 0):
parallel lines (case 3 or 4 in first picture) can either be parallel (case 3) or can share a segment (case 4).

To check if this is the same line, we calculate the difference between `p3` - `p1` and `p4` - `p1`. Calculating the determinants shows us if all 4 points (p1, p2, p3 and p4) are on the same line (all 3 determinants are 0). If so, we just need to divide by any d1 or d2 which is not zero to get our factors `t1` and `t2`.
The factors need to be between 0.0 and 1.0 otherwise the segments are separated and not overlapping:
```python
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
```

## b) line length: Pythagoras:
If you know how to intersect line(-segments), the next important thing is to measure distances. Luckily this is on todays computer supereasy and very well known. You can just use the old friend from every math pupil: Pythagoras.
<img src="https://raw.githubusercontent.com/YogaSurfTech/pyqix/master/screenshots/pythagoras.svg" width="30%"/>
The distance between 2 points in 2d forms a rectangular triangle with the distance as the hypothenuse (c) in our diagram and the sides (a and b) as the differences between the two points.

c = sqrt(a^2+ b^2)

```python
    dx, dy = vector_sub(pt_1, pt_2)
    length = math.sqrt(dx ** 2 + dy ** 2)
```

## c) Polygon hittest:
The idea of the polygon hittest (to check, if a given point is inside or outside of a given polygon) is very easy to understand:

If you know, that a specific point is outside of a polygon, then you just need to count the intersections of the line between these points with the polygon. if the number of intersections is even, the point is outside, if odd, the point is inside. If the polygon is convex, there is always only 0, 1 or two intersections, but the best thing is, that this works for any polygon:

- Create outside point
- construct line between candidate and outside point
- count intersections between line and polygon
- if count is odd, your candidate is inside ==> Hit
- if count is even, your candidate is outside ==> no Hit

<img src="https://raw.githubusercontent.com/YogaSurfTech/pyqix/master/screenshots/polygon_hittest.svg" width="30%"/>

```python
   intersection_count = 0
    for index in range(0, len(polygon)):
        vertex1 = polygon[index]
        vertex2 = polygon[(index + 1) % len(polygon)]
        intersect = intersect_line(vertex1, vertex2,
                                   outside_point, candidate, strict=True)
        if len(intersect) > 0:  # intersection was found
            intersection_count += 1
    return (intersection_count % 2) == 1
```
## d) Cross product(orientation of a path):

## e) Split polygon by a path
One of the most central (and sometimes hard to grasp) features in Qix is the Filling of a new area and how Qix is determining the new area. Obviously it needs to separate the playfield into two and then fill one or the other. So which one is to fill is easy by using the polygon hittest, but how to split a given polygon? Luckily this is in 2D much easier than in 3D. Basically what you need to do is:

- find the intersection of the start point of the path with the polygon (called "start")
- find the intersection of the end point of the path with the polygon (called "end")
- split the polygon along these two intersections in 3 segments (**seg1**: from 1st vertex to start, **seg2**: from start to end, **seg3**: from end to last vertex of polygon):
- 1st polygon is: seg1, path, seg2
- 2nd polygon is  reversed_path, seg2

You need to reverse the points in the second poly to maintain the orientation of the polygons.

<img src="https://raw.githubusercontent.com/YogaSurfTech/pyqix/master/screenshots/split_poly.svg" width="50%"/>

Trivial split without special cases(no orientation check, path reversal):
```python
    poly1 = []
    poly2 = []
    # 1st: get line from poly of start point
    start_index = find_intersect_index(arg_poly, path[0])[0]
    # 2nd: get line from poly from end point
    end_index = find_intersect_index(arg_poly, path[-1])[0]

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
    return poly1, poly2
```
On arbitrary splitting paths you need to figure out the polygon and the path orientation first(see d) crossproduct for more info).
If your path starts or ends on a polygon vertex, you will end up with double vertexes, which later can cause problems, so better remove these double vertexes afterwards (this is not shown here but done in the qix source).

## Linear Algebra Part 2
## f) Area of a triangle
  1. Crossproduct as area of vector parallelogram
    A x B = |A| * |B| * sin(a)  (a=angle between vectors)
    A x B = - (B x A)
  2. Triangle 1: 3rd vertex is 0
  3. Triangle 2: 3rd vertex is !=0
  4. extension to multiple vectors (orientation):

## g) calculate area of a polygon

## h) 1d walk of a line
If you want to walk along a line in computergames it makes sense to see the 1d-path as a curved number line. In our case we use the complete length of the path to orient us. In this way you need only a single number to show the location on this path and there are only 2 directions: forward and back.
For example if our path is defined as 4 points (note the counterclockwise order of the coordinates):
```python
path=[(10,10),(10,110),(110,110),(110,10)]
```
The whole length of this path is either **300** (if path is not considered closed) or **400** (if closed). So to mark a spot on this path you just need a single number between 0 and 300/400, instead of x/y coordinates and without dealing different offsets, slopes or splitting up a jump to cover corners. See in this example 4 different points. You can move counterclockwise by adding a positive amount to your number and clockwise with a negative :

<img src="https://raw.githubusercontent.com/YogaSurfTech/pyqix/master/screenshots/1d_walk_line.svg" width="30%"/>
