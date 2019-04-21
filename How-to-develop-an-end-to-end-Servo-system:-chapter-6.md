# Running and testing
Let’s test the bot and see what happens with various inputs. Click on the Debugger tab, then the play button ▶️. On the right hand the simulator will pop:
![](https://github.com/servo-ai/meetup-mania/blob/master/pasted%20image%205.png)
You can enter a sentence like:

_**I’d like to send money.**_

That would be answered, as expected, with

_**“What is the amount?”**_

And you can put in the amount, and continue.

But what if we say

_**I’d like to send 4141??**_

Test it, and you’ll see how the assistant nicely jumps over the amount question straight to the account number:

_**“What is the account number?”**_

Now, let’s make its life even harder:

_**I’d like to send money to account #87654321**_

Nicely enough, it asks only for the amount. Say you enter $3400, it would then skip the account number (since it knows it already) into the final confirmation sentence:

_**About to transfer 3400 to account #87654321.**_

How does it know to do all that magic?