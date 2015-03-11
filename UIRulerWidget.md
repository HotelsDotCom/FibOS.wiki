- [Constructor](#constructor)
- [Params](#params)
- [Options](#options)
- [Properties](#properties)
- [Methods](#methods)
- [Example](#example)

## Constructor
Extends [`UIBaseWidget`](./UIBaseWidget).
```javascript
function UIRulerWidget(ID, options)
```
## Params

| name | type | notes |
|---|---|---|
| `ID` | `String` | main container's ID attribute |
| `options` | `Object` | custom option object |

## Options

| name | type | default | notes |
| --- | --- | --- | --- |
| `guidelinesContainer` | `String` | `'#ruler_guides'` | where guidelines will be appended |
| `rulerStepMed` | `Number` | `5` | number of medium tick before max tick |
| `rulerStepMin` | `Number` | `2` | number of minimum units before medium tick |
| `rulerUnit` | `Number` | `5` | minimum unit interval (in pixel) |
| `rulerWidth` | `Number` | `20` | width of both rulers |
| `showMousePos` | `Boolean` | `true` | toggle display of mouse coordinates |
| `showRulerH` | `Boolean` | `true` | toggle display of horizontal ruler |
| `showRulerV` | `Boolean` | `true` | toggle display of vertical ruler |

## Properties

`UIRulerWidget` does not have custom properties.

## Methods

`UIRulerWidget` does not have custom methods.

## Example
```javascript
var myRuler = new UIRulerWidget('#myElement', {
    showMousePos: false,
    rulerWidth: 30,
    extension: {
        guideline: {background:'#33f'},
        ruler_label: {'font-family':'Open Sans', color:'#f00'}
    }
});
```