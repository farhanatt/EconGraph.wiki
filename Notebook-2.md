# Design notebook entry

## Last week's critique
Tiffany's critique gave me some excellent tangible help with my project.  I mentioned in the design and implementation milestone that one of my biggest fears was inability to remove enough Python flavor from my internal DSL.  One big issue was the need to specify the name of the imported library that would contain the DSL. Tiffany found out that if you type `from $LibraryNameHere import *`, there would be no need to prefix function calls from the library with the library name.  

Furthermore, I mentioned the idea of making transformations completely qualitative, eliminating the need for specific numbers when shifting curves, for example: `SupplyCurve(up)`.  Tiffany agreed that this is a good idea since it'd be faster and easier for users. Additionally, she questioned whether having the option of specifying axes scales would be useful at all.  I thought that it would be useful for some cases, if there are exact numbers involved in the graphs.  However, reflecting on this, I don't remember having to use specific numbers often.  Usually, when numbers are involved, they are just filler numbers for examples.  So, this could be one layer of complexity to remove, also justifying the purely qualitative transformations.

Overall, the critique was very helpful in getting me started on removing host language flavor, as well as in pushing me in the direction I think I want to go in for the DSL's syntax.

## Description

**TODO:** Fill in this part with information about your work this week:
important design decisions, changes to previous decisions, open questions,
exciting milestones, preliminary results, etc. Feel free to include images
(e.g., a sketch of the design or a screenshot of a running program), links to
code, and any other resources that you think will help clearly convey your
design process.

This week, I worked on implementing a prototype of my DSL.  My hope was that in the process of actually developing the prototype, I would run into implementation limitations that would influence my design, as well as generally have to make design decisions as I worked.  My initial idea for syntax, back in the `project-ideas` assignment, could be described as a JSON-like syntax.  It would look similar to the following block of code: 

```
Graph{
  SupplyCurve(Slope: 0.5, X-axis: 0, Y-axis 1)
  DemandCurve(Slope: 0.5, X-axis: 0, Y-axis 1)
```

As Dan mentioned in a critique, the JSON-like structure leaves little room for fluidity and doesn't feel like much of a language.  Additionally, this syntax requires inputting "Slope: 0.5" instead of just 0.5, which is both too verbose and unnatural.  Furthermore, this requires inputs to be quantitative, which I don't think is the best way for users to express their graphs, as discussed above.  I thought a better way to do this, was to treat curves as separate objects.  For example:

```
DemandCurve().shift("up").slope("down") 
``` 

This would give us a "default" demand curve, as well as a demand curve that has shifted up (increased demand) and has a slope that is flatter than normal.  I like this syntax because it is very clear what curves are being transformed, and what transformations are occurring.  Furthermore, rather than having parameters into functions that may not necessarily indicate what transformation is occurring (for example, think of `SupplyCurve(0.5, 0, 1)`.  Users would have to know the order of transformation inputs by heart.).  This reduces the need to implement functions that take optional parameters, and instead simply call transformation functions only when they are required, which is an implementation advantage.  One issue I can see is that if I have many graphs, how do I associate curves to specific graphs?  At the moment, this is not an issue since Jupyter works with cells.  With cells, all curves declared in one cell would be in one graph, and any code for a new graph would go in a separate cell. So far, I've implemented `shift()` and `slope()` on `DemandCurve()` and `SupplyCurve()`.  I now need to implement the ability to do method chaining.  I haven't quite figured out how to do this yet.  I also need to implement more transformations and curves, which means mostly working on implementing all the curves in `matplotlib`. 

## Questions

Right now the most pressing issue is finalizing the syntax.  I think I'm pretty close on this.  One design decision that I need to make is whether I want to support users being able to create custom graphs.  Right now, with qualitative transformations as the syntax, it stops users from creating very complex transformations and therefore completely custom graphs, that they would ideally be able to save to and call with a single command. Whether I want to implement this or whether I even have time is a decision I'll have to make soon.

Something my critique partners could help me with right now is giving me feedback on the syntax.  What do you think of the syntax I've described above, and does my reasoning for choosing this syntax make sense?  Are there any concerns you may have with this syntax?

I spent between 4 and 6 hours on the project this week.  Most of the time was spent implementing the prototype and as a result also making design decisions along the way.  I also spent some time before implementing the prototype coming up with a basic idea of what the syntax should look like.
