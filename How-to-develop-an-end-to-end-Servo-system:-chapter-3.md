# Mapping an entity
Now, once the NLU has recognized our intent to transfer money, we should get all the different "fields", or entities. Let's add a node for the amount:

![](https://github.com/servo-ai/meetup-mania/blob/master/amount-node%20-%20Copy.gif)

We added an AskAndMap node, and set its prompt to a question about the amount. We also changed its title - it's always a good practice. Last, don't forget to save your work using the Save button or Ctrl-S.
You can also notice the red warning disappeared from the _How can I help_ you node.
Last, let's add a _**number **_entity to one of the child contexts of the Amount node, and map the value into a field called _**amount**_.
```"contexts": [
 {
   "entities": [
    {
      "contextFieldName": "amount",
      "entityName": "number",
      "expectedValue": "",
      "entityIndex": 0
    } 
   ]
 }
```
All this seems very simple, and it is: if a user says something like "I need to send some money", they will be asked, "What is the amount?". Once they enter the amount, the **_number_** will be extracted by the NLU and mapped to the _**context.amount**_ in Servo. Then, we can use it later in the game. Visually, the flow started from the root:

![](https://github.com/servo-ai/meetup-mania/blob/master/pasted%20image2.5.png)

And the assistant would ask:
_**"How can I help you?"**_
If the user answered:
_**"I'd like to transfer some money"**_
the NLU engine would output a _**TransferIntent **_and the flow would continue downstream to the context it identified - the leftmost child - and ask the next question, about the amount:

![](https://github.com/servo-ai/meetup-mania/blob/master/pasted%20image%208.png)

But what if the user doesn't enter an amount?
