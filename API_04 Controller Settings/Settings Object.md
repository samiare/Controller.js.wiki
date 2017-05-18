The global `Controller()` object and each controller instance get an instance of `GC_Settings()` stored in their `globalSettings` and `settings` attributes, respectively.

Individual ettings can be accessed and updated directly as attributes of the `globalSettings` or `settings` attribute[[<sup>1</sup>|#notes]].

→ Read about the `[[available settings|List of Settings]]`.

### Example

```javascript
// Global

console.log(Controller.globalSettings.useAnalogAsDpad);
>> "none"

Controller.globalSettings.useAnalogAsDpad = "both";
console.log(Controller.globalSettings.useAnalogAsDpad);
>> "both"
```

```javascript
// Per-controller
var controller = Controller.getController(0);

console.log(controller.settings.useAnalogAsDpad);
>> "none"

controller.settings.useAnalogAsDpad = "left";
console.log(controller.settings.useAnalogAsDpad);
>> "left"
```

###### Notes:
<sup>1</sup> If the setting you're updating is an array of key/value pairs, you can update a subset of them directly.

```javascript
….analogStickDeadzones = {min: 0.2, max: 1};
….analogStickDeadzones.min = 0.2;
```