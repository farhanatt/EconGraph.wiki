Critique by: Tiffany Fong

From our last conversation, you said you definitely wanted to use Jupyter in your DSL and have an internal DSL in Python. Then your challenges for this week are creating a syntax that removes the host language's flavor and the implementation. 

First, you said you were worried about importing a Python library and then using the library's name in order to use the methods. However, I found that if you type `from myLibrary import *`, then you don't have to use the library name and can directly call your methods.

http://stackoverflow.com/questions/8783261/python-math-module


Next, you asked for help on creating a syntax that doesn't make the users feel like they are programming. Since your target audience are economics students, you can have methods for all common types of graphs. As for your parameters, you mentioned that you want something like "SupplyCurve(up)" to shift the graph upwards rather than asking the user for specific numbers to shift by. I think this is a good idea. I'm also curious how important axes scales are in simple econ graphs. I feel like the simple shifting function would be easier without an axes scale because you don't need to worry about precise numbers. I don't know if Jupyter allows graphes to be shown without axes scales, but it's something to look into.

A good thing to do this week is exploring Jupyter and matplotlib's capabilities. How does matplotlib plot all the common econ graphs, and how does it allow multiple lines within one graph? Also, I figure that Jupyter can import well-established libraries, but how would it incorporate your library? I think understanding Jupyter and matplotlib will be very helpful in finding ways to express graphs in a non-programming way.
