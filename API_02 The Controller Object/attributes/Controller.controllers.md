**Type:** `Object {index: Controller}`

A zero-indexed list of gamepads currently connected.

Indices are *not necessarily* consecutive, but do represent a gamepad's index when calling [[`Controller.getController()`|Controller.getController(]]) or getting a gamepads's [[`id`|id]].


### Example

```javascript
console.log(Controller.controllers);

>> Object {
>>     0: Controller,
>>     1: Controller,
>>     3: Controller
>> }
```

Gamepad indeces may be non-consecutive if a gamepad in the middle of the list is disconnected. New controllers will be added to the lowest available slot, so an index that was once undefined may become defined in the future.