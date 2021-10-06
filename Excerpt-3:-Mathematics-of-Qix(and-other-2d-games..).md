## Linear Algebra Part 1:

### a) Line - Line intersection:
<pre>
V2 + t2 * D2 = V1 + t1 * D1

V2X + t2 * D2X = V1X + t1 * D1X
V2Y + t2 * D2Y = V1Y + t1 * D1Y

if (D1X!=0):
t1 = (V2X + t2 * D2X - V1X) / D1X

V2Y + t2 * D2Y = V1Y + ( (V2X + t2 * D2X - V1X) / D1X ) * D1Y
      t2 * D2Y = V1Y + ( (V2X + t2 * D2X - V1X) / D1X ) * D1Y - V2Y
      t2 * D2Y = V1Y + (  V2X / D1X + t2 * D2X / D1X - V1X / D1X ) * D1Y - V2Y
      t2 * D2Y = V1Y +    V2X / D1X * D1Y + t2 * D2X / D1X * D1Y - V1X / D1X * D1Y - V2Y
      t2 * D2Y - t2 * D2X / D1X * D1Y = V1Y +    V2X / D1X * D1Y - V1X / D1X * D1Y - V2Y
      t2 (D2Y - D2X / D1X * D1Y) = V1Y + V2X / D1X * D1Y - V1X / D1X * D1Y - V2Y
      t2 (D2Y * D1X - D2X *D1Y ) = V1Y + V2X / D1X * D1Y - V1X / D1X * D1Y - V2Y
      t2 = V1Y / (D2Y - D2X / D1X * D1Y) + V2X / D1X * D1Y / (D2Y - D2X / D1X * D1Y) - V1X / D1X * D1Y / (D2Y - D2X / D1X * D1Y) - V2Y / (D2Y - D2X / D1X * D1Y)

      t2 = (V1Y - V2Y)  +  (V2X - V1X ) / D1X * D1Y / (D2Y - D2X / D1X * D1Y)


      c = (D2Y - D2X / D1X * D1Y) <=>   D2Y*D1X - D2X*D1Y
      t2 = (V1Y -V2Y)  +  V2X - V1X )/ c  QED..

else:
t1 = (V2Y + t2 * D2Y - V1Y) / D1Y
V2X + t2 * D2X = V1X + ( (V2Y + t2 * D2Y - V1Y) / D1Y ) * D1X
      t2 * D2X = V1X + ( (V2Y + t2 * D2Y - V1Y) / D1Y ) * D1X - V2X
      t2 * D2X = V1X + (  V2Y / D1Y + t2 * D2Y / D1Y - V1Y / D1Y ) * D1X - V2X
      t2 = V1X / (D2X - D2Y / D1Y * D1X) + V2Y / D1Y * D1X / (D2X - D2Y / D1Y * D1X) - V1Y / D1Y * D1X / (D2X - D2Y / D1Y * D1X) - V2X / (D2X - D2Y / D1Y * D1X)
      t2 = V1X / (D2X - D2Y / D1Y * D1X) + V2Y / D1Y * D1X / (D2X - D2Y / D1Y * D1X) - V1Y / D1Y * D1X / (D2X - D2Y / D1Y * D1X) - V2X / (D2X - D2Y / D1Y * D1X)

      c = (D2X - D2Y / D1Y * D1X)
      t2 = V1X / c + V2Y / D1Y * D1X / c - V1Y / D1Y * D1X / c - V2X / c

t1 = (V2Y + t2 * D2Y - V1Y) / D1Y
</pre>

parallel lines(c = 0):
p3 = p1 + t1 * d1
t1 = p3 - p1 / d1
t2 = p4 - p1 / d1
min(t1,t2)>=0.0
max(t1,t2)<=1.0

### a2) line length: Pythagoras:
c = sqrt(a^2+ b^2)

### b) Polygon hittest:
	- Create outside point
	- construct line between candidate and outside point
	- count intersections between line and polygon
	- if count is odd, your candidate is inside ==> Hit
	- if count is equal your candidate is outside ==> no Hit

### c) Split polygon by a path

orientation is important(see d))!

no double vertexes(line_intersect will crash!)!

### d) Cross product(orientation of a path):

## Linear Algebra Part 2
### e) Area of a Polygon
  1. Crossproduct as area of vector parallelogram
    A x B = |A| * |B| * sin(a)  (a=angle between vectors)
    A x B = - (B x A)
  2. Triangle 1: 3rd vertex is 0
  3. Triangle 2: 3rd vertex is !=0
  4. extension to multiple vectors (orientation):

### f) calculate area of a polygon

### g) 1d walk of a line