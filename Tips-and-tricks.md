# Using passThru

passThru basically says: don't consume me. When an AskAndMap detects an intent to go down a child context, it usually consumes the message (also called 'target'). If, on that context, passThru is true, the target won't be consumed, and will wait for future AskAndMaps to deal with it.

This could be useful for 2 cases:
## A sub tree to handle multiple intents
A context could be selected based on several intents. For example, if WhoAreYou/HowAreYou/Hello intents, flow can go the a chit chat tree where an appropriate response would be selected based on the *specific* intent. In such a case, passThru is needed on the upper tree context, so the child tree could use the target to select the context
## First time sequence
Many times a different sequence is needed for the first time. This is done by having a MemSequence as the root node. If one of the sequence nodes is an AskAndMap, and we want to allow ANY message to continue and processed by the main tree, we could use a combination of passThru, helper, and a Succeeder:
![](https://i.ibb.co/YcgPbw0/askandmapwithpassthur.png)
on the right child:
```
{
  "debug-log": "",
  "runningTimeoutSec": 600,
  "maxRetriesNumber": 5,
  "onError": 4,
  "view": {
    "en": {
      "responseType": "QuickReplies",
      "text": "",
      "quick_replies": [
        {
          "title": "I have a question",
          "payload": {
            "intentId": "PositiveIntent"
          }
        },
        {
          "title": "Register my product",
          "payload": {
            "intentId": "RegisterIntent"
          }
        }
      ]
    }
  },
  "prompt": [],
  "cyclePrompts": true,
  "imageHTML": false,
  "imageDataArrayName": "",
  "clearOnClose": false,
  "replayActionOnReturnFromContextSwitch": true,
  "HTML": false,
  "newContext": true,
  "contexts": [
    {
      "intentId": "PositiveIntent"
    },
    {
      "helper": false,
      "passThru": false,
      "intentId": [
        "RegisterIntent"
      ]
    },
    {
      "helper": true,
      "passThru": true
    }
  ]
}
```