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


## Evaluation

