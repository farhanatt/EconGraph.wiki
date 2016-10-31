# Project plan

## Language evaluation
I know that my language has achieved its goal when it is seamless and useful to use my DSL while in an economics course.  This can be further defined as when economics students can use my DSL in class and feel that it is superior to taking notes by hand. 

Something that I can do to incrementally test whether it has reached its goal is to use the DSL in my economics class this semester.  I can also try to get some of my peers that are economics majors to do the same.  However, this will require a significant amount of the DSL to be implemented when testing occurs.

To ensure language implementation is of high quality, we can use unit tests to ensure essential behaviors are always working.  Furthermore, it could be useful to get code reviews from peers if it seems necessary.   

## Implementation plan
| Week  | Deliverable   |  
| ------|---------------| 
| 10/31 | Design plan, familiarize with Jupyter notebook, example programs in matplotlib | 
| 11/07 | Decision on what syntax will look like, what graphs/curves we want to support  | 
| 11/21 | Implement functionality for basic economics graphs | 
| 11/28 | Implement functionality to transform graphs      | 
| 12/05 | Feature: Ability for users to save graphs and call them with their own function calls      | 

*Goal for 11/07 critique:*
- Decide/be happy with decision on host language
- Create list of graphs to be supported in the language
- Have an idea of preliminary syntax or draft for tentative syntax

## Contingency plan
The biggest issue I foresee myself facing is wrestling with Jupyter notebook, the note taking app my DSL will run in.  Working in the context of the app will likely create some obstacles.  I expect that working in the context of Jupyter notebook (the notebook) will cause some implementation challenges.  For example, one challenge I've already encountered is that building an external DSL is very difficult because it would require implementing a language kernel for the notebook.  Because of this, I've changed my plan from building an external DSL to building an internal DSL.  To solve implementation challenges like this one, my plan is to essentially concede and accept the standard behavior of the notebook.  Rather than spending too much time wrestling with perfect implementation, I would sacrifice some of the design of the DSL in the short term, in order to implement a DSL that actually functions in the notebook. 

The other issue I can foresee is working with the graphing library.  Since my DSL is basically a wrapper around a general graphing library, I will be working with the library to generate the graphs that I want. I can imagine it being challenging to generate the exact graphs that I'd want. I'm willing to compromise on the appearance of the graphs as long as they are obvious what the graph shows.

Another big challenge that I'll face is working in the host language.  I have to consider several things when choosing the host language: kernel support in Jupyter notebook, existing graphing libraries, and ease of implementing DSLs.  Based on these considerations, there are three main options: Scala, Ruby, and Python.  Of these, Python and Ruby seem to be the most used in Jupyter notebook, and have examples of graphing libraries being used in notebooks.  In terms of implementing a DSL, Ruby and Scala are the best according to Professor Ben.  Given that, it would seem that Ruby would be an ideal host language.  However, I have never used Ruby.  I'm more familiar with Python, having written some programs in it before, so it seems that it will be the host language for my DSL.  The challenge here is going to be working in Python for a project as large as this, which I've not done before.  My plan for dealing with this is to try and implement some simple DSLs very quickly, and then just diving in to implementation of my DSL soon after.  As I run into implementation challenges, I'm sure that there will be resources online, and classmates or Professors to ask for help.  Reaching out to these help sources early enough will be key to overcoming this challenge.