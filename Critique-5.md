Critique by: Ross Wollman

I think Farhan's choice to support a limited number of graphs for
a proof of concept is good so that more of the language side can
be explored. Following Tiffany's comments from last week, I'm glad
to hear that you have reimplemented some of your language to remove
the need to continuously call `show` which was cumbersome.

Looking through you notebook, I noticed your proposed syntax is
```python
Graph.Axes([0, 10, 0, 10])
```

I would, however suggest two alternatives:

```python
Graph.Axes(x = (xLower, yUpper), y = (yLower, yUpper)) # where x*, y* are some numbers
```

OR

```python
Graph.Axes(x = [xLower, yUpper], y = [yLower, yUpper])  # where x*, y* are some numbers
```

By using keyword arguments and separating the `x` and `y`, I think it would make it
easier to read your internal DSL. (I wasn't entirely sure of the order of `[0, 10, 0, 10]`, other than
assuming it went `[xLower, xUpper, yLower, yUpper]`)

In terms of adding custom graphs, my proposed syntax would be:

```python
Graph = Graph()
templateGraph = new Template("some-name", settings = {}) 
Graph.addTemplate(templateGraph)

# Then it could be used like
Graph.custom("some-name")
```

In terms of preserving this in Jupyter notebook from cell to cell, I am
unfamiliar with its mode of operations.

***

### In Class Points

> ...cleaner way to annotate graphs 

I agree the current method is a bit unnatural; however, to annotate a graph precisely
this may be necessary. Perhaps to make it easier, you could add some default positions
that could be specified (e.g. `quadrantI`, `quadrantII`, `quadrantIII`, `quadrantIV`, `center`, `topLeft`, etc.)

> ...better errors

Since your langugage is an internal DSL of python, you may be stuck with certain error messages; however,
you could do some type checking on input parameters to give the user better errors than relying on
whatever is returned by python natively or matplot lib.

For example, if you tried doing

```
Graph.Axes(["asd","asdsad"])
```

you could return an error, "Axes expected a list of String!" or at the very least check if the
list is of appropriate length and return a concise error message instead of the stack trace.

Certain errors, you will be unable to nicely wrap up; e.g. calling an undefined method.

> ...whitespace sensitivity

I agree this would helpf ensure nicer formatting, but this will likely require converting the
langugae to an external DSL since python is only a certain degree of whitespace sensetive.

> ...custom graphs

See above write-up!

> ...side-by-side graphs

I think this would be very useful! Perhaps you could have a notion of a window and define graphs in a matrix
corresponding to how they should be layed out relative to one another:

```
Layout([Graph1, Graph2])    # side by side

Layout([[Graph1],
        [Graph2]])          # vertically stacked

Layout([[Graph1, Graph1P],
        [Graph2, Graph2P],
        [Graph3, Graph3P]]) # matrix of graphs
```

Anyways, nice job on the project so far 👍 I'm excited to see the final product!