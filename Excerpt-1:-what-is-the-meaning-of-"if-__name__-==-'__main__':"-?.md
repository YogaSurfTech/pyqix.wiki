To understand the meaning of this line we have to first explain what python understands as a *module*:
# Python Module
A .py file is called a **module**. It can consists of(all these elements are optional):
* **variables**: A distinguished part of memory to store some information, an integer, a string, lists of variables or a mixture of all of them.
* **instructions**: These are instructions executed directly if you start the .py or import it. Instructions usually manipulate variables or compare them and do something depending on the comparison result
* **methods**: These are groups of instructions to perform a specific task, you can create methods because you want to keep these instructions together and point out the meaning of them, or you need this functionality on different places, so you want to write it only once and then *call* the method. Methods can have *arguments* and can return *values* 
* **classes**: A class is a combination of methods and variables, which belong together and create a new **type** of variable. A string in python is a good example: if you declare `a="Hello World"` you can print the content of the string as it is a variable (`print(a)`) but you can also call functions on the string: `a.find("H")`. In this way classes are a good way to group *methods* to the data structures they are working with.

# Using a python module
There are two ways of using a module:
* you can call it directly: `python my_module.py`
* you can import it and use its contents:
<pre>
import my_module
my_module.do()
</pre>
by importing a module, all instructions, which are not part of classes or methods are immediately executed. This is used to directly initialize a module, setup the necessary infrastructure, memory etc.

# How to make a module work as a standalone and to be used as import?
This answers our introducing question:
When you start a python module directly, the build in variable `__name__` is `__main__`, if it is imported by another script the content is the name of the script the interpreter was started with. 
In this way you can differentiate your program to do things depending if it is imported as a module from some other program or is started directly