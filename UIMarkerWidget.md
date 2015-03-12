- [Overview](#overview)
- [Details](#details)
- [Examples](#examples)

# Overview
Once this widget is initialized, it can catch all `click` events on specific tags (defined in [`taglist`](#_optionstaglist) option) and can display two kind of informations: `font-info` and `text-highlight`.
- The `font-info` element will display a graphic element as shorthand for `font-family`, `font-weight` and `font-size` css rules satisfied by the given tag selector.
- The `text-highlight` element will highlight the text boundaries concerning spacing issues: this results to a cyan blue semi-transparent rectangle above the clicked text whose height is just 2 pixels above and 2 pixels below the lowercase bounding box.

Jump to:
- [Constructor](#constructor)
- [Params](#params)
- [Options](#options)
- [Properties](#properties)
- [Methods](#methods)

## Constructor
Extends [`UIBaseWidget`](./UIBaseWidget).
```javascript
function UIMarkerWidget(ID, options)
```
## Params

`UIMarkerWidget` does not have custom params. See [`UIBaseWidget`](#./UIBaseWidget#params) for details.

## Options

| name | type | default | notes |
| --- | --- | --- | --- |
| [`checkUseFont`](#_optionscheckusefont) | `Function` | `null` | if this function returns false the fontinfo won't be applied |
| [`checkUseMarker`](#_optionscheckusemarker) | `Function` | `null` | if this function returns false the marker won't be applied |
| [`excluded`](#_optionsexcluded) | `String` | `''` | selector excluded from marker functionality |
| [`fontClass`](#_optionsfontclass) | `String` | `'fiboFontInfo'` | common fontinfo element class |
| [`fontData`](#_optionsfontdata) | `String` | `'markerFI'` | data name for fontinfo elements |
| [`markerClass`](#_optionsmarkerclass) | `String` | `'fiboMarker'` | common highlight element class |
| [`markerData`](#_optionsmarkerdata) | `String` | `'markerHL'` | data name for marker elements |
| [`taglist`](#_optionstaglist) | `Object` | [see below](#taglist-default-value) | list of tags on which to apply the marker |

###### `taglist` default value:
```javascript
this._options.taglist = {
    p:true, span:true, strong:true, li:true,
    h1:true, h2:true, h3:true, h4:true, h5:true, h6:true,
    a:true, input:true, select:true, textfield:true, label:true
};
```

## Properties

`UIMarkerWidget` does not have custom properties. See [`UIBaseWidget`](#./UIBaseWidget#properties) for details.

## Methods

| name | returns | notes |
| --- | --- | --- |
| [`addMarkerToElement(element)`](#addmarkertoelement) | `Boolean` |  |
| [`markEvent(event)`](#markevent) | `Boolean` |  |
| [`toggleListener(toggle)`](#togglelistener) | `void` |  |
| [`unmarkEvent(event)`](#unmarkevent) | `Boolean` |  |

---

# Details
- [Options](#options-detailed)
- [Properties](#properties-detailed)
- [Methods](#methods-detailed)

## Options detailed

#### _options.checkUseFont
type `Function`

Custom function that should return a `Boolean` value defining if the `font-info` element should be visible or not.

#### _options.checkUseMarker
type `Function`

Custom function that should return a `Boolean` value defining if the `text-highlight` element should be visible or not.

#### _options.excluded
type `String`

#### _options.fontClass
type `String`

#### _options.fontData
type `String`

#### _options.markerClass
type `String`

#### _options.markerData
type `String`

#### _options.taglist
type `Object`

## Methods detailed

#### addMarkerToElement
```javascript
function addMarkerToElement(element)
```
Adds the `highlight` and `font-info` elements around the given DOM element, depending on what `_options.checkUseMarker` and `_options.checkUseFont` return.

params
- `element` `{DOMElement}` : the DOM element to be analyzed

returns `{Boolean}`

#### markEvent
```javascript
function markEvent(event)
```
Bound to `click` event on every tag of `_options.taglist`. It will call `addMarkerToElement(event.target)`.

params
- `event` `{Event}` :

returns `{Boolean}`

#### toggleListener
```javascript
function toggleListener(toggle)
```
Depending on `toggle` parameter, it will activate/deactivate the `event.preventDefaults()` calls when a tag from `_options.taglist` is clicked.

params
- `toggle` `{Boolean}` :

returns `void`

#### unmarkEvent
```javascript
function unmarkEvent(event)
```
Bound to `click` event on both `highlight` and `font-info` elements. It will remove the clicked marker element.

params
- `event` `{Event}` :

returns `{Boolean}`

---

# Examples

Instantiate a `UIMarkerWidget` with custom options
```javascript
var myMarker = new UIMarkerWidget('body', {
    checkUseMarker: function(){return false;},
    excluded: '.error,.info,#outsideScope',
    taglist: {select:false, dfn:true, dt:true, small:true, big:true}
});
```

Enable the tool to retrieve font information on `click` event
```javascript
myMarker.toggleListener(true);
```

Show the marker elements on `#insideScope` element
```javascript
myMarker.addMarkerToElement(document.getElementByID('insideScope'));
```
