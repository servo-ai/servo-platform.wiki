[Building context-aware, stateful chatbots using Servo]{.c19}

[]{.c0}

[Us developers are super proficient at developing applications: mobile,
desktop or web applications. These apps usually follow the same flow:
user fills a form (or clicks a button), the application calculates a new
data to show, and an updated screen is shown. With the years,
architectures and design patterns have evolved to support this type of
application development.. To name a few, one can mention dependency
injection, micro-services, aspect-based-programming, MVC (Model View
Controller), and others.]{.c0}

[]{.c0}

[However, these does not work well for chat bots or voice assistants,
which don't have one form to fill or specific buttons to click. The user
can say anything, sometimes unrelated to the current question. A sales
bot might ask the user for the size of the shoes she was looking for,
and the user would respond by asking the bot if they have boots instead.
A car voice assistant might be in a midst of a conversation about
finding a restaurant nearby, while the user tells it to call his friend
that lives in the area. The friend is not picking up, and the bot is
expected to return to the same point it left off.]{.c0}

[]{.c0}

[Of course, one could confine the conversation, but that would obviously
hurt the user experience. Or, one could try to provide ad-hoc logical
solutions - but that might result in complex, large and hard-to-maintain
code base making it hard to maintain.]{.c0}

[]{.c0}

[At its heart, this is a state management problem. Servo is one of the
few frameworks that can solve that. It's doing so by utilizing Behavior
Trees, which is a programming paradigm developed in a software industry
that has been developing bots for years now - the gaming industry.]{.c0}

[]{.c0}

[In this tutorial we will explain how to start a simple bot with Servo.
I assume here that you are a developer familiar with Github, NodeJS, and
importantly, you know how to use NLU and NLP engines (with intent,
entities etc). If you don't, there are excellent resources all over the
Internet - just search for 'Wit tutorial' or 'LUIS tutorial']{.c0}

[]{.c0}

[Getting Started]{.c11} {#h.dhckt9m1dmxq .c34}
=======================

Servo is an open source framework and as such, you can fork it at
[[Github](https://www.google.com/url?q=https://github.com/servo-ai/servo-platform.git&sa=D&ust=1547744355547000){.c30}]{.c26} and
follow the readme to install and [npm start]{.c6 .c12}. It should run
the behavior tree editor and the Servo server on your local machine,
each on its own terminal. Then, open localhost:8000 in your browser and
you'll get a sign-in screen. Passed that, Select [Projects]{.c6}, And
open your very own [New Project]{.c6}[:]{.c0}

[]{.c0}

[![](images/image1.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 624.00px; height: 305.33px;"}

[]{.c0}

This tree represents a bot that deals with a nice set of issues and can
serve as a simple tutorial for the framework. Click on
[Debugger]{.c6} and then on the Run [▶️]{.c8}[ button, and you will be
asked for your age. Let's enter a few numbers and see what
happens:]{.c0}

1.  [If an old age is put in (say, 55), the bot will respond by quoting
    your age, and sending you to vote]{.c0}
2.  [If a number smaller than 18 is entered, the response would be that
    you are too young]{.c0}
3.  [At 32, the bot will give you a geeky remark about your age]{.c0}

[]{.c0}

[But: what if we enter something completely different?]{.c0}

4.  [If you go with something like "who are you?", you'll get an answer.
    Then, you'll be directed back to the age question]{.c0}
5.  [For responses that are not understood, the bot will give you a help
    message before asking the question again]{.c0}

[]{.c0}

[]{.c0}

[How does it work?]{.c27}

[]{.c0}

Let's start by looking on the central node "Age?". Select it and click
on the [Properties]{.c6} tab. You'll see that the Type of the node is
[AskAndMap]{.c6}, it has a unique GUID and a title. Click on the
properties
[![](images/image2.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 23.24px; height: 22.50px;"}[ icon
and inside the JSON shown you'll see a few interesting items:]{.c0}

[First, the prompt member:]{.c0}

[]{#t.0322ca2cc30bfa4d73f162efa1a28f031510f21a}[]{#t.0}

+-----------------------------------------------------------------------+
| [\"prompt\"]{.c4}[: \[\                                               |
|    ]{.c3}[\"What\'s your age?\"]{.c4}[,\                              |
|    ]{.c3}[\"How old are you?\"]{.c4}[\                                |
|  \]]{.c3}                                                             |
+-----------------------------------------------------------------------+

Holds the questions the bot asks the user. If [cyclePrompts ]{.c6}member
is [true]{.c6 .c12}[ ]{.c12}[it will cycle through them, otherwise it
will reach the end and keep with the last one.]{.c0}

[]{.c0}

Second, the [contexts ]{.c6}[array is used for selecting the right
child. Once a user responds to the prompt, the response is sent to an
NLU engine (Servo comes with a default model, configured in the root
properties). The NLU engine extracts intents and entities from the
sentence. These are then matched against the contexts, and the best
match is selected.]{.c0}

[So, if the user responded with a number (eg 22, fifteen etc.), the
first context is going to be selected, because it is a number entity
which is expected here:]{.c0}

[]{#t.cd527d95569c4f24383a13991c65691f711f7e04}[]{#t.1}

+-----------------------------------------------------------------------+
| [\"contexts\"]{.c10 .c6}[: \[\                                        |
|    {\                                                                 |
|      ]{.c6 .c17}[\"entities\"]{.c10 .c6}[: \[\                        |
|        {\                                                             |
|          ]{.c17 .c6}[\"contextFieldName\"]{.c6 .c10}[: ]{.c17         |
| .c6}[\"age\"]{.c10 .c6}[,\                                            |
|          ]{.c17 .c6}[\"entityName\"]{.c10 .c6}[: ]{.c17               |
| .c6}[\"number\"]{.c10 .c6}[,\                                         |
|          ]{.c17 .c6}[\"entityIndex\"]{.c10 .c6}[: ]{.c17 .c6}[0]{.c6  |
| .c24}[\                                                               |
|        }\                                                             |
|      \]\                                                              |
|    },]{.c17 .c6}                                                      |
+-----------------------------------------------------------------------+

[]{.c0}

[Then, the flow continues downwards for the rest of the conversation.
We'll delve into that in a minute.]{.c0}

[]{.c0}

[If the user responded with something which the NLU didn\'t understand,
the third context is selected:]{.c0}

[]{.c0}

  [ ]{.c6 .c28}

[]{#t.238a80568dc04a209ee482ff36a55353b2af4f0f}[]{#t.2}

+-----------------------------------------------------------------------+
| [      ]{.c3}[\"helper\"]{.c4}[: ]{.c3}[true]{.c32}[,\                |
|      ]{.c3}[\"default\"]{.c4}[: ]{.c3}[true]{.c32}                    |
+-----------------------------------------------------------------------+

There are some minute differences between [default ]{.c6}and
[helper]{.c6}[, but on that, some other time.]{.c0}

[]{.c0}

If, on the other hand, the user says something that the NLU recognizes,
but it\'s contextually different (eg "who are you?"), the bot then
selects a context to continue on, based on the [intentId]{.c6}. As one
can see, some of the contexts are selected with one of several
[intentId]{.c6}['s.]{.c0}

[ ]{.c0}

[]{.c0}

[Behavior]{.c27} [Trees]{.c11}

[]{.c11}

Servo didn't invent too much proprietary programming methodologies, but
rather chose to rely on industry standards as much as possible. One of
the most successful paradigms, especially in gaming AI, has been
Behavior Trees (BTs). Most gaming engines, such as Unity or Unreal, come
with a BT editor, and they are very useful to construct rule-based
behaviors.Servo is built on top of the super-well-crafted Behavior3
editor, written in Javascript  by Renato de Pontes Pereira.

[A word about AI is in place here. While deep learning receives a lot of
hype (and rightfully so) it seems that for many real world applications
rules are still needed, at least as an orchestration framework. While AI
does wonders at classifying big data streams, the outcome needs to evoke
some action, and that is best dealt with by rule-based logic, that
connect these classifiers to input/output channels. In that sense, Servo
combines the best of both of these paradigms.]{.c0}

[]{.c0}

One could read more about [[Behavior
Trees](https://www.google.com/url?q=https://en.wikipedia.org/wiki/Behavior_tree_(artificial_intelligence,_robotics_and_control)&sa=D&ust=1547744355559000){.c30}]{.c26}[,
but here I'm going to teach you quickly just the important stuff. Let's
a look on the left hand side of the tree, which is reached through the
leftmost child upon entry of a number:\
]{.c0}

[![](images/image3.png)]{style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 425.00px; height: 256.00px;"}

[]{.c0}

Behavior Trees has a main loop, executing the current node a few times a
second. A node execution could return one of three results:
[Success]{.c6}, [Failure]{.c6} or [Currently Running.]{.c6}[ If a node
has any children, it executes its children and then, based on the
execution result, returns its own execution result. ]{.c0}

[A node that has children is called a Composite node, and these have
only two main types. Let's follow the execution path here and understand
them.]{.c0}

The [?]{.c6} node is called a [Priority ]{.c6}node, and acts like an OR
selector. It tries to execute its children from left to right. If one of
the children returns [Success]{.c6}[, it stops trying and returns a
success, too. That's why it's called "priority",  because this gives a
priority to the left-most children.]{.c0}

If no child succeeded, then the Priority doesn't succeed either, and
returns a [Failure]{.c6}[. ]{.c0}

[]{.c0}

Here, the execution then continues downwards to the →[ ]{.c6}node,
called a [Sequence. ]{.c6}The Sequence is like an AND: it executes its
children from left to right, expecting all of them to succeed. If one of
the children fails, the whole Sequence fails, and returns
[Failure]{.c6}[.]{.c0}

[]{.c0}

So, the execution continues on down, to the [age ]{.c12}\>= 18 node.
This is a [Condition,]{.c6} that compares the [age ]{.c12}to
[18]{.c12}[ (we'll talk in a minute on how this comparison is made).
]{.c0}

If the Condition succeeds, the execution continues to the ['time to
vote']{.c12} node. This is an [Action]{.c6}, and as the name implies,
it's where all the action happens. Select it, and you'll see that it\'s
a [GeneralMessage]{.c6} action, that outputs a "you can vote" sentence
to the user. We then continue to the [green
]{.c8}['good-bye']{.c12} hexagon. This is a[ sub-tree]{.c6}[!
Double-click it and you'll go into it.]{.c0}

[]{.c0}

[What if the age is less than 18? You might want to take a look above
before continuing reading and work it out by yourself.]{.c0}

[]{.c0}

If the [age ]{.c12}\< 18, the [Condition ]{.c6}fails, causing the →
[Sequence]{.c6} to fail, and the [Priority ]{.c6}then goes to the next
child: [too young. ]{.c12 .c21}

[]{.c0}

[Easy enough, isn't it? ]{.c0}

[]{.c0}

[]{.c0}

[Hierarchical Memory]{.c11}

\
Now let's look into the details of [Condition]{.c6}s and [Action]{.c6}s,
and talk about memories. Select the [age\>=18 ]{.c12}[condition and open
its properties:]{.c0}

[]{#t.a31edbc4c3e907afeeee3e0bd1095621de87e7f1}[]{#t.3}

+-----------------------------------------------------------------------+
| [                ]{.c5}[\"left\"]{.c2}[:                              |
| ]{.c5}[\"context.age\"]{.c2}[,\                                       |
|                ]{.c5}[\"operator\"]{.c2}[: ]{.c5}[\"\>\"]{.c2}[,\     |
|                ]{.c5}[\"right\"]{.c2}[: ]{.c5}[\"18\"]{.c2}           |
+-----------------------------------------------------------------------+

What happens here? Actually you can read a short help section in the
[Description ]{.c6}field of the node. It reads ["Compare fields across
global,context, volatile and message memories. left and right operands
should have a dot notation with the object name. Eg:
message.chat\_message, context.amount etc. Operator could be any logical
operator like ===, \<, \<==, !==, ==\> etc. "]{.c21 .c12}

[]{.c0}

Indeed, this is a simple [[relational
operator](https://www.google.com/url?q=https://docs.microsoft.com/en-us/cpp/cpp/relational-operators-equal-and-equal?view%3Dvs-2017&sa=D&ust=1547744355567000){.c30}]{.c26},
returning [true ]{.c12}or [false ]{.c12}for [Success]{.c6} or
[Failure]{.c6}. So far so good. But where did the
[context.age]{.c12}[ expression come from?]{.c0}

[]{.c0}

Well, remember the [contexts]{.c6 .c12} array in the
"[age?"]{.c12}[ node? That's where it is coming from. Turns out that
once a context is selected, all the entities and intents are "mapped"
into the fields the context defined. We had, for that context:]{.c0}

[]{#t.389b5901af3b4ab28b5055e58bae1b53ce87553f}[]{#t.4}

+-----------------------------------------------------------------------+
| [\"contextFieldName\"]{.c2}[: ]{.c5}[\"age\"]{.c2}[,\                 |
|      ]{.c5}[\"entityName\"]{.c2}[: ]{.c5}[\"number\"]{.c2}[,\         |
|      ]{.c5}[\"entityIndex\"]{.c2}[: ]{.c5}[0]{.c6 .c14}               |
+-----------------------------------------------------------------------+

This defines what happened: the NLU recognized a 'number' entity. The
system then created an [age ]{.c12}field in the [context. ]{.c12}Once
there, [that field is available to all of the context
descendents]{.c12}[. This is really important, not in and by itself, but
because of a question it brings in: what if there's another context. In
other words, what if another question is to follow the age question?
]{.c0}

Luckily the way it works is known to anyone who knows anything about
object-oriented programming, and especially Javascript inheritance. If
another question follows a parent question, then a new, child context
will be created. If nodes then refer to some [context.fiel]{.c12}[d it
is searched upwards, until it finds a field that matches the name or
until it reaches the root of the tree. ]{.c0}

This is pretty powerful, because once the bot understood the age of your
user, and even if it continued to talk about new topics, you could still
refer to [context.age ]{.c12}and the framework will fetch the most
recent talked-about age. By the way, why the fancy name "Hierarchical
Memory"? Well, this is probably [[how our brain identifies
entities](https://www.google.com/url?q=https://en.wikipedia.org/wiki/Hierarchical_temporal_memory&sa=D&ust=1547744355572000){.c30}]{.c26}[.
]{.c0}

[]{.c0}

[Other types of memory include:]{.c0}

-   [Global]{.c6}[: whole conversation global memory]{.c0}
-   [Message]{.c6}[: the latest message arrived from the user]{.c0}
-   [Volatile]{.c6}[: memory that is never serialized into the database.
    This is good for in-memory complex objects.]{.c0}
-   [Local]{.c6}[: per-node memory]{.c0}
-   And also, n undocumented [Fsm ]{.c6}[memory, where one can access
    properties of the conversation process, as defined at the root of
    the main behavior tree.]{.c0}

[]{.c0}

With these comes also an important [Action ]{.c6}type, called
[SetFieldAction. ]{.c6}[If you need to set a field at one of those
memory areas, that's the place.]{.c0}

[]{.c0}

[Delivering the Message]{.c11}

The last piece still missing in the flow is the message that goes back
to the user. How does one goes to construct it? For that you could take
a look at the ["time to vote!"
]{.c12}[GeneralMessage]{.c6}[ properties:]{.c0}

[]{#t.b71f6f03f43407032d08e424b24e1cb1b5a3c9fb}[]{#t.5}

+-----------------------------------------------------------------------+
| [\"prompt\"]{.c2}[: \[\                                               |
|                    ]{.c5}[\"Congrats! at \<%=context.age%\> you can   |
| vote\"]{.c2}[,\                                                       |
|                    ]{.c5}[\"At \<%=context.age%\> you are old and     |
| wise, you can vote!\"]{.c2}[\                                         |
|                \],]{.c5}                                              |
+-----------------------------------------------------------------------+

I'm sure you've noticed the \<%= %\> notation. This is a well known
technique for web development called "templating". The \<%=  tells the
framework to evaluate the expression against an object containing all
memory areas, so we could also use \<%=global.fieldName%\> and others.
Interestingly, we are not limited to expressions, but could use code,
too. For example, adding [\<% if (context.age\>=100) { %\> you are one
of our eldest voters \<%}%\> or \<% if (context.age\>=100) print 'you
are one of our eldest voters' %\>  ]{.c12}[would print that sentence for
those with age\>=100.]{.c0}

[]{.c0}

[Templating is available for many actions and node types. Look at the
description to see if the node asks specifically for a 'dot notation'.
If it doesn't, then you can use templating instead.]{.c0}

[]{.c0}

[Debugging]{.c27}

[As you probably saw, Servo comes equipped with a built-in debugger.
Assuming you are a developer, it's pretty straight-forward. You can set
a breakpoint (leaf only at the time of writing), run, step, and view the
different memory areas discussed above. ]{.c0}

[]{.c0}

[Two important remarks:]{.c0}

-   The breakpoints are reached "post-tick", which means, [after
    ]{.c12}[the execution of the node]{.c0}
-   [If you change things in the tree, just remember to publish!
    Although Servo gives you a warning, it's easy to forget]{.c0}

[]{.c0}

[]{.c0}

[Into the Deep]{.c11}

[]{.c0}

[Servo is a large framework that brings many more features that can
accelerate development for bots, automation and flow-oriented systems.
Among its other features:]{.c0}

[]{.c0}

-   [Alexa, Facebook, Web and other custom clients]{.c0}
-   [Database interface]{.c0}
-   [RESTful services]{.c0}
-   [Context switching]{.c0}
-   [Backtracking: change of mind]{.c0}
-   [Automated dialog testing]{.c0}
-   [Data-driven image rendering]{.c0}
-   [Custom nodes and drivers]{.c0}
-   [Sub-process and sub trees]{.c0}

[]{.c0}

[]{.c0}

[Some of these are covered in the documentation that comes with Servo
and some, as they say, are there for the brave explorer. Enjoy!]{.c0}

[]{.c0}
