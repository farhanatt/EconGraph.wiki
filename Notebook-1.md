# Design notebook entry

## Last week's critique

Ross's critique last week had me think more about the environment my DSL would run in.  I had decided on using Jupyter notebook as the note-taking app my DSL would run in and implementing my DSL in Python, since this is the default language that Jupyter notebook supports.  However, as Ross mentioned, my biggest concern is dealing with working in the context of Jupyter notebook and the technicalities of working with it. 

There were several questions Ross posed, that I'd thought about and answered for myself: 
- _How does Jupyter add to your DSL? Where does the difference lay between an IDE or running environment and language?_

The reason why I thought a notebook app necessary for this DSL is that having an instant or rapid feedback loop for users to see whether they've created the graph they intended is very important.  Jupyter notebook can run code and produce the image in line with a simple keyboard shortcut and have the graphs instantly appear.  Having an external DSL that can be compiled and run with some terminal command which only then creates the graph seems an inefficient process in the context of note-taking.  

Running the DSL in Jupyter or some notebook app was actually an idea to reduce the amount of systems work needed to be done.  While an external DSL would be nice and could probably generate the graphs successfully through the same libraries we'd use in the internal DSL like `matplotlib`, how would I then get it to appear in line with all my text notes in a text-editor?  Having Jupyter handle all this allows me to think more about the language design aspect than the systems aspect of this project. Ross makes a good suggestion in asking me to reconsider my willingness to "sacrifice some of the design of the DSL in the short term, in order to implement a DSL that actually functions in the notebook".  I think, though, that the choice of using an application like Jupyter that can generate images quickly is a core part of the language's design.  Despite it not being what we'd call syntax or vocabulary, without it, I believe that the value add of the language is diminished significantly.  Thus, I don't think that having it work as an external DSL in a text editor is the best option.  Creating a DSL in LaTeX and having it run in something like LaTeX studio (thanks to Jeb for introducing this to me two classes ago) is an option, but it seems that LaTeX studio isn't easily extensible and I don't have any experience with LaTeX, so this isn't ideal, and I quite prefer the Python internal DSL running in Jupyter since it is more obvious how it'd work and the user workflow is very nice.   

- _Is a realtime run environment necessary for designing a proof-of-concept DSL?_

As mentioned above, a realtime run environment is very important for this DSL.  Because the motivation and purpose is to create a DSL that easily integrates into notes, and a large part of the user experience is speed and ease of use, having a realtime run environment is a massive part of the language's design.

- _In your implementation idea for Jupyter, you plan to write a Python wrapper that is used in the notebooks due to a limited number of implemented Jupyter kernels: how much of the Python host language flavor will you be able to remove? Are you ok with users needing to know (a bit of) Python syntax? How will errors be presented to the user? Is it possible that they get a scary Python stack trace?_

With Jupyter, the only thing that'd need to be done is importing the python library that contains our DSL. With this one-line import statement, the language would be accessible.  Since the code cells in Jupyter work as REPLs, there would not need to be any knowledge of how to write python code.  The user wouldn't even need to know that we're using Python for the DSL other than when they choose the notebook kernel.  The only worry I currently have is the fact that we'd need to call the library.  For example, I wouldn't really want the user to have to write EconGraph.SupplyCurve() or something of the sort, since calling the library is, firstly, python host language flavor, and secondly, would take up time that could be avoided.  If there's some syntactic sugar or way to indicate that the following code block refers to the DSL's library, it would make it much nicer.  Furthermore, having the library call gone would allow me as the implementor to potentially create more fluidity in the language and nicer syntax in general.

Ross' critique was very useful.  He correctly pinpointed my main current issue as figuring out the runtime environment and how the language would be implemented (mainly internal vs external).  While I was quite set on a Python internal DSL running in Jupyter notebook, this made me think twice and consider again _why_ I'd decided on that initially.  Being able to write down my thoughts made me question my decision less, and made me decide that this path using Python and Jupyter is the one I want to take.

## Description

**TODO:** Fill in this part with information about your work this week:
important design decisions, changes to previous decisions, open questions,
exciting milestones, preliminary results, etc. Feel free to include images
(e.g., a sketch of the design or a screenshot of a running program), links to
code, and any other resources that you think will help clearly convey your
design process.

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

**What questions do you have for your critique partners? How can they best help
you?**

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**
