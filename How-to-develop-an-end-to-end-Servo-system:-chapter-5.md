# Adding a repeat decorator
Behavior Trees implement loops using decorators, which are nodes that have one parent and one child. Depicted as a rhombus ⧫, we will use here the **_RepeatUntillSuccess_** decorator to loop the _**AskAndMap**_ until it is successfully completed. Receiving a help message would not complete it, so we need to return a FAILURE after the help message. We do that by sequencing a _**Failer**_ node right after the message. All in all, that’s the decoration we add to the_** AskAndMap**_ construct:
![](https://github.com/servo-ai/meetup-mania/blob/master/repeat-until-success1.gif)
Now it’s the time to add the next node that would map the beneficiary account number. Again, pretty straight-forward: as before, we add an an _**AskAndMap**_ with the question for the account number and a map from _accountNumberEntity_ to an _accountNumber_ member on the context. We set it as a child of a _**RepeatUntilSuccess **_decorator, and a helper child that explains what’s needed for this entity.

Then, we should add the actual business logic to do the transfer. This would probably mean several API calls with the entities collected. We would simulate this with a message: we are going to transfer $X to account #Y. For that, you need to drag in a _**GeneralMessage **_as the first child of the _accountNumberEntity_, and make its properties as follows:
```
“debug-log”:””,
 “runningTimeoutSec”:600,
 “maxRetriesNumber”:5,
 “replayActionOnReturnFromContextSwitch”:true,
 “view”:false,
 “prompt”:[ 
 “About to transfer <%=context.amount%> to account <%=context.accountNumber%>”
],
…
```

This is how the tree looks like now:
![](https://github.com/servo-ai/meetup-mania/blob/master/pasted%20image%204.png)

The tree comes with Servo. It’s files are under _server/convocode/anonymous/drafts/bank-bot_.