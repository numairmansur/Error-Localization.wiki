![image](https://cloud.githubusercontent.com/assets/4897599/26146951/3a51e906-3af2-11e7-9ae8-a09754ac368f.png)

I think we potentially need an update in our definition of relevancy. We say that an assignment statement is relevant if the trace was not restrictive before.<br />
The assignment statement is relevant if there exists some assume statement at position j>i in pi' such that pi'[j] is restrictive for pi' and the error precondition but pi[j] is not restrictive for pi and the error precondition.  