Closes #<n>

Intent: <the parent issue, Goal or decision (W-number) this serves, and how it moves it>
Decisions: <each choice this change made, with the decision or invariant it follows; or none>
Assumptions: <each thing it relies on that it did not check; or none>
Blast radius: <what it touches and who reads it: paths, consumers of anything deleted or renamed, runtime it changes (scheduled jobs, hooks, deployments)>
Tested: <the command run and its result, and why that kind of test is enough here; or none: <reason>>
Enforcement: <the test, lint rule, type, schema, hook or gate this change added to block the class; required when it closes a Bug, else none>
Review focus: <where a reviewer should look hardest>
Measure: <what> from <now> to <target> by <YYYY-MM-DD>: <command that reads it; `<now>` is read on real runs, required when it changes a job or a workflow>

Follow-ups are issues filed under the same parent and linked here; a pull request has no "next" line. Frictions and ideas are Signals, filed, not listed here.
