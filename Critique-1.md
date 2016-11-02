Critique by: Ross Wollman

After our discussion in class on Monday (10/31/2016) and reviewing your
[[Project Plan|Project-Plan]] I get the sense that your greatest concern in
terms of possible obstacles for implementing your project is dealing with the
technical complexities of Jupyter Notebook. While I think it is reasonable that
any implementation stack will present obstacles, your willingness to "sacrifice
some of the design of the DSL in the short term, in order to implement a DSL
that actually functions in the notebook" deserves further prodding. I don't
intend to assert that altering your initial design goals to adapt to
implementation complexities is all bad&mdash;I'm certainly guilty of it with
other projects&mdash;but at this early stage in the project, I think it
would be worth your time to explore alternative options from Jupyter that would
allow you to more fully realize your initial design goals. Perhaps, after
considering it more, Jupyter will still be the most reasonable choice, but it's
worth thinking about, nonetheless.

In reconsidering the use of Jupyter, I pose the following questions:

+ How does Jupyter add to your DSL? Where does the difference lay between an
  IDE or running environment and langugae?
+ Is a realtime run environment necessary for designing a proof-of-concept DSL?
+ In your implementation idea for Jupyter, you plan to write a Python wrapper
  that is used in the notebooks due to a limited number of implemented Jupyter
  kernels: how much of the Python host language flavor will
  you be able to remove? Are you ok with users needing to know (a bit of) Python
  syntax? How will errors be presented to the user? Is it possible that they get a 
  scary Python stack trace?

I think you could still create an extensible and design-true implementation of
your project without dealing with Jupyter giving yourself more time for focus on
the DSL itself. At some later point&mdash;whether it's near the end
of the project or after the courses conclusion&mdash;you could add the
architecture to make your project work in Jupyter.

Without Jupyter I could imagine a setup in which you write a program as a text
file with some special markup that you then run a script on to compile to a
document with the embedded graphs. Perhaps it looks something like this:

```
If we randomly sample the area of leaves from a tree we might see a normal curve:

^^^
normal_curve
  centered at mu = 0
  with sd = 15
^^^ 

It should be noted that this distribution shows up nearly everywhere in nature
and is so valuable that I will talk about it for the rest of the year at least
once per class :)
``` 

This solution would allow you to use an external DSL like you had originally
planned and remove the dependency on Jupyter. I like the above syntax because
it reads like natural language and does not deal with Python. It has meaning
in both its raw form as well as an eventual interpreted and rendered form.

Another alternative to consider is writing a LaTeX based DSL for your graphing
DSL. For example, Professor Rett Bull wrote [a package for writing logic
proofs and symbols](http://www.cs.pomona.edu/~kim/CSC081S16/Auxiliary/logicsym.pdf)
more easily in LaTeX for the Computability and Logic courses.