# Start The Bank Assistant
Now it's time to return to Servo. We should construct a small tree with a question for each entity/intent.
As we discussed in the [getting started](https://github.com/servo-ai/servo-platform/wiki/Building-context-aware,-stateful-chatbots-using-Servo) tutorial, the basic rules of Servo behavior-trees is as follows
The main loop of the tree is executing the root continuously
* Each node executes its children
* An AskAndMap node (the "Age" node in the diagram above) outputs a question to the user and waits for an answer
* Once an answer comes in, the flow is routed to the appropriate child according to the intent and entities that the NLU engine gave it

Let's first change the main, topmost question from "Age?" into "What would you like to do?". Also, let's delete the first (that is, left-most) child and its nodes, as we are not going to use them anymore:

![](https://github.com/servo-ai/meetup-mania/blob/master/amount-node%20-%20Copy.gif)