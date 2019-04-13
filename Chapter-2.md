# Start The Bank Assistant
Now it's time to return to Servo. We should construct a small tree with a question for each entity/intent.
As we discussed in the [getting started](https://github.com/servo-ai/servo-platform/wiki/Building-context-aware,-stateful-chatbots-using-Servo) tutorial, the basic rules of Servo behavior-trees is as follows
The main loop of the tree is executing the root continuously
* Each node executes its children
* An AskAndMap node (the "Age" node in the diagram above) outputs a question to the user and waits for an answer
* Once an answer comes in, the flow is routed to the appropriate child according to the intent and entities that the NLU engine gave it

Let's first change the main, topmost question from "Age?" into "What would you like to do?". Also, let's delete the first (that is, left-most) child and its nodes, as we are not going to use them anymore:

![](https://github.com/servo-ai/meetup-mania/blob/master/amount-node%20-%20Copy.gif)

Why are we seeing the red dashes around the node? Hover over it and you'll see the error:
Count of contexts number should be equal to the number of children
We will fix that in a minute.
Now let's build the transfer flow. We'll assume that once the user says "I'd like to wire money", we want to descend into the first, leftmost child. For that, we'll select the "How can I help you" node and go into its properties. There, change the first context to have an **intentId** of "TransferIntent":
![](https://github.com/servo-ai/meetup-mania/blob/master/pasted%20image%202.png)

This will cause any sentence that the Wit determines to have a TransferIntent, to be routed there.

