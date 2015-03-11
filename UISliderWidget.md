## UISliderWidget
Extends [`UIBaseWidget`](./UIBaseWidget).
```javascript
function UISliderWidget(ID, options)
```
#### Params

| name | type | notes |
|---|---|---|
| `ID` | `String` | main container's ID attribute |
| `options` | `Object` | custom option object |

#### Options

| name | type | default | notes |
| --- | --- | --- | --- |
| `minValue` | `Number` | `0` | minimum value accepted |
| `maxValue` | `Number` | `100` | maximum value accepted |
| `initialValue` | `Number` | `100` | initial value (between min and max values) |
| `stepValue` | `Number` | `1` | step value for handler dragging |
| `callback` | `Function` | `null` | callback on slider value change |

#### Properties

| name | type | notes |
| --- | --- | --- |
| `sliding` | `Boolean` |  |
| `mousezero` | `Number` |  |

#### Methods

| name | returns | notes |
| --- | --- | --- |
| `setSliderVal(value)` | `void` | sets the slider value from given `value` |
| `setSliderPerc(percentage)` | `void` | sets the slider value from given `percentage` |
| `getSliderVal()` | `Number` | retrieve the slider numeric value |
| `getSliderPerc()` | `Number` | retrieve the slider percentage value |
