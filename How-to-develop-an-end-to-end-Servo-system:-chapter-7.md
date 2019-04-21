# The Context Flow
Servo ships with context-recognition data structures and algorithms that help it do all that. What happened here shows a bit of it. Let's take the last example. After the assistant asked:

_**"How can I help you?"**_

And the user answered:

_**I'd like to send money to account #87654321**_

The NLU engine output a _TransferIntent _and the flow continued downstream to the next question, about the amount:
![](https://github.com/servo-ai/meetup-mania/blob/master/pasted%20image%208.png)

But the NLU also returned an accountNumberEntity! So before descending, this entity is saved on the 'How can I help you' context. And, every AskAndMap defines its own context.

That's actually an important remark, so I'll repeat it:** every _AskAndMap_ defines its own context**.
At any point in the flow, when an entity is mentioned, Servo searches back (read: upwards) in the conversation to find it. If it hasn't, it would ask for it.

So after the amount is entered, once we continue to the account number node, Servo finds that the _accountNumberEntity_ was already mentioned, and uses it.

By the way, a process of similar characteristics happens also when we get to the last confirming _**GeneralMessage**_ node. Its prompt reads:

_**About to transfer <%=context.amount%> to account <%=context.accountNumber%>**_

To resolve that, Servo searches up the context tree to find the needed entities or context members.
Does this remind you of something? Folks familiar with JavaScript prototypical inheritance would see that it basically uses the same design. In Servo, we implemented that since we need more control over the variables. But it's always interesting to see how object-oriented concepts are actually applied to real life, natural conversations.
But what if the user asks something much more unrelated, like:

_**"How much money do I have in my account?"**_

Or more so

_**"Who are you, for heaven's sake??"**_

To which to bot responds:

_**"I'm an artificial intelligence assistant built by Servo Labs."**_

Whaaaaaaaaaat?? Where did this come from?