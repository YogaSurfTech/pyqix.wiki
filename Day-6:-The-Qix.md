## qix movement and killing player
```python
```
## adding death bubble anim to qix death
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
```