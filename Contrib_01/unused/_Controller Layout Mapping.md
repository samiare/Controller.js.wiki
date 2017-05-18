The Gamepad API identifies buttons and axes by their position in an array. To make recognizing inputs more human-friendly, GamepadController gives each button and analog stick a name.

The GamepadController base library includes one mapping, the [[Standard Mapping|Controller Layout Mapping#standard-mapping]], which conforms to the [[W3C's "Standard Gamepad"|https://w3c.github.io/gamepad/#remapping]] recommendation. Other's can be found in the `gamepad.mappings.js` file.

→ [[Creating a custom layout map|Custom Layout Maps]]


# Standard Mapping

Button Name | W3C "Standard Gamepad"
:---------- | :---------------------
`FACE_1` | `button[0]`
`FACE_2` | `button[1]`
`FACE_3` | `button[2]`
`FACE_4` | `button[3]`
`LEFT_SHOULDER` | `button[4]`
`RIGHT_SHOULDER` | `button[5]`
`LEFT_SHOULDER_BOTTOM` | `button[6]`
`RIGHT_SHOULDER_BOTTOM` | `button[7]`
`SELECT` | `button[8]`
`START` | `button[9]`
`LEFT_ANALOG_STICK` | `button[10]`
`RIGHT_ANALOG_STICK` | `button[11]`
`DPAD_UP` | `button[12]`
`DPAD_DOWN` | `button[13]`
`DPAD_LEFT` | `button[14]`
`DPAD_RIGHT` | `button[15]`
`CENTER` | `button[16]`

Analog Stick Name | W3C "Standard Gamepad"
:---------------- | :---------------------
`LEFT_ANALOG` | `axes[0]` and `axes[1]`
`RIGHT_ANALOG` | `axes[2]` and `axes[3]`
