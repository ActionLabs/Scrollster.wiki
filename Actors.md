There are two types of actors available in Scrollster. 

The general layout of an actor looks like this:
```javascript
'Slide Two': { // (String) Name to give the actor. Must be unique.
    type: 'html', // (String) Type of actor.
    content: 'SCROLL ANIMATION COMPONENT?', // (String) Content for the actor, this value will be different depending on the type of actor.
    size: ['100%', '100%'], // (Array of two integers or strings) Size of the actor on the stage
    position: ['50%', '50%'], // (Array of two integers or strings) The initial position of the actor relative to the stage.
    zPosition: 100, // (Optional, Integer) Actors position on the z axis
    classes: ['z2'], // (Optional array of strings) Class names to apply to the actor  
    properties: { // (Optional) Collection of CSS values to apply inline for the actor.
        backfaceVisibility: 'visible',
        fontSize: '6.5em',
        textAlign: 'center'
    }
}
```