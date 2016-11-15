Critique by: Ross Wollman

In Farhan's notebook entry this week, he mostly inquired about syntax,
so I will comment on that:

I agree with Dan's comment that JSON lacks fluidity and would not be an
ideal choice. The internal DSL syntax you've proposed looks clean, although
I have a few suggestions to make it more concise:

1. Don't require the user to call `show()` multiple times:

   ```python
   # current
   DemandCurve().show()
   SupplyCurve().show()

   # proposed alternative
   Demo.DemandCurve()
   Demo.SupplyCurve()

   # Demo is some object that internally represents one physical graph
   ```
   
   If you decide to leave the `.show()` calls, I think it will still read well,
   it simply requires more typing and seems redundant.

2. Eliminate string args if they are not needed

   ```python
   # current
   DemandCurve().shift("up").show()

   # proposed alternative
   Demo.DemandCurve().up()
   ```

   If the only options are up and down, I think using actual
   methods will make it easier to tell correct from incorrect
   code with analyzers.

3. Use method chaining

   ```python
   # proposed alternative
   Demo.DemandCurve().with.less_demand()
   ```

Nice work so far! I think the syntax overall is good, but
I would consider thinking about the names to use for the
methods. i.e. `shift("up")` is ambiguous: do you mean physically
shift the graph up, or do you mean shift the "concept" of the graph
up.

In the demo, I like that you include a `C` and `C'` graph to show
the actual shift.