### WP() operator with havoc.
Let Q be a predicate and x be a variable. <br />
`WP(Q, havoc)` is a set of states from which all the transitions end up in **Q**.<br />
`WP(-Q, havoc)` is a set of states from which all the transitions end up in **-Q**. <br />
`-WP(Q, havoc)` is a set of states from which there exists at least one transition that ends up in `-Q`<br />
`-WP(-Q,havoc)` is a set of states from which there exists at least one transition that ends up in `Q`.<br />
### WP() operator with assignment `x:=t`.
`WP(Q; x:=t)` is a set of all states, such that we end up in **Q** if we execute `x:=t`