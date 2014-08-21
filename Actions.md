There are currently 7 actions available in Scrollster.

The general layout of an action is this:
```
{
    actor: 'Demo Actor', // (String) Which actor this action applies to
    start: 600, // (Positive Integer) How far along the scroll to start applying this action
    stop: 1000, // (Positive Integer) How far along the scroll to stop applying this action
    type: 'moveTo', // (String) The type of action. (moveTo makes the option move from where it is to the specified location)
    properties: {
        location: [720, 450], // (Array of 2 items that can be numbers or strings)The destination in pixels
        curve: 'easeOutBounce' // (String) A curve to apply (whether the item goes there directly or changes speed as it goes)
    }
},
```

### Position Action
Type: `'position'`
Available Properties:
  * ScaleX: (Integer) the distance along the x axis to move the actor for each tick of the scroll
  * ScaleY: (Integer) the distance along the y axis to move the actor for each tick of the scroll. ()