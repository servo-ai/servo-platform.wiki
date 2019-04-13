# Building Helpers
AskAndMap nodes support another type of a context child, called a Helper. This context is selected when the user answered something that couldn’t be mapped to any other context. Let’s add one into our What’s the amount AskAndMap:

```
"contexts":[  
   {  
      "entities":[  
         {  
            "contextFieldName":"amount",
            "entityName":"number",
            "expectedValue":"",
            "entityIndex":0
         }
      ]
   },
   {  
      "helper":true
   }
]
```
Let’s now add a right-most child with a message help. Something like:

![](https://github.com/servo-ai/meetup-mania/blob/master/amount-helper-node%20-%20Copy.gif)

Of course, there can be only one helper context child for the AskAndMap.

One could imagine an example of the flow:

User: _**“I’d like to transfer some money”**_

Assistant: _**“What is the amount?”**_

User: _**“You think I’d know. But I’m not sure”**_

Assistant: _**“Please provide the amount to transfer”**_

That looks simple: obviously, the assistant didn’t understand the _“You think I’d know. But I’m not sure”_ and went on with the helper message _“Please provide the amount to transfer_”.

But in fact, if you’ll run the bot, you will get a surprising sentence after that last line:

User: _**“You think I’d know. But I’m not sure”**_

Assistant:_** “Please provide the amount to transfer”**_

Assistant: _**“How can I help you?”**_

What happened here? Where did the_** “How can I help you?” **_come from?

Here’s the flow. The helper node said its line and returned SUCCESS to its parent, the AskAndMap. This, in turn, returned SUCCESS too, and so on, until the root was reached. At which point, the whole tree was restarted, and we get the initial _**"How can I help you?”**_ question.

So, to avoid that, we need to put a loop before the AskAndMap, so that it won’t return until it really succeeded. That is done with something called a decorator.

