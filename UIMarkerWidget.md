- [Constructor](#constructor)
- [Params](#params)
- [Options](#options)
- [Properties](#properties)
- [Methods](#methods)
- [Example](#example)

## Constructor
Extends [`UIBaseWidget`](./UIBaseWidget).
```javascript
function UIMarkerWidget(ID, options)
```
## Params

| name | type | notes |
|---|---|---|
| `ID` | `String` | main container's ID attribute |
| `options` | `Object` | custom option object |

## Options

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

## Properties

`UIMarkerWidget` does not have custom properties.

## Methods

#### addMarkerToElement
Adds the `highlight` and `font-info` elements around the given DOM element, depending on what `_options.checkUseMarker` and `_options.checkUseFont` return.
```javascript
function addMarkerToElement(element)
```
params
- `element` `{DOMElement}` : the DOM element to be analyzed

returns `{Boolean}`

#### markEvent
Bound to `click` event on every tag of `_options.taglist`. It will call `addMarkerToElement(event.target)`.
```javascript
function markEvent(event)
```
params
- `event` `{Event}` :

returns `{Boolean}`

#### toggleListener
Depending on `toggle` parameter, it will activate/deactivate the `event.preventDefaults()` calls when a tag from `_options.taglist` is clicked.
```javascript
function toggleListener(toggle)
```
params
- `toggle` `{Boolean}` :

returns `void`

#### unmarkEvent
Bound to `click` event on both `highlight` and `font-info` elements. It will remove the clicked marker element.
```javascript
function unmarkEvent(event)
```
params
- `event` `{Event}` :

returns `{Boolean}`

## Example

```javascript
var myMarker = new UIMarkerWidget('body', {
    checkUseMarker: function(){return false;},
    excluded: '.error,.info,#outsideScope',
    taglist: {select:false, dfn:true, dt:true, small:true, big:true}
});

// show the marker infos on #insideScope element
myMarker.addMarkerToElement(document.getElementByID('insideScope'));
```