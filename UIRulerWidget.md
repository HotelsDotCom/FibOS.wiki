## UIRulerWidget
Extends [`UIBaseWidget`](./UIBaseWidget).
```javascript
function UIRulerWidget(ID, options)
```
#### Params

| name | type | notes |
|---|---|---|
| `ID` | `String` | main container's ID attribute |
| `options` | `Object` | custom option object |

#### Options

| name | type | default | notes |
| --- | --- | --- | --- |
| `guidelinesContainer` | `String` | `'#ruler_guides'` | where guidelines will be appended |
| `showMousePos` | `Boolean` | `true` | toggle display of mouse coordinates |
| `showRulerV` | `Boolean` | `true` | toggle display of vertical ruler |
| `showRulerH` | `Boolean` | `true` | toggle display of horizontal ruler |
| `rulerWidth` | `Number` | `20` | width of both rulers |
| `rulerUnit` | `Number` | `5` | minimum unit interval (in pixel) |
| `rulerStepMin` | `Number` | `2` | number of minimum units before medium tick |
| `rulerStepMed` | `Number` | `5` | number of medium tick before max tick |

#### Properties

`UIRulerWidget` does not have custom properties.

#### Methods

`UIRulerWidget` does not have custom methods.
