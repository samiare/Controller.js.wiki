*Begin listening for input events.*

The `.watch()` method signals to a gamepad that it should begin reporting button and analog stick events to the DOM. `.watch()` is called automatically when a gamepad is connected.

### Examples

```javascript
var controller = Controller.getController(0);
controller.watch();

// button and analog stick events will begin firing for this controller
```
