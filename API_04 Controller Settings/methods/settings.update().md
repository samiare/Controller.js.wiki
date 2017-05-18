*Changes the value of one or more settings.*


# Arguments

## `.update(setting, value)`

Argument | Type | Description
:------- | :--: | :----------
`setting` | `String` | The [[setting|List of Settings]] to be updated.
`value` | *varies*[[<sup>1</sup>|#notes]] | New value of setting.

### Examples

```javascript
// Global
Controller.globalSettings.update('useAnalogAsDpad', 'both');
```

```javascript
// Per-controller
Controller.getController(0).settings.update('useAnalogAsDpad', 'left');
```


## `.update(settingList)`

Argument | Type | Description
:------- | :--: | :----------
`settingList` | `Object` | A list of `setting`/`value`[[<sup>1</sup>|#notes]] pairs to be updated.

### Examples

```javascript
// Global
Controller.globalSettings.update({
    useAnalogAsDpad: 'both',
    analogStickDpadThreshold: 0.9
});
```

```javascript
// Per-controller
Controller.getController(0).settings.update({
    useAnalogAsDpad: 'left',
    analogStickDpadThreshold: 0.3
});
```

###### Notes:
<sup>1</sup> If the setting you're updating takes an array of key/value pairs, you can choose to only pass a subset of those keys.

```javascript
….update('analogStickDeadzones', {min: 0.2, max: 1});
….update('analogStickDeadzones', {min: 0.2});
```