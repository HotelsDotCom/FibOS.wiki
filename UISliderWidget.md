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
| `callback` | `Function` | `null` | callback on slider value change |
| `initialValue` | `Number` | `100` | initial value (between min and max values) |
| `maxValue` | `Number` | `100` | maximum value accepted |
| `minValue` | `Number` | `0` | minimum value accepted |
| `stepValue` | `Number` | `1` | step value for handler dragging |

#### Properties

| name | type | notes |
| --- | --- | --- |
| `mousezero` | `Number` |  |
| `sliding` | `Boolean` |  |

#### Methods

| name | returns | notes |
| --- | --- | --- |
| `getSliderPerc()` | `Number` | retrieve the slider percentage value |
| `getSliderVal()` | `Number` | retrieve the slider numeric value |
| `setSliderPerc(percentage)` | `void` | sets the slider value from given `percentage` |
| `setSliderVal(value)` | `void` | sets the slider value from given `value` |
