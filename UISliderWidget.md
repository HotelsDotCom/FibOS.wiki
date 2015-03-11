- [Constructor](#constructor)
- [Params](#params)
- [Options](#options)
- [Properties](#properties)
- [Methods](#methods)
- [Example](#example)

## Constructor
Extends [`UIBaseWidget`](./UIBaseWidget).
```javascript
function UISliderWidget(ID, options)
```
## Params

| name | type | notes |
|---|---|---|
| `ID` | `String` | main container's ID attribute |
| `options` | `Object` | custom option object |

## Options

| name | type | default | notes |
| --- | --- | --- | --- |
| `callback` | `Function` | `null` | callback on slider value change |
| `initialValue` | `Number` | `100` | initial value (between min and max values) |
| `maxValue` | `Number` | `100` | maximum value accepted |
| `minValue` | `Number` | `0` | minimum value accepted |
| `stepValue` | `Number` | `1` | step value for handler dragging |

## Properties

| name | type | notes |
| --- | --- | --- |
| `mousezero` | `Number` |  |
| `sliding` | `Boolean` |  |

## Methods

#### getSliderPerc
Retrieves the slider percentage value.
```javascript
function getSliderPerc()
```
returns `{Number}`

#### getSliderVal
Retrieves the slider numeric value.
```javascript
function getSliderVal()
```
returns `{Number}`

#### setSliderPerc
Sets the slider value from given `percentage`.
```javascript
function setSliderPerc(percentage)
```
params
- `percentage` `{Number}` :

returns `void`

#### setSliderVal
Sets the slider value from given `value`.
```javascript
function setSliderVal(value)
```
params
- `value` `{Number}` :

returns `void`

## Example
```javascript
var slider_a = new UISliderWidget('slider_a', {
    callback: function(perc,value){console.log('slider A - perc:%d, value:%d',perc,value);},
    minValue: 100,
    maxValue: 1000,
    stepValue: 50,
    initialValue: 250
});
var slider_b = new UISliderWidget('slider_b', {
    callback: function(perc,value){console.log('slider B - perc:%d, value:%d',perc,value);},
    minValue: 1,
    maxValue: 50,
    stepValue: 0.2,
    initialValue: 1
});

$('body').append(slider_a.$el);
$('body').append(slider_b.$el);
```