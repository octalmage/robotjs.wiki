# Methods
* Keyboard
  * [setKeyboardDelay](https://github.com/octalmage/robotjs/wiki/Syntax#setkeyboarddelayms)
  * [keyTap](https://github.com/octalmage/robotjs/wiki/Syntax#keytapkey-modifier)
  * [keyToggle](https://github.com/octalmage/robotjs/wiki/Syntax#keytogglekey-down-modifier)
  * [typeString](https://github.com/octalmage/robotjs/wiki/Syntax#typestringstring)
  * [typeStringDelayed](https://github.com/octalmage/robotjs/wiki/Syntax#typestringdelayedstring-cpm)
* Mouse
  * [setMouseDelay](https://github.com/octalmage/robotjs/wiki/Syntax#setmousedelayms)
  * [moveMouse](https://github.com/octalmage/robotjs/wiki/Syntax#movemousex-y)
  * [moveMouseSmooth](https://github.com/octalmage/robotjs/wiki/Syntax#movemousesmoothx-y)
  * [mouseClick](https://github.com/octalmage/robotjs/wiki/Syntax#mouseclickbutton-double)
  * [mouseToggle](https://github.com/octalmage/robotjs/wiki/Syntax#mousetoggledown-button)
  * [getMousePos](https://github.com/octalmage/robotjs/wiki/Syntax#getmousepos)
  * [scrollMouse](https://github.com/octalmage/robotjs/wiki/Syntax#scrollmousemagnitude-direction)
* Screen
  * [getPixelColor](https://github.com/octalmage/robotjs/wiki/Syntax#getpixelcolorx-y)
  * [getScreenSize](https://github.com/octalmage/robotjs/wiki/Syntax#getscreensize)

----

# Keyboard

## `.setKeyboardDelay(ms)`

Sets the delay in milliseconds to sleep after a keyboard event. This is 10ms by default.

**Arguments**

* `ms` - Time to sleep in milliseconds. 

## `.keyTap(key, modifier)`

Press a single key. 

**Arguments**

* `key` - Accepts backspace, enter, up, down, left, right, escape, delete, home, end, pageup, pagedown, and a-z. 
* `modifier` (optional) - Accepts alt, command (win), control, and shift. 

## `.keyToggle(key, down, modifier)`

Hold down or release a key.

**Arguments**

* `key` - Accepts backspace, enter, up, down, left, right, escape, delete, home, end, pageup, pagedown, and a-z. 
* `down` - Accepts down or up.
* `modifier` (optional) - Accepts alt, command (win), control, and shift. 

## `.typeString(string)`

**Arguments**

* `string` - The string to send.

## `.typeStringDelayed(string, cpm)`

**Arguments**

* `string` - The string to send.
* `cpm` - Characters per minute.


# Mouse

## `.setMouseDelay(ms)`

Sets the delay in milliseconds to sleep after a mouse event. This is 10ms by default.

**Arguments**

* `ms` - Time to sleep in milliseconds. 

## `.moveMouse(x, y)`

Moves mouse to x, y instantly. 

**Arguments**
* `x`
* `y`

**Examples**

```JavaScript
var robot = require("robotjs");

//Move the mouse to 100, 100 on the screen. 
robot.moveMouse(100, 100);
```

## `.moveMouseSmooth(x, y)`

Moves mouse to x, y human like. 

**Arguments**
* `x`
* `y`

## `.mouseClick(button, double)`

Clicks the mouse. 

**Arguments**
* `button` (optional) - Accepts left, right, or middle. Defaults to left.
* `double` (optional) - Set to true to perform a double click. Defaults to false.

**Examples**

```JavaScript
var robot = require("robotjs");

robot.mouseClick();
```

## `.mouseToggle(down, button)`

Toggles mouse button. 

**Arguments**
* `down` (optional) - Accepts down or up. Defaults to down. 
* `button` (optional) - Accepts left, right, or middle. Defaults to left.

**Examples**

```JavaScript
var robot = require("robotjs");

robot.mouseToggle("down");

setTimeout(function()
{
    robot.mouseToggle("up");

}, 2000);
```

## `.getMousePos()`

Gets the mouse coordinates. 

**Return**

Returns an object with keys x and y. 

**Examples**

```JavaScript
var robot = require("robotjs");

var mouse = robot.getMousePos();
console.log("Mouse is at x:" + mouse.x + " y:" + mouse.y);
```

## `.scrollMouse(magnitude, direction)`

Scrolls the mouse either up or down.

**Arguments**
* `magnitude` - The amount to scroll. 
* `direction` - Accepts down or up. 

**Examples**

```JavaScript
var robot = require("robotjs");

robot.scrollMouse(50, "up");

setTimeout(function()
{
    robot.scrollMouse(50, "down");
}, 2000);
```

# Screen

## `.getPixelColor(x, y)`

Gets the pixel color at x, y. 

**Arguments**
* `x`
* `y`

**Return**

Returns the hex color code of the pixel at x, y. 

## `.getScreenSize()`

Gets the screen width and height.

**Return**

Returns an object with `.width` and `.height`.

