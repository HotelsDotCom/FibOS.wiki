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
| `checkUseFont` | `Function` | `null` | if this function returns false the fontinfo won't be applied |
| `checkUseMarker` | `Function` | `null` | if this function returns false the marker won't be applied |
| `excluded` | `String` | `''` | selector excluded from marker functionality |
| `fontClass` | `String` | `'fiboFontInfo'` | common fontinfo element class |
| `fontData` | `String` | `'markerFI'` | data name for fontinfo elements |
| `markerClass` | `String` | `'fiboMarker'` | common highlight element class |
| `markerData` | `String` | `'markerHL'` | data name for marker elements |
| `taglist` | `Object` | [see below](#taglist-default-value) | list of tags on which to apply the marker |

###### `taglist` default value:
```javascript
this._options.taglist = {
    p:true, span:true, strong:true, li:true,
    h1:true, h2:true, h3:true, h4:true, h5:true, h6:true,
    a:true, input:true, select:true, textfield:true, label:true
};
```

#### Properties

`UIMarkerWidget` does not have custom properties.

#### Methods

| name | returns | notes |
| --- | --- | --- |
| `addMarkerToElement(DOMelement)` | `Boolean` |  |
| `markEvent(event)` | `Boolean` |  |
| `toggleListener(toggle)` | `void` |  |
| `unmarkEvent(event)` | `Boolean` |  |
