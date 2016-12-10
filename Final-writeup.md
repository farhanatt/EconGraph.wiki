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

The language revolves around the `Graph` object, which represents the "graph" elements, such as the axes and actual plot.  The `Graph` object is also responsible for plotting the curves.  The syntax provides an advantage for users over other general purpose graphing libraries because of the lack of quantitative specification required.  In economics, especially in introductory economics, of interest is the movement and trends of curves rather than specific numbers.  

The design of this language can be described as heavily geared towards ease of use to create standard economics graphs, but also providing the ability to produce transformations on standard graphs to create a wider variety of graphs.

A program in my language will call a series of functions that represent elements of graphs. These can be specific curves, axes labels, line intersections, and more. These functions will in some way accept parameters that will represent transformations to graphs.

When a program runs, these functions will be evaluated, and the intermediate representation will be generated, which will be some code valid for an existing, general graphing library. This will then be run and an image for the specified graph will be created.

There is some risk of errors in this language. Syntax errors will likely be limited to calling functions that don't exist. There is risk of semantic errors where users generate graphs that they weren't expecting. In terms of syntax errors, we will communicate this using the console of the note taking app that the DSL runs in. For semantic errors, we will only be able to communicate the error when the image is generated. We can design the language to be very clearly named for the function calls so users rarely generate graphs they don't expect. However, this will be more difficult for transformations, which will need to be more quantitative. It will be interesting to explore if there are ways to generate transformations using less quantitative language, and with language that is easier to quickly understand.
