# Context and sub-trees
Almost all of the structural designs architects use to build manageable large systems can be divided into one of two categories:
* Reuse
* Modularize

If Servo is to stand as the infrastructure of large AI systems, it must provide some mechanism for allowing developers to achieve these goals. And that's where sub-trees come into play.
We mentioned before the green hexagons:

![](https://github.com/servo-ai/meetup-mania/blob/master/pasted%20image%206.png)

This is a sub-tree. **Double-click **it, and you'll enter a new tree, with that name. To create a new sub-tree, hover over the Trees on the left pane and select **New:**

![](https://github.com/servo-ai/meetup-mania/blob/master/pasted%20image%207.png)

A tree with a unique GUID name would appear. Change its name to something meaningful, and build it using any node from the left pane. Once built, you can drag, drop and connect it at any point in any other tree (including itself, by the way, but be very careful about that). Since sub-trees can have many leaf nodes, you can connect them only as leaves, too.
What happened when the user asked the assistant "Who are you"?

First, the NLU, already trained for such questions, returned a _WhoAreYouIntent_. Then context search was activated. If the conversation was somewhere down in the middle of a transfer conversation, the search went upwards, trying to find a context with WhoAreYouIntent. This context is found: it sits on the 4th context, in the How can I help you node. The flow then was redirected there, meaning, that route was made the active route. The flow here continued downstream into the chit-chat subtree, answered the question, returned up with a SUCCESS and the routing was returned to its previous context, the transfer one.

Here we learned something actually very important. _**The conversation flows down, but context is searched up.**_ Never forget that:

![](https://github.com/servo-ai/meetup-mania/blob/master/pasted%20image%209.png)

