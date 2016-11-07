# Language design and implementation overview
## Language design
So far, I've worked on understanding and finalizing how my 'ideal' syntax for my DSL would be implemented, given the decisions I've made thus far.  
A user would use Jupyter notebook to write programs in my language.  This is convenient for the user because Jupyter notebook easily allows users to switch between notetaking, which would be done in Markdown cells, and creating graphs, done in Python code cells.  The cells are built in to the Python Jupyter notebooks, so there's almost no setup to be done.  Each Python cell is essentially a Python REPL, thus, individual commands can be run.  This means users need to have very minimal Python knowledge, if any at all.  All users have to do to set up the notebook to use the DSL would be to import the library, a simple one-liner, in the first cell of the notebook.  Then, we'd be able to call commands from the imported DSL library.  When the user runs the cell (`Shift` + `Enter`), the commands would be evaluated and a graph would appear below the cell.

The computational model that my language performs is data interpretation.  Based on the commands a user enters in the cell, we will be able to interpret what kind of graph that they want and produce it.

I have yet to decide whether the language would have any data structures.  One way that I've thought that the syntax would look like is by declaring some object and calling some methods on that object to create elements object that would represent certain curves or details about that graph.  However, as noted in a comment on my project pitch, this could be very JSON-like and have very little language design to it, and be potentially limiting.  Another way that a data structure could be involved is in a potential feature in which users would be able to create custom graphs and then save that graph as a callable function.  For example, if a utility curve was not supported in the library by default, a user would be able to manually create that graph using the library, and then save it as `UtilityCurve()`. However, this is a "nice-to-have" feature that is only going to be implemented if time permits.

At this point, I don't see a need for control flow structures in my DSL.  I don't think scenarios that require looping or conditionals exist or would be common when creating graphs specifically for economics.

A program in my DSL would only require the curves that a user would want to graph as input.  So, if the user wanted to graph a supply and demand curve, they would only need to specify that they want a supply curve and demand curve, and a graph would be able to be generated from that.  Optionally, users could specify transformations for each curve as inputs.  So far these are the items that I want to support:
- Slope
- Movements of curves ((for cases like the first graph here)[http://www.economicsonline.co.uk/Competitive_markets/Shifts_in_supply.html])
- Intercepts (starting and ending x and y values)
- Equilibrium point (point at which curves intersect)
These would be inputs to the functions that create the individual curves in a graph. The outputs would be an image that represents the graph specified.

The program would throw an error if there is a function called that does not exist.  Errors are shown in Jupyter notebook below a cell when it's run.  There would be a Python error that would appear saying that the function called does not exist.  This is not ideal, as we won't expect users to even be familiar with programming and the fact that errors like these can appear.  I will have to find a way to show the most human-readable error message possible.  Otherwise, programs go wrong only when users get a graph they didn't expect they were specifying, which is communicated quickly by the graph appearing in line.


## Example computations
The most common introductory economics graph is a supply-demand graph.  The user would simply call the functions that would create a supply curve and demand curve from the DSL's library (yet to be determined how exactly this will work -- hopefully it doesn't require specifying the library name at each call), probably called SupplyCurve() and DemandCurve().  This would output a graph that has a supply curve (upward sloping line) and demand curve (downward sloping line).  By default, each axes would be scaled from 1 to 5, with the curves intersecting at (2.5, 2.5).  

If the user wanted to show a shift in the supply curve, they'd specify an input for it.  So this would look something like SupplyCurve(___some input specifying shift___).  Ideally, the input would be simply be "up" or "down", rather than something numerical, since this is one of the biggest issues with normal graphing libraries.  Having to be super precise with the numbers at which a curve starts or ends is too time consuming for someone taking quick notes in class.  This would apply to slope and intercept transformations too.

## Language implementation

Given that I've decided on using Jupyter notebook as my language's runtime environment, my DSL would best be implemented as an internal DSL, written in Python.  This decision was made because the purpose of my DSL is to create graphs.  When asking the question "What happens when a program in your DSL runs?", the answer is that a graph that the user specified should appear.  Thus, to best accomodate the purpose of the DSL, a live runtime environment is essential.  Furthermore, Jupyter's default supported language is Python.  While there are kernels available for running other languages, I chose Python since I have some familiarity with it, it has pretty good tools to support creating DSLs (this is mostly from conversation with Prof. Ben), and has a relatively easy to use plotting/graphing library.

One major syntax decision that I _will_ have to make is whether the DSL library name appears in the syntax.  Of course, I would rather it not appear, but I will have to find out whether this is possible.  If it isn't, my syntax may have to change significantly, possibly involving a more object-oriented approach. 

The DSL's syntax represents the front-end, or user interface of the language.  The intermediate representation is going to be python code that calls the `matplotlib` plotting library.  The semantics are then handled by matplotlib itself. 
