Controller layout maps are objects map raw Gamepad API buttons and axes to GamepadController button and analog stick names.

To create a your own map, you need to define, at the very least, an `id` and one or more `buttons` and/or `axes`, then you need to register the map to the Controller class.

**Example**

```javascript
var customMap = {
	id: 'My Custom Controller',
	buttons: {
		'FACE_1'           : 0,
		'FACE_2'           : 1,
		'DPAD_UP'          : 4,
		'DPAD_DOWN'        : 5,
		'DPAD_LEFT'        : 6,
		'DPAD_RIGHT'       : 7,
	},
	axes: {
		'LEFT_ANALOG_HOR'  : 0,
		'LEFT_ANALOG_VERT' : 1
	}
}

Controller.inputMaps.register(customMap);
```

# Fields


## `id` (required)

**Type:** `String`

The `id` field is used to assign a map to a controller. If a controller is connected that does not conform to the "Standard" layout, it's `id` will be checked against each registered map's `id` to find a match.

```javascript
var customMap = {
	id: 'My Custom Controller'
}

Controller.inputMaps.register(customMap);
```


## `name`

**Type:** `String`

A human-readable version of the controller's name.

```javascript
var customMap = {
	name: "My Custom Controller"
}

Controller.inputMaps.register(customMap);
```


## `description`

**Type:** `String`

A description of the controller.

```javascript
var customMap = {
	description: "This is my own custom controller."
}

Controller.inputMaps.register(customMap);
```


## `init`

**Type:** `Function`

If `init` is defined, it will be called when a controller using this map is discovered. An HTML Gamepad API `gamepad` object is passed to it.

```javascript
var customMap = {
	init: function(gamepad) {
		console.log('There are ' + gamepad.buttons.length + ' buttons.')
	}
}

Controller.inputMaps.register(customMap);
```


## `buttons`

**Type:** `Associative Array` of type (`String`: `Int`)

This array maps the buttons reported by the Gamepad API to GamepadController's named counterparts.

The most basic usage is just `{ 'BUTTON_NAME': index }`.

In the following example, we've plugged in a gamepad and found out that `navigator.getGamepads()[0].buttons[4]` corresponds to up on the dpad.

```javascript
var customMap = {
	buttons: {
		'DPAD_UP': 4
	}
}

Controller.inputMaps.register(customMap);
```


## `axes`

**Type:** `Associative Array` of type (`String`: `Int`)

This array maps the axes reported by the Gamepad API to GamepadController's named counterparts.

The Gamepad API separates the X and Y axes of each analog stick into separate inputs, but GamepadController combines them. The layout maps, however, do keep them separate, and add a suffix of `'_HOR'` or `'_VERT'`.

The most basic usage is just `{ 'LEFT_ANALOG_HOR': index }`.

In the following example, we've plugged in a gamepad and found out that `navigator.getGamepads()[0].axes[3]` and `.axes[4]` corresponds to X and Y on the right analog stick.

```javascript
var customMap = {
	axes: {
		'RIGHT_ANALOG_HOR'  : 3,
		'RIGHT_ANALOG_VERT' : 4
	}
}

Controller.inputMaps.register(customMap);
```


# Advanced Mapping

Unfortunately, sometimes mapping `buttons` and `axes` will be more difficult than pairing a name with an index.

A gamepad might report what we call a button in its list of axes, and because of this might report negative values of it's `value` property (a [[button|Input Objects#buttons]]'s value may only be between `0` and `1`, whereas [[axis|Input Objects#analog-sticks]] values are between `-1` and `1`).

To account for these situations, the `index` may be swapped for an `Associative Array` of values.

```javascript
var customMap = {
	axes: {
		'LEFT_SHOULDER_BOTTOM'  : {
			index: 2,
			inputMin: -1,
			type: 'buttons'
		}
	}
}

Controller.inputMaps.register(customMap);
```

## `index` (required)

**Type:** `Int`

The index of the `navigator.getGamepads()` axis or button being mapped.


## `type`

**Type:** `String`

The type of input the axis or button should be reported as. Used to remap an axis to a button or vice versa.


## `inputMin`

**Type:** `Int`

The minimum value the Gamepad API will report for this input.


## `inputMax`

**Type:** `Int`

The maximum value the Gamepad API will report for this input.


# Custom Input Methods

In rare cases, you may need to supply your own function for determining the value of an input, rather than rely on GamepadController to do the work for you. In this case you may also need to store some data to keep track of.


## `data`

**Type:** `Associative Array`

Any valid set of key/value pairs.


## `method`

**Type:** `Function`

`method(value, previous, data)`