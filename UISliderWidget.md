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
