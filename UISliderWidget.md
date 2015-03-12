[Overview](#overview) |
[Details](#details) |
[Examples](#examples)

# Overview
As its name suggests, this widget provide a usable slider element that can be customized with [`min`](#_optionsminvalue) and [`max`](#_optionsmaxvalue) values, a [`step`](#_optionsstepvalue) value used while dragging the handler and the [`callback`](#_optionscallback) to be triggered when the value changes.

This widget can be instantiated more than once. Each one will need to be appended to an existing DOM element in order to be used.

[Constructor](#constructor) |
[Params](#params) |
[Options](#options) |
[Properties](#properties) |
[Methods](#methods)

## Constructor
Extends [`UIBaseWidget`](./UIBaseWidget).
```javascript
function UISliderWidget(ID, options)
```
## Params
`UISliderWidget` does not have custom params. See [`UIBaseWidget`](./UIBaseWidget#params) for details.

## Options

| name | type | default | notes |
| --- | --- | --- | --- |
| [`callback`](#_optionscallback) | `Function` | `null` | callback on slider value change |
| [`initialValue`](#_optionsinitialvalue) | `Number` | `100` | initial value (between min and max values) |
| [`maxValue`](#_optionsmaxvalue) | `Number` | `100` | maximum value accepted |
| [`minValue`](#_optionsminvalue) | `Number` | `0` | minimum value accepted |
| [`stepValue`](#_optionsstepvalue) | `Number` | `1` | step value for handler dragging |

## Properties

| name | type | notes |
| --- | --- | --- |
| [`mousezero`](#mousezero) | `Number` |  |
| [`sliding`](#sliding) | `Boolean` |  |

## Methods

| name | returns | notes |
| --- | --- | --- |
| [`getSliderPerc()`](#getsliderperc) | `Number` | retrieves the slider percentage value |
| [`getSliderVal()`](#getsliderval) | `Number` | retrieves the slider numeric value |
| [`setSliderPerc(percentage)`](#setsliderperc) | `void` | sets the slider value from given `percentage` |
| [`setSliderVal(value)`](#setsliderval) | `void` | sets the slider value from given `value` |

---

# Details
[Params](#params-detailed) |
[Options](#options-detailed) |
[Properties](#properties-detailed) |
[Methods](#methods-detailed)

## Params detailed
`UISliderWidget` does not have custom params. See [`UIBaseWidget`](./UIBaseWidget#params-detailed) for details.

## Options detailed

#### _options.callback
type `Function`  
default value `null`

#### _options.initialValue
type `Number`  
default value `100`

#### _options.maxValue
type `Number`  
default value `100`

#### _options.minValue
type `Number`  
default value `0`

#### _options.stepValue
type `Number`  
default value `1`

## Properties detailed

#### mousezero
type `Number`

#### sliding
type `Boolean`

## Methods detailed

#### getSliderPerc
```javascript
function getSliderPerc()
```
Retrieves the slider percentage value.

returns `{Number}`

#### getSliderVal
```javascript
function getSliderVal()
```
Retrieves the slider numeric value.

returns `{Number}`

#### setSliderPerc
```javascript
function setSliderPerc(percentage)
```
Sets the slider value from given `percentage`.

params
- `percentage` `{Number}` : the percentage to be converted into value

returns `void`

#### setSliderVal
```javascript
function setSliderVal(value)
```
Sets the slider value from given `value`.

params
- `value` `{Number}` : the value to be set

returns `void`

---

# Examples
Create two `UISliderWidget` instances with different options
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