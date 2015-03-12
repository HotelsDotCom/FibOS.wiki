[Overview](#overview) |
[Details](#details) |
[Examples](#examples)

# Overview
Once this widget is initialized, it will display vertical and horizontal rulers around the [`reference`](./UIBaseWidget#_optionsreference) element.

Click and drag from one of the rulers will append a new guideline that can be moved around the page. Dragging a guideline back to the ruler will remove it.

[Constructor](#constructor) |
[Params](#params) |
[Options](#options) |
[Properties](#properties) |
[Methods](#methods)

## Constructor
Extends [`UIBaseWidget`](./UIBaseWidget).
```javascript
function UIRulerWidget(ID, options)
```
## Params
`UIRulerWidget` does not have custom params. See [`UIBaseWidget`](./UIBaseWidget#params) for details.

## Options

| name | type | default | notes |
| --- | --- | --- | --- |
| [`guidelinesContainer`](#_optionsguidelinescontainer) | `String` | `'#ruler_guides'` | where guidelines will be appended |
| [`rulerStepMed`](#_optionsrulerstepmed) | `Number` | `5` | number of medium notches before max notch |
| [`rulerStepMin`](#_optionsrulerstepmin) | `Number` | `2` | number of minimum units before medium notch |
| [`rulerUnit`](#_optionsrulerunit) | `Number` | `5` | minimum unit interval (in pixel) |
| [`rulerWidth`](#_optionsrulerwidth) | `Number` | `20` | width of both rulers |
| [`showMousePos`](#_optionsshowmousepos) | `Boolean` | `true` | toggle display of mouse coordinates |
| [`showRulerH`](#_optionsshowrulerh) | `Boolean` | `true` | toggle display of horizontal ruler |
| [`showRulerV`](#_optionsshowrulerv) | `Boolean` | `true` | toggle display of vertical ruler |

## Properties
`UIRulerWidget` does not have custom properties. See [`UIBaseWidget`](./UIBaseWidget#properties) for details.

## Methods
`UIRulerWidget` does not have custom methods. See [`UIBaseWidget`](./UIBaseWidget#methods-public) for details.

---

# Details
[Params](#params-detailed) |
[Options](#options-detailed) |
[Properties](#properties-detailed) |
[Methods](#methods-detailed)

## Params detailed
`UIRulerWidget` does not have custom params. See [`UIBaseWidget`](./UIBaseWidget#params-detailed) for details.

## Options detailed

#### _options.guidelinesContainer
type `String`  
default value `'#ruler_guides'`

Selector for the guidelines container.

#### _options.rulerStepMed
type `Number`  
default value `5`

Number of medium notches before max notch.

#### _options.rulerStepMin
type `Number`  
default value `2`

Number of minimum units before medium notch.

#### _options.rulerUnit
type `Number`  
default value `5`

Minimum unit interval (in pixel).

#### _options.rulerWidth
type `Number`  
default value `20`

Width of both rulers (ie. width of the _vertical ruler_ and height of the _horizontal ruler_).

#### _options.showMousePos
type `Boolean`  
default value `true`

Whether to show _mouse coordinates_ element.

#### _options.showRulerH
type `Boolean`  
default value `true`

Whether to show the _horizontal_ ruler.

#### _options.showRulerV
type `Boolean`  
default value `true`

Whether to show the _vertical_ ruler.

## Properties detailed
`UIRulerWidget` does not have custom properties. See [`UIBaseWidget`](./UIBaseWidget#properties-detailed) for details.

## Methods detailed
`UIRulerWidget` does not have custom methods. See [`UIBaseWidget`](./UIBaseWidget#methods-detailed) for details.

---

# Examples
Instantiate a `UIRulerWidget` with custom options
```javascript
var myRuler = new UIRulerWidget('myRuler', {
    reference: '#myContainer',
    showMousePos: false,
    rulerWidth: 30,
    extension: {
        guideline: {background:'#33f'},
        ruler_label: {'font-family':'Open Sans', color:'#f00'}
    }
});
$('body').append(myRuler);
```
