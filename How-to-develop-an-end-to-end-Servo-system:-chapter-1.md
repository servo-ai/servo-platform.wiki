![](https://github.com/servo-ai/meetup-mania/blob/master/0-1.jpg)

AI projects can be viewed as a simple flow of a few Lego blocks. The picture above explains that pretty nicely: Unstructured content, usually in huge amounts of data, comes in from the left, and fed into AI classifiers. These pre-trained machine- or deep- learning models separate the wheat from the chaff and reduces the input to a few numerical or string output values. For example, megas of pixels and colors in an image are reduced to a label: this is a giraffe. Or a zebra. In audio, millions of wave frequencies produce a sentence through Speech To Text models. And in conversational AI, that sentence can be reduced further to a few strings representing the intent of the speaker and the entities in the sentences.
Once the input has been recognized we need to do things, and generate some meaningful output. For example, a car recognized too close should turn the wheel in the autonomous car. A request to buy a product would lead to database queries and RESTFul calls, and output a confirmation, or an out-of-stock notice, to the user.
This block, shown in the diagram as rule-based logic, is a part of any AI system. There's no change in sight to that: AI is statistical, fuzzy decision making science, and business actions must be concrete and well defined. It has usually been done by coding, thousands and thousands of lines of code - if its an industrial system - or a couple of scripts if its a small voice-bot.


# Behavior Trees
[Behavior Trees](https%3A%2F%2Fen.wikipedia.org%2Fwiki%2FBehavior_tree_%28artificial_intelligence%2C_robotics_and_control%29) form a visual programming paradigm that emerged in the gaming industry to create human-like behaviors in AI-driven characters. They form an excellent visual language with which a non-developer designer can create complex scripts. In fact, since they allow logic operations like AND and OR, loops and conditions, any program that can be created by code, can be created with BTs.
Servo is designed to do the needed orchestration of inputs and outputs for conversational AI systems. It's a "low-code" framework: you only need to code a little, and most of the tasks can be done in the visual editor.

To benefit most from this tutorial, it's best if you have experience working with NLU/NLP engines like LUIS, Wit.AI, Lex (the Alexa engine), Dialogflow. But even if you dont have such knowledge, it's ok, just don't be intimidated if I cover some subjects a bit in short. To learn about NLU and NLP engines, there are excellent resources all over - just google for 'Wit tutorial'. 

# Getting Started
Getting started with Servo is easy and covered in this Wiki article here. Once you clone this repo, run npm install and other steps by to the readme.txt instructions, every New Project would start you off with a small ready-made bot to get things going:
![Every New Project has a starting tree](https://github.com/servo-ai/meetup-mania/blob/master/Building%20context-aware%2C%20stateful%20context-aware%20chat%20bots%20using%20Servo_html_ec393ebbb768e6a7%20(1)%20-%20Copy.png)
You can notice here the green hexagons named 'chit-chat', 'cancel' and others. By the end of this article, you'll have a clear idea of what they are and how they work. But first, let's tackle the first challenges.

# Building the NLP Model
Let's make our task to build an banking assistant for money transfer. Had it been a web application, we would have a form with few fields, among which the amount and the transferee's (also called beneficiary) account are the most important. Let's use these here for this tutorial. When using NLP engines, we can still think of it as forms, with the fields now called entities (also slots, in Lex/Alexa). The NLP engines also output an intent, which can be view as the name of the form, that will guide the assistant to the area of that functionality, of the user's intent.
We should train the NLU engine with a few sentences, such as:
* "I want to send some money"
* "I'd like to send $200 "
* "Please transfer $220 to account #0212223988"

![Training Wit with sample bank transfer sentences](https://github.com/servo-ai/meetup-mania/blob/master/pasted%20image%200.png)

And for these, we need to tell the engine to output the following:
* a TransferIntent intent for such sentences
* A wit/number for the amount
* An accountNumberEntity for the beneficiary account

Let's do that on Wit.ai. Servo comes with a general Wit model which you can take from Servo Github here. Then, open your own Wit app and import it. I created what's called a "free-text" entity for the account numbers (# with 8 digits in this case: an account number can have non-number characters), and a "wit/number" entity for the amount. I found "composite entities" to work pretty well, too, although they need some training. In general, it's always better to experiment with different entity models. In our case, we might get two numbers in the same sentence (account number and amount) and we need a way to tell them apart, so its best if its two different entity names. But you can try other types: AI is still a very empirical science… 
We then trained it with a few sentences and let Wit build the bank-transfer model. For convenience, I added it to this repo, under convocode/nlp-models. Also the bank-bot tutorial bot is a part of the pre-loaded examples.

![](https://github.com/servo-ai/meetup-mania/blob/master/nlu-properties1%20-%20Copy.gif)