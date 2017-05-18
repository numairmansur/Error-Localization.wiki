[Link to the paper](http://cs.nyu.edu/wies/publ/error_invariants.pdf) <br />
An error invariant for a position in an error trace is a formula over program variables that over approximates the reachable states at the given position while only capturing states that will still produce the error, if the execution of the trace is continued from that location. <br />
In the paper, the authors construct the error invariants from craig interpolation. <br />
The input to the algorithm is the error trace, the initial states and the expected output states(the assertion that is violated). <br />
An invariant for a given position in a trace is a formula satisfied by all states reaching
that position in an execution of the trace. An error invariant is an invariant for a position
in an error trace that only captures states that will still produce the error, if execution of
the trace is continued from that position. <br />
We observe that **inductive error invariants**, which are those error invariants that hold for consecutive positions in an error trace, _characterize statements in the trace that are irrelevant for the error_.<br />
A statement that is enclosed by an inductive error invariant can thus be replaced by any other statement that preserves the invariant, without changing the nature of the error. Hence, inductive error invariants
can be used to compute slices of error traces that contain only relevant statements and information about reachable states that helps to explain the cause of an error. Moreover, error invariants characterize the relevant variables whose values should be tracked along the execution of the error trace.<br />
**To compute inductive error invariants**, the authors build on the idea of _extended trace formulas_ to obtain an unsatisfiable formula from an error trace. Then, we compute craig interpolants for each position in the trace from the proof of unsatisfiability of this formula. <br />
An error invariant is kind of like an abstraction of the error sub-trace, as in, it describes the states that are reachable after executing the statements before it. An error invariant is an abstract representation of the **reason** of why the execution will fail if it is continued from that position. 
