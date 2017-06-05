## Assignment Statement `x:=t`
### WP()
P = WP(Q, st) represents the set of states, such that for all states in P, if we execute st, we end up in the state Q. <br />
Example:
```
Example
Here
```

### pre()
P = pre(Q, st) represents a set of states, such that there exist a state in P, such that if we execute st, we end up in Q.<br />
Example:
```
Example 
here
```
I have a suspiscion that wp() and pre() for the assignment statement x:=t is the same.

### SP()
Q :== SP(P; x:=t) is the set of all the states such that if we start from P we end up in some state in Q.

## Havoc Statement `havoc(x)`
### WP()
P = WP(Q, havoc(x)) represents a set of states, such that for all the for all st in P, all the translations end up in Q.
### pre()
P = pre(Q, havoc(x)) represents a set of states, such that for all the states st in P, there exists atleast one transition that ends up in Q. 
## Assume Statement `assume(Q)`
### WP()
### pre()


> Resources: <br />
> [Private Link](https://mail.google.com/mail/u/0/#inbox/15c32dc63a185bfc)  <br />
> [Private Link](https://mail.google.com/mail/u/0/#search/heizmann%40informatik.uni-freiburg.de/15a49805b4c76d46) <br />
> https://github.com/numairmansur/Error-Localization/wiki/Weakest-Precondition-operator-WP()
