# Project description

## Motivation
EconGraph helps students in economics courses take notes more easily. EconGraph is a DSL that allows students to easily create images of economics graphs in their notes.  

Currently, students' experience of taking notes in economics classes is less than ideal. Note-taking is
done by hand, with both written words and graphs being taken note of, which is
done simultaneously with listening to lectures. This doesn't sound like a
terrible experience; however, I believe it can be vastly improved.  Much of the
frustration is rooted in the fact that lecture slides often contain major points
or leading questions of a lecture, but don't elaborate on these points or answer these questions. Rather, the
answers or explanations are given verbally. It goes without saying that 
assessments revolve around the answers to the major questions and therefore the
things _said_ in class. As a result, it's often important to be able to 
transcribe the things Professors say in class for several minutes at a time. 

Transcribing is much easier on a computer.  Typing removes the pain point of 
illegible handwriting when trying to keep up with the Professor's lecture, and
is simply faster.  However, using a computer doesn't allow for easy switching 
between typing and creating graphs. In fact, creating graphs in general is
difficult on a computer.  

Thus, if I could help, I would allow students to type notes to transcribe things
said in class, but also easily create graphs in the same place.  This means that
by typing some commands, we could create any graph that a student would come 
across in their economics classes.  Of course, some would be easier to create
than others (simple supply-demand graphs, production possibilities curves, etc.),
but ideally all types of economics graphs would be possible to generate. 

A DSL is appropriate for our users because of several reasons.  Most importantly,
I believe that it's appropriate because note-taking involves language. Thus, if 
we want to improve note-taking, we should do it with a language.  We
need to create some way of creating graphs without interfering too much with
the flow of taking notes in a human language, so a language versus an app 
makes a lot of sense in this case.  Ideally, our language would be very similar to the language the notes are being taken in to minimize disruption of the regular note-taking process.  

Furthermore, since we want to improve note taking by moving it from hand-written
to on a computer, it requires some sort of programming language. However, since
the problem we're trying to solve, easily creating graphs in the same place you
take notes, is a very specific domain, we should require as little overhead as
possible for users to learn the language.  Thus, a DSL makes more sense than a 
general programming language for our users.  A DSL also makes more sense than
general graphing libraries that may be available in different languages because
it'll be much more focused on a specific domain and therefore should be very
easy to learn to create the graphs required in the domain, in addition to being 
able to be run in a text editor or note-taking app of some sort.

## Language domain
The domain that this language addresses is note taking in economics courses, or note taking for economics in general.  This domain is useful because it is how students record material said in economics class, which usually consists of both words and graphs.  The people that I hope will be most helped by this is students taking courses in economics. 

I have not been able to find a DSL for this domain, so there are no other DSLs that I know of that address note taking in economics.  Currently, the way to create these graphs on a computer would be to use a more general graphing library.  For example, [matplotlib](http://matplotlib.org/) is one that we would use if we were using python and wanted to create graphs.  While this existing solution _can_ help with our domain, we don't want to burden students with being familiar with a general purpose language.  Additionally, we want to make it exceptionally easy to create graphs for economics specifically.  For example, creating a standard productions possibility curve, a common curve in introductory economics classes, should be done with a single function call without requiring any parameters or thought.  However, we do want to allow transformations to the graphs.  I definitely will look at the syntax and structure of existing graphing libraries, as they likely have some good design elements that I could use to help make decisions on how to design my DSL to accommodate transformations.  

## Language design
The design of this language can be described as heavily geared towards ease of use to create standard economics graphs, but also providing the ability to produce transformations on standard graphs to create a wider variety of graphs. 

A program in my language will call a series of functions that represent elements of graphs. These can be specific curves, axes labels, line intersections, and more.  These functions will in some way accept parameters that will represent transformations to graphs.  

When a program runs, these functions will be evaluated, and the intermediate representation will be generated, which will be some code valid for an existing, general graphing library.  This will then be run and an image for the specified graph will be created.

There is some risk of errors in this language.  Syntax errors will likely be limited to calling functions that don't exist. There is risk of semantic errors where users generate graphs that they weren't expecting.  In terms of syntax errors, we will communicate this using the console of the note taking app that the DSL runs in.  For semantic errors, we will only be able to communicate the error when the image is generated.  We can design the language to be very clearly named for the function calls so users rarely generate graphs they don't expect.  However, this will be more difficult for transformations, which will need to be more quantitative.  It will be interesting to explore if there are ways to generate transformations using less quantitative language, and with language that is easier to quickly understand.