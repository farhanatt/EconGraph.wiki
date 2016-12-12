## Introduction

EconGraph helps students in economics courses take notes more easily. EconGraph is a DSL that allows students to easily create digital economic graphs in their notes.

Currently, the note-taking experience in economics classes is subpar. Students take notes by-hand, transcribing lectures and drawing graphs. This doesn't sound like a terrible experience; however, I believe it can be vastly improved. Much of the frustration is rooted in the fact that lecture slides often contain major points or leading questions of a lecture, but don't elaborate on these points or answer these questions. Rather, the answers or explanations are given verbally. It goes without saying that assessments revolve around the answers to the major questions and therefore the things said in class. As a result, it's often important to be able to transcribe the things Professors say in class for several minutes at a time.

Transcribing is much easier on a computer. Typing removes the pain point of illegible handwriting when trying to keep up with the Professor's lecture, and is simply faster. So, why do students still handwrite notes? They do so because of the odd occasion when graphs appear in lecture.  Using a computer doesn't allow for easy switching between typing and creating graphs. In fact, creating graphs in general is difficult on a computer.

Thus, EconGraph solves this problem by creating a fast and simple way for students to create digital economics graphs in the same place they type their notes.  Students can benefit from a DSL that addresses this need because it allows them to type notes, ensuring they keep up with the pace of lecture, and create graphs.  A DSL is appropriate because it allows students to use a language close to the English language to create graphs.  This allows them to stay in the flow of note-taking, without needing to switch apps or take their hands off the keyboard.  Furthermore, it allows for cleaner, more legible graphs.  A _domain specific_ language is particularly helpful because of the limited scope.  Common characteristics of economics graphs can be generated with a single word, instead of having to specify specific points as in other general graphing libraries. 

## Language design

EconGraph is designed to run in the Jupyter Notebook application (referred to as Jupyter).  Jupyter allows users to take Markdown notes and run code in "notebooks."  Notebooks consist of individual cells that either contain Markdown or code.  A code cell operates as a REPL, allowing code to be evaluated and run inline.  

EconGraph is an internal DSL, with Python as its host language.  Therefore, users use EconGraph by typing EconGraph code in Python code cells in Jupyter.    

The computational model of the DSL is data interpretation.  It essentially takes in a list of curves and transformations to the curves or graph as input, and outputs an image of a graph representing the conditions specified.  As such, the syntax resembles common data-input formats such as JSON.  The following is an example of the syntax:

```
g = Graph()
g.setTitle("Example graph")
g.setLabels(Macro)
g.plot(
   DemandCurve().increase(),
   SupplyCurve().slope_vertical()
)
```

The language revolves around the `Graph` object, which represents the "graph" elements, such as the axes and actual plot.  The `Graph` object is also responsible for plotting the curves.  

There are no other DSLs in this domain, so the closest comparable are general graphing libraries.  The syntax provides an advantage for users over other general purpose graphing libraries because of the lack of quantitative specification required.  In economics, especially in introductory economics, of interest is the movement and trends of curves rather than specific numbers.  Thus, allowing users to simply say `DemandCurve()`, and have a standard demand curve appear is of great benefit.  Other graphing libraries, at best, would require users to specify x and y coordinates of the curve, and be much more precise.  The syntax purposely avoids quantitative specifications.  This is time consuming and requires much more effort than is efficient while listening to a lecture.  Thus, a mostly qualitative DSL is the biggest advantage of this syntax.  

As noted above, the main data structure in EconGraph is the `Graph()` object.  This holds all information pertaining to the graph being generated.  Furthermore, each curve is an object that has methods that transform and customize the curve.  There are no control flow structures in the DSL, as they are generally not needed in the process of creating economics graphs.

In terms of errors, syntax errors are limited to calling functions that don't exist. There is risk of semantic errors where users generate graphs that they weren't expecting.  Error handling is communicated through Jupyter notebook, with standard Python error messages for syntax errors.  I do handle type errors, printing relatively informative error messages when wrong input types are provided.  This is a much better alternative than long, scary python errors that can appear for type errors.

## Example Programs
To get a better sense of the syntax and design of the language, an example program is below. 

This program shows off a wide array of the features in EconGraph.  The `graph` variable is an instance of `Graph()`.  This holds all information pertaining to a particular graph.  We can set the title and axes scales, and mark and annotate points using methods on the graph object.  The `setLabels()` method takes in a "type" of graph, such as money market or loanable funds, and sets the labels and titles appropriately.  The most important method is `plot()`.  This takes in an arbitrary number of curve objects, such as `DemandCurve()` and `SupplyCurve()` and plots these curves on the graph.  The curves can be transformed through their methods, including `increase()`, which plots the appropriate curve showing an increase in demand or supply.     
```
graph = Graph()
graph.setAxes(0, 100, 0, 100)
graph.setLabels(MoneyMarket)
graph.plot(
    DemandCurve().increase(),
    SupplyCurve().decrease()
)
graph.annotate_point('original equilibrium', (50,50), (30,10))
graph.mark_point("hello",10)
```

Here's the output:

![](https://s3-us-west-2.amazonaws.com/farhan-dsl/Screen+Shot+2016-12-10+at+12.38.07+AM.png)

## Language Implementation
As mentioned above, my DSL is an internal DSL written in Python.  I made this choice mostly because of the compatibility with Jupyter notebook.  The default supported language in Jupyter notebook is Python.  Though there are other supported kernels, they are not official and comprehensive.  The choice came down to Scala, Python, and Ruby because of the supported kernels and suitability for DSLs.  I chose Python because I had at least some experience programming in it and through conversation with Prof. Ben found that it had decent functionality for creating DSLs.  

Furthermore, I chose to create an internal DSL because the main value add of this language to the domain is the speed and efficiency of creating graphs.  Thus, having a way to show images of graphs quickly and in-line with notes was extremely important for me.  Jupyter notebook provided this functionality, removing a lot of potential back-end, non-language-design work, but it meant that I needed to use an internal DSL.  While an internal DSL works decently well, I would have preferred to create an external DSL because it would remove many limitations due to having to conform to the host language.  This would be possible if a Jupyter notebook kernel was written for the language, but this was out of the scope of the project.

Because my DSL is internal, the language architecture is relatively simple.  The syntax is implemented by a set of classes that represent the objects used in the DSL.  There is a class for the graph object, and one for each curve supported.  These classes each have methods that allow for modification of the curves or the graph itself.  Each class ultimately executes matplotlib code.  I consider Matplotlib to be the intermediate representation, and all the semantics are also handled by matplotlib.  

The data is passed from the graph class to the other curves when each curve object is called by the user.  For example, when `DemandCurve()` is called, the demand curve is plotted relative to information stored in the graph object, specifically the axes coordinates.  When DemandCurve() is called, there is a method named `translate` which updates the axes coordinates and therefore the x and y coordinates to plot in the DemandCurve object.  For transformations, I use closure methods in order to delay the transformations until the translate method is called.  So, when `DemandCurve().increase()` is called, although the user calls the `increase()` method, all it does is add the actual method that does the transformation, `_increase()` into a field in the DemandCurve object indicating that it needs to be called later.  When all the `translate` method is called, the transformations are then executed and the graph gets generated by matplotlib and shown in Jupyter notebook.  

## Evaluation

While EconGraph addresses a specific domain, I don't find that it is particularly DSL-y.  It is definitely far from a general purpose language in that the feature set is extremely limited.  However, I find that it lacks language fluency, and reads more like an API or library.  I tried to add fluency by using method chaining rather than functions that take in input; however, I find that there are few cases where more than one or two transformations are needed for a curve in a single graph.  Therefore, there is objectively very little fluency.  The bulk of the customization also comes from the graph.  Calling methods on the graph does not even require method chaining, giving the language even less fluency.

I am particularly pleased with the usefulness of my language.  In my evaluation of watching introductory economics lectures on YouTube, I find that the DSL is quick and efficient enough to use in the midst of real, ongoing lectures.  The lack of quantitative specification needed is extremely helpful for several lectures that simply show relationships between certain curves.  Furthermore, I find that when precise numbers are needed, my `Schedule()` class handles it well.  `Schedule()` takes in a list of tuples representing points to be plotted, and this single class covers most of the quantitative cases needed. 

What could certainly be improved is the ability to annotate the graphs.  In economics, you often want to highlight certain points and write notes specifically about them, or trace the axes intersections of the points.  I did make an effort to implement, by adding the `trace_point()`, `mark_point()`, and `annotate_point()` methods; however, this is inherently easier when done on pen and paper.  Drawing allows for more types of annotations, and there were times when I watched videos where lecturers used tens of unique annotations on their graphs that I hadn't supported.  There are infinitely many ways to draw arrows or annotate a graph, and supporting all of these completely simply isn't practical or possible. 

To evaluate my DSL, I watched introductory economics lectures available online.  First, this shaped my stance very early on what features were essential to build.  Through spending several hours watching lectures, I found commonly used transformations that helped me decide on a feature set.  Furthermore, it allowed me to grasp the process and chronology of actions when creating graphs.  It lead me to separate out the graph component and require that `plot()` be a method of `Graph()`. When creating graphs, lecturers always define the axes scales and labels first, and only then move on to creating the curves.  Thus, this pushed me towards having the `Graph()` object hold all "graph" related information, such as axes scales and labels, and having the curves be plotted relative to this information.

I ran into trouble where I expected: dealing with a new language and an external library in Python and Matplotlib.  My biggest concern was balancing properly learning Python and Jupyter notebook's capabilities.  I found that I lacked the experience to know how best to tackle problems in Python, leading to extended periods of time on problems that should have been trivial.  I felt pressed for time and therefore did not go through any meaningful tutorials or spend time learning about the feature set available to build DSLs, which came back to hurt me.  The most frustrating part, however, was working with matplotlib.  I found the matplotlib documentation very frustrating to learn from.   I spent many hours on trying to implement features that ended up being one or two lines of code because it was often difficult to find the correct solution in matplotlib.  This severely limited the amount of time I could spend on implementing new features.  However, the bright side of this is that part of the motivation for my DSL is validated, since using a general purpose graphing library is quite a terrible experience for creating economics graphs!      

Furthermore, I know I didn't explore the full capabilities of Jupyter notebook.  I did not spend enough time exploring its capabilities, and I probably could have improved my DSL if I had spent more time seeing how I could use Jupyter to my advantage.

Finally, I ran into trouble in creating fluency in my DSL.  After watching many videos to get an idea of my syntax, I found that there really were not that many transformations done on a particular curve at a single time.  I quickly found that my language turned very API-like.  I struggled with adding fluency, wasting a lot of hours half-implementing syntaxes that I ended up not using, and refactoring my code several times.  As a result, I end up with a pretty sparse feature set.  While an external DSL would likely allow for more fluidity in the language, the inherently limited creativity and customization in the domain simply makes it difficult to build an elegant language.

Overall, I am quite pleased with the DSL from a user's perspective.  It is fast and efficient to use during a lecture, and eliminating as many quantitative requirements as possible reduces effort significantly.  However, I wish I could have spent more time on implementing features and improving my design instead of wrestling with matplotlib, python, and jupyter.  My achievements in this project provide a good starting point and foundation to build on top of to further pursue this idea.
 
    