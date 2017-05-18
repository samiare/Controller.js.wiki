*Gets a gamepad by it's index.*

**Returns:** A [[`Controller`|Controller Instances]] instance.

The `Controller.getController()` method takes an index and returns a reference to the gamepad at that index. If no gamepad is found at the index, it returns `undefined`.

# Arguments

## `Controller.getController(index)`
Argument | Type | Description
:------- | :--: | :----------
`index` | `Int` | A controller index.


### Example

```javascript
Controller.getController(0);

>> Controller {…}
```
