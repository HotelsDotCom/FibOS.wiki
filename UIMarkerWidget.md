## UIMarkerWidget
Extends [`UIBaseWidget`](./UIBaseWidget).
```javascript
function UIMarkerWidget(ID, options)
```
#### Params

| name | type | notes |
|---|---|---|
| `ID` | `String` | main container's ID attribute |
| `options` | `Object` | custom option object |

#### Options

| name | type | default | notes |
| --- | --- | --- | --- |
| `checkUseMarker` | `Function` | `null` | if this function returns false the marker won't be applied |
| `checkUseFont` | `Function` | `null` | if this function returns false the fontinfo won't be applied |
| `markerClass` | `String` | `'fiboMarker'` | common highlight element class |
| `fontClass` | `String` | `'fiboFontInfo'` | common fontinfo element class |
| `markerData` | `String` | `'markerHL'` | data name for marker elements |
| `fontData` | `String` | `'markerFI'` | data name for fontinfo elements |
| `excluded` | `String` | `''` | selector excluded from marker functionality |
| `taglist` | `Object` | `{}` | list of tags on which to apply the marker |

#### Properties

`UIMarkerWidget` does not have custom properties.

#### Methods

| name | returns | notes |
| --- | --- | --- |
| `toggleListener(toggle)` | `void` |  |
| `addMarkerToElement(DOMelement)` | `Boolean` |  |
| `markEvent(event)` | `Boolean` |  |
| `unmarkEvent(event)` | `Boolean` |  |

