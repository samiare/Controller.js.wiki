*Stops listening for input events from all controllers.*

The `Controller.unwatchAll()` method tells all connected gamepads to stop reporting button and analog stick events to the DOM. The controllers remain connected.


### Examples

```javascript
Controller.unwatchAll();

// button and analog stick events will not fire for any controllers
```
