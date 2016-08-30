*Gets list of each setting and it's value.*

**Returns:** An object containing all settings and their values.

### Example

```javascript
// Global
Controller.globalSettings.list();

>> Object {
>>     setting: value,
>>     setting: value,
>>     …
>>     setting: value
>> }
```

```javascript
// Per-controller
Controller.getController(0).settings.list();

>> Object {
>>     setting: value,
>>     setting: value,
>>     …
>>     setting: value
>> }
```
