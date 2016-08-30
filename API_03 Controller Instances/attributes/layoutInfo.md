**Type:** `Object`

Contains information about the gamepad's layout map.

This array may contain *any* or *none* of the following:

Name | Type | Description
:--- | :--: | :----------
`description` | `String` | The gamepad layout's description.
`name` | `String` | The human-readable name of the gamepad's layout.
`unknownLayout` | `Bool` | This is set to `true` if there was no known gamepad layout found for this controller. It is otherwise not present.


### Example

```javascript
var controller = Controller.getController(0);
console.log(controller.layoutInfo);

>> Object {
>>     layout: "Xbox One (Xbox 360 Controller Driver)",
>>     description: "A description of the controller input map."
>> }
```
