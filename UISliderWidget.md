## UISliderWidget
Extends [`UIBaseWidget`](./UIBaseWidget).
```javascript
function UISliderWidget(ID, options)
```
**Params**

| name | type | notes |
|---|---|---|
| `ID` | `String` | main container's ID attribute |
| `options` | `Object` | custom option object |

**Properties**

| name | type | notes |
| --- | --- | --- |
| `sliding` | `Boolean` |  |
| `mousezero` | `Number` |  |

**Methods**

| name | returns | notes |
| --- | --- | --- |
| `setSliderVal(value)` | `void` | sets and outputs the slider value from given `value` |
| `setSliderPerc(percentage)` | `void` | sets and outputs the slider value from given `percentage` |
| `getSliderVal()` | `Number` | retrieve the slider numeric value |
| `getSliderPerc()` | `Number` | retrieve the slider percentage value |
