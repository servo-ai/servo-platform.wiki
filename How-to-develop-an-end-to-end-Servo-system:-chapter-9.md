# Connecting to a messenger client
Until now, we have used the internal simulator and debugger as our messaging client. Let's connect our small assistant to a real Facebook messenger. There is one big important change on the root properties of our tree, and that is to change the channel name from the default channel "chatsim" to "facebook":
```
"channels":"facebook"
```

On the Facebook side, these are the main high-level steps that one needs to take:
1. Open a Facebook page under your Facebook account
1. Create a new Facebook app in the Facebook developer center
1. Add a messenger functionality to your app
1. Subscribe the app to listen to events in the page
1. Set the assistant callback address as the webhook to post to. Servo always publish its bot with the format of
``` 
<URI>/entry/<channel id>/<assistant name>
```

So for a bank-bot assistant, running on www.mydomain.com, the address would be:

https://<www.mydomain.com>/entry/fb/bank-bot

You should set it in the page subscription section of the Facebook app, at the developer's portal. You need to select at least messages, messaging_postbacks, and to match the verify token with the validation token you set in the bot's root properties:

![](https://github.com/servo-ai/meetup-mania/blob/master/facebook.png)

By the way, https://serveo.net is a great tunneling system (another alternative is ngrok), if you are developing your assistants, like me, on localhost.

On the assistant root properties, set the same verify token and re-publish it:
```
"facebook": {
    "validationToken": "mytoken123",
    "accessToken": "<token here>"
  },
```
The access token should be set too, taken from Facebook's messenger area:

![](https://github.com/servo-ai/meetup-mania/blob/master/facebook-access-token.png)

Last, select a page to subscribe your webhook to the page events:

![](https://github.com/servo-ai/meetup-mania/blob/master/facebook-subscribe.png)

and… once you connect all these ends, you should have, at last, a full, orchestrated, end-to-end conversational AI system!

# Connecting Backends
Real life connections vary, but luckily, most of them these days are done by using RESTFul API. For these, check out the [documentation](https://servo-ai.github.io/servo-platform/) on RetrieveJSONAction and PostAction. Once data is retrieved, or a response is received, it is set into a [memory field ](https://github.com/servo-ai/servo-platform/Fwiki/Building-context-aware%2C-stateful-chatbots-using-Servo%23hierarchical-memory)(context/global/volatile). You probably would want to query it. This is done using ArrayQueryAction, which implements an in-memory Mongo-like query language. For direct MongoDB queries, use the MongoQuery action.
