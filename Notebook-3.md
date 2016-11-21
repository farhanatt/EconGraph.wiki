# Design notebook entry

## Last week's critique

Ross' critique focused on syntax, which I highlighted as my main concern in last week's notebook entry.  

The first suggestion was to remove the need to call `.show()` multiple times.  This is something I definitely want to implement, with a syntax similar to what Ross suggests.  Having the ability to attach the curves to a single graph would be very nice; however, this is lower priority for now since other core features need to be completed, and it will require reading up more on matplotlib to figure out how to do this.   

Another suggestion in the critique was to remove string arguments if they aren't needed, and instead replace them with methods.  This is an idea I want to implement, as I agree that string arguments are unnecessary and the accepted arguments could be ambiguous.  However, the issue is finding the appropriate method names.  For example, Ross suggested instead of `shift("up")`, I could just have `.up()`.  However, `.up()` isn't very clear since it could refer to both the shift and slope of the curve.    

As for method chaining, I'm already allowing that in my current syntax, and I'm not too attracted to the idea of introducing methods such as `with` that don't provide much purpose other than making the DSL read more like natural language.

## Description

This week, I've been working on implementing more graphs and features to be supported.  I've started to realize that matplotlib is even more difficult to work with than I initially thought.  Creating a lot of the graphs that I want to is not always easy since there's some math involved and it isn't always clear how to express the math or equations that are needed.  Furthermore, my initial vision for the DSL was that every curve would have the same features or transformations available.  However, I quickly realized that each curve needs to behave differently since the transformations or adjustments to each curve is different.  So most of my time working on this project during the week has been spent on deciding what to support and implementing these for each curve.  

## Questions
I really need to implement more graphs and their transformations.  I've focused too much time on identifying issues with the current syntax design and perfecting them with a small number of graphs, so I need to spend time on actually implementing more graphs and curves.

How can I further improve my syntax from what you've seen?  One concern I have is better naming, but also how to make the language more fluid.  Yes, method chaining helps and makes sense, but I sometimes feel that I'm limited to chaining one or two methods together, which results in a DSL that feels more API-like.   

This week I spent about 4 hours outside of class working on the project.  I spent my time working on implementing more curves, specifically the production possibilities curve, and refactoring code to support improved syntax based on comments in previous critiques. 
