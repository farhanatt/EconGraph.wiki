# Design notebook entry

## Last week's critique
In the last critique, Tiffany mentioned the need for a How to Install README.  I've worked on that, and realized how important it is after trying to use my DSL from a fresh install.  Furthermore, she addressed my want to include more supported graphs in my DSL, and how to best support their transformations.  While I've included the production possibilities curve (PPC), which she had addressed specifically in the critique, I've decided to only include supply, demand, and the PPC and support these three curves such that I have a solid proof of concept for the demo.  

Additionally, I'd asked for help on how to improve my syntax.  Tiffany also suggested that I get rid of the `.show()`, and doing so using a general function for plotting curves: `plot(curve1, curve2)`.  I've played around with this idea, and it does work quite nicely.  However, in terms of organization and readability, people using the DSL would need to separate each parameter, the code for each curve, on a separate line because each curve could have many methods chained.  In general, though, this is a solution that I like so far.  I have spent this week tackling this issue because it is the biggest design issue that I still need to tackle.

## Description
This week, I've spent almost all my time working on how best to separate the actual graph component (the actual plot, axes, labels, title) from the curves.  This would get rid of the `.show()` method required for each line, and allow greater customizability from the user standpoint.  In my usability evaluations, where I watch economics video lectures, I've noticed that there's a sequence of events or logical steps that occur when creating a graph that is important to support in the DSL.  

The sequence generally follows these steps: 
1) Define and label the units for each axes (for the PPC, each axes represents a good, and for supply and demand it's usually price and quantity)
2) Define the scale for each axes (increment by 1s, 5s, etc.)
3) Plot the curves 
4) Add any annotations to the graph

Thus, adding the separated graph component is very important.  However, it's been quite difficult to find the correct design and implement the different designs I've come up with.  As has been the case, working with `matplotlib`, a massive graphing library, is not easy -- again, this is a large part of the motivation for my DSL.  However, I've come up with some designs that I'm working on implementing. 

My ideal design would look like some form of JSON with the curves passed in:

```
Graph{
  AxesScale(0, 10, 0, 10),
  AxesLabels(supply-demand),
  DemandCurve().increase(),
  SupplyCurve().decrease()
}
```

This would be possible if my DSL were external.  However, a simple alternative would be to take Tiffany's suggestion and simply provide a method and pass the curves in as parameters, which is my first design:

```
Graph(
  AxesScale(0, 10, 0, 10),
  AxesLabels("supply-demand"),
  DemandCurve().increase(),
  SupplyCurve().decrease()
)
```

For this, as mentioned above, users would have to take initiative to ensure readability and organization by placing each parameter in its own line.  Otherwise, the code may become very unreadable.  Furthermore, I haven't quite figured out a clean implementation for this.  I tried implementing this through pattern matching for each argument, but it has been difficult because I haven't figured out how to match something like `DemandCurve().increase()` because it is returning an instance of an object.  Furthermore, even once I figure that out, any curve could be passed in through several combinations of methods chained together.  For example, I would have to match `DemandCurve().increase()`, `DemandCurve().decrease()`, `DemandCurve().increase().slope_up()`, and so on.  I am continuing to work on trying implementing this, but it remains to be seen if it's possible.  

This leads me to my second design:

```
Graph = Graph()
Graph.Axes([0, 10, 0, 10])
Graph.AxesLabels("supply-demand")
Graph.DemandCurve().increase()
Graph.SupplyCurve().decrease()
Graph.show()
```

This was suggested by Ross in an earlier critique.  While this is nice in that it's the most straightforward to implement, since we're essentially just creating setter methods, it doesn't get rid of the issue of repetitiveness.  Rather than `.show()`, we're including `Graph` in each line, and we'd have to instantiate a `Graph()` object.  However, it is cleaner than having `.show()` in that it does have some logical value: it shows the user that the axes and curves are associated with the same, single graph plot.     

I will continue to work on figuring out which is the best design between the two designs.  If I am successful in implementing the first design, that is the route I'll take.  Otherwise, I may have to settle for the second design. 

## Questions

The most pressing issue is implementing the separate graph component.  Once this is done, I will feel quite happy with what I have for my prototype for the demo.

A question I'd like to ask my critique partners: Do you have any other suggestions for ways to implement the separate graph component?  And are there any further comments or suggestions on syntax?

I spent about 6 hours outside of class this week.  About half the time was spent doing evaluation of the DSL through watching videos and seeing how suitable my design is.  The other half was spent trying to implement the separate graph component, which is the big change to the design I wanted to implement  based on the evaluation.
