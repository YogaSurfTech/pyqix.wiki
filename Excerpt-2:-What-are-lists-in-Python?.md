If you are just begin to program, you may not heard, or understood the thing called **arrays**. I mean, you have variables, ok but for what do I need arrays? Arrays are nice, if you have multiple items forming one thing, for example an address book containing multiple contacts. So, you cannot say:
```python
adr1 = "Joseph Conrad"
adr2 = "Mary Shelley"
adr3 = "Herman Melville"
```
This would mean to modify you code every time you want to add a contact and even worse, you cannot really _work_ with your data:
- how would you like to sort or  filter it?
- print a list of all contacts?

So we need a mechanism to group items together. These are **Lists**
## Lists, because sometimes a single item is not enough
In older computer languages, like C, C++ BASIC, Java, etc. there is a data structure called **array**. Arrays are basically a fixed number of items. Just imagine it as a box of eggs: you buy 6 eggs in a box, the box can handle only 6 eggs _or less_. But what happens if you want to put 7 or more eggs into the box? In these older computer languages this leads to memory corruption and possible security holes. Therefore modern computer languages are using a data structure called **"List"**, which is an Array which grows on demand. But this growing feature comes with a cost: it takes sometimes time to make space for more elements. Luckily todays computers are so fast that for normal usecases this is not a serious topic in most cases, so developers are favoring lists over arrays and you are enouraged to use lists as well, especially as Python does not even offer an fixed-size array type.
### What is a list?
A **list** in Python is a _modifiable_ data structure to group same _or different_ items and be able to access them in arbitrary sequence. A good example is 2d-coordinates: They are belonging together so you can use a list to keep 2 numbers in 1 variable, neat!
### What is a tuple?
Python knows tuples and lists and they are similar, but different, as you cannot _change_ the values inside a tuple.
So if you want to change values inside a list, do not use a tuple:

Example:
```python
tuple=(1,2,3)
list=[1,2,3]
list[0] = 2 # OK
tuple[0]=2 # will not work!
TypeError: 'tuple' object does not support item assignment
```
Tuples are nice to just pack for a short moment multiple items together, for example a return value _and_ the error message, if a problem arose. While you usually need multiple calls to different functions (see Windows function [GetLastError()](https://docs.microsoft.com/en-us/windows/win32/api/errhandlingapi/nf-errhandlingapi-getlasterror) for an example, how far you can get into this rabbit hole). In Python you can just return multiple, different items in a tuple. But apart from modification, tuples and lists can be treated very similar.

### looping
```python
result = 0
my_list = [1,2,3]
for element in my_list:
    result += element

print(result)  # will output "6"
```
### accessing elements
```python
my_list = [" ", "hello", "my", "beautiful", "world"]
print(my_list[1] + my_list[0] + my_list[4])  # will output "hello world"
print(my_list[2] + my_list[0] + my_list[3])  # will output "my beautiful"
print(my_list[5])  # will not work
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
IndexError: list index out of range
```
## Python´s cool list features:
### going multidimensional: nested lists
```python
a=[[],[],[]]
a[0].append("T")
a[1].append("T")
a[2].append("T")
a[0].append("I")
a[1].append("A")
a[2].append("O")
a[0].append("C")
a[1].append("C")
a[2].append("E")
>>> a
[['T', 'I', 'C'], ['T', 'A', 'C'], ['T', 'O', 'E']]
```
### slices
A very nice feature in Python's List is the function to slice it. If you imagine the List as a long queue of "things" you can slice outt a new list by using an index with a colon and a second and even third operator:
```python
a = ["Joseph Conrad", "Mary Shelley", "Herman Melville", "Walter Francis White", "Jules Verne"]
print(a[2:])  # prints "['Herman Melville', 'Walter Francis White']"
print(a[:2])  # prints "['Joseph Conrad', 'Mary Shelley']"
print(a[1:3]) # prints "['Mary Shelley', 'Herman Melville']"
print(a[::2]) # prints "["Joseph Conrad", "Herman Melville", "Jules Verne"]"
```
You can see that the start number is _inclusive_(it starts with that index, default is 0), while the stop number is _exclusive_(it stops before this index, default is last element) and the third argument is the "step-size", to step through the list(default is 1)
### list comprehensions
Say you want to have a list with 10 entries each a tuple with a number from 30000 down to 21000 and the same string "QIX"
```python
highscore = []
for i in range(10):
    highscore.append((30000-1000*i, "QIX"))
```
the same with list comprehensions:
```python 
highscore = [(30000-1000*i,"QIX") for i in range(10)]
```
List comprehensions are just a shorter and more concise way to create a list. It makes your code more readable as you have definition and initialization in a single line.
### wrapping around
If you use negative indexes, you can "wrap-around to the end of the list. 
```python
>>> a = ["Joseph Conrad", "Mary Shelley", "Herman Melville", "Walter Francis White", "Jules Verne"]
>>> print(a[-1])  # prints "Jules Verne"
>>> print(a[-3])  # prints "Herman Melville"
>>> print(a[-6])
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
IndexError: list index out of range
```
### dealing with the devil: using lists as data structures 
```python
def draw_circle(circle_struct)
    pygame.draw.circle(screen, circle_struct[2], circle_struct[0], circle_struct[1])

my_circle = [(100, 100), 50, (255, 0, 0)]
draw_circle(my_circle)

```
