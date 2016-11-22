Critique by: Tiffany Fong

Writing a "How-to-install" piece on the README is good. But it should be clearer what programs you need beforehand (i.e. anaconda or pip (Ross prefers pip), Python 3, matplotlib). If you have the time and resources, try to install your DSL on a friend's computer or a lab computer. 

Currently there are two `EconGraph.py` files on your repo, but there is the danger of not updating both files.

You said there were more complicated graphs that you want your DSL to plot (i.e. PPC, the one that looks `1 = xy`). They would be good to include as long as the transformations are worded clearly, and new graphs should be easier to create if there is one variable that changes the graph. For example, maybe the `1 = xy`-looking graph has a single variable that determines how sharp its angle is.

For the syntax, I recommend having a general function for plotting different curves: `plot(curve1, curve2)`. That way, you don't have to say `show()` multiple times. Ross said that Python has type-checking, so maybe you can leverage that to plot different curves the way they are supposed to. `type(4)  ->  Int`. I'm not sure how to improve the syntax otherwise, since an internal DSL still retains a host language flavor.