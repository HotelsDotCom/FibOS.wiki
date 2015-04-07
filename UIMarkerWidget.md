[Overview](#overview) | 
[Details](#details) | 
[Examples](#examples)

# Overview
Once this widget is initialized, it can catch all `click` events on specific tags (defined in [`taglist`](#_optionstaglist) option) and can display two kinds of information:

1. The **font-info** element will display a graphic element as shorthand for `font-family`, `font-weight` and `font-size` css rules satisfied by the given tag selector.
2. The **text-highlight** element will highlight the text boundaries concerning spacing issues: this results to a cyan blue semi-transparent rectangle above the clicked text whose height is just 2 pixels above and 2 pixels below the lowercase bounding box.

The [`checkUseFont`](#_optionscheckusefont) and [`checkUseMarker`](#_optionscheckusemarker) return values define which feature will be displayed.  
Once the information elements are displayed, they can be easily removed by simply clicking on them.

[Constructor](#constructor) | 
[Params](#params) | 
[Options](#options) | 
[Properties](#properties) | 
[Methods](#methods)

## Constructor
Extends [`UIBaseWidget`](./UIBaseWidget).
```javascript
function UIMarkerWidget(ID, options)
```
## Params
`UIMarkerWidget` does not have custom params. See [`UIBaseWidget`](./UIBaseWidget#params) for details.

## Options

| name | type | default | notes |
| --- | --- | --- | --- |
| [`checkShowLines`](#_optionscheckshowlines) | `Boolean|Function` | `null` | if this function returns false the marker won't shows x-height lines |
| [`checkUseFont`](#_optionscheckusefont) | `Boolean|Function` | `null` | if this function returns false the fontinfo won't be applied |
| [`checkUseMarker`](#_optionscheckusemarker) | `Boolean|Function` | `null` | if this function returns false the marker won't be applied |
| [`excluded`](#_optionsexcluded) | `String` | `''` | selector excluded from marker functionality |
| [`fontClass`](#_optionsfontclass) | `String` | `'fiboFontInfo'` | common fontinfo element class |
| [`fontData`](#_optionsfontdata) | `String` | `'markerFI'` | data name for fontinfo elements |
| [`linesClass`](#_optionslinesclass) | `String` | `'fiboLine'` | common x-height line element class |
| [`markerClass`](#_optionsmarkerclass) | `String` | `'fiboMarker'` | common highlight element class |
| [`markerData`](#_optionsmarkerdata) | `String` | `'markerHL'` | data name for marker elements |
| [`markerOffset`](#_optionsmarkeroffset) | `Number` | `2` | height offset of highlight elements |
| [`taglist`](#_optionstaglist) | `Object` | [see below](#_optionstaglist) | list of tags on which to apply the marker |

## Properties
`UIMarkerWidget` does not have custom properties. See [`UIBaseWidget`](./UIBaseWidget#properties) for details.

## Methods

| name | returns | notes |
| --- | --- | --- |
| [`addMarkerToElement(element)`](#addmarkertoelement) | `Boolean` |  |
| [`analyzeFonts()`](#analyzefonts) | `Object` |  |
| [`highlightAllFonts(family,size)`](#highlightallfonts) | `Boolean` |  |
| [`markEvent(event)`](#markevent) | `Boolean` |  |
| [`toggleListener(toggle)`](#togglelistener) | `void` |  |
| [`unmarkEvent(event)`](#unmarkevent) | `Boolean` |  |

---

# Details
[Params](#params-detailed) |
[Options](#options-detailed) |
[Properties](#properties-detailed) |
[Methods](#methods-detailed)

## Params detailed
`UIMarkerWidget` does not have custom params. See [`UIBaseWidget`](./UIBaseWidget#params-detailed) for details.

## Options detailed

#### _options.checkShowLines
`v1.0.4+`  
type `Boolean|Function`  
default value `true`

Simple Boolean value or a custom function that should return a `Boolean` value defining if the `text-highlight` element will shows also the x-height's top and base lines (eg. the function can returns the `checked` state of a checkbox).

#### _options.checkUseFont
type `Boolean|Function`  
default value `true`

Simple Boolean value or a custom function that should return a `Boolean` value defining if the `font-info` element will be visible or not (eg. the function can returns the `checked` state of a checkbox).

#### _options.checkUseMarker
type `Boolean|Function`  
default value `true`

Simple Boolean value or a custom function that should return a `Boolean` value defining if the `text-highlight` element will be visible or not (eg. the function can returns the `checked` state of a checkbox).

#### _options.excluded
type `String`  
default value `''`

A selector that should NOT match when a tag is clicked, so to avoid the marker feature to work on those elements.

#### _options.fontClass
type `String`  
default value `'fiboFontInfo'`

The class name that will be used for the `font-info` element.

#### _options.fontData
type `String`  
default value `'markerFI'`

The data name that will be used to store `font-info` information on the clicked tag.

#### _options.linesClass
`v1.0.4+`  
type `String`  
default value `fiboLine`

The class name that will be used for the `x-height` line elements.

#### _options.markerClass
type `String`  
default value `'fiboMarker'`

The class name that will be used for the `text-highlight` element.

#### _options.markerData
type `String`  
default value `'markerHL'`

The data name that will be used to store `text-highlight` information on the clicked tag.

#### _options.taglist
type `Object`  
default value:
```javascript
this._options.taglist = {
    p:true, span:true, strong:true, li:true,
    h1:true, h2:true, h3:true, h4:true, h5:true, h6:true,
    a:true, input:true, select:true, textfield:true, label:true
};
```

It contains all supported tags as properties, each one with a `Boolean` value defining if it's actually supported.

## Properties detailed
`UIMarkerWidget` does not have custom properties. See [`UIBaseWidget`](./UIBaseWidget#properties-detailed) for details.

## Methods detailed

#### addMarkerToElement
```javascript
function addMarkerToElement(element)
```
Adds the `highlight` and `font-info` elements around the given DOM element, depending on what `_options.checkUseMarker` and `_options.checkUseFont` return.

params
- `element` `{DOMElement}` : the DOM element to be analyzed

returns `{Boolean}`

#### analyzeFonts
`v1.0.6+`
```javascript
function analyzeFonts()
```
Analyze all elements in the page and returns an `Object` with `font-family` as properties and an `Array` of elements as each value.

returns `{Object}`

#### highlightAllFonts
`v1.0.6+`
```javascript
function highlightAllFonts(family,size)
```

params
- `family` `{String}` : css property value for `font-family`
- `size` `{String}` : css property value for `font-size` (eg. `12px`)

returns `{Boolean}` : `false` if no elements are found, `true` otherwise.

#### markEvent
```javascript
function markEvent(event)
```
Bound to `click` event on every tag of `_options.taglist`. It will call `addMarkerToElement(event.target)`.

params
- `event` `{Event}` :

returns `{Boolean}`

#### toggleListener
Obsolete in `v1.0.4+`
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
var myMarker = new UIMarkerWidget('myMarker', {
    reference: '#myContainer',
    checkUseMarker: function(){return false;},
    excluded: '.error,.info,#outsideScope',
    taglist: {select:false, dfn:true, dt:true, small:true, big:true}
});
$('body').append(myMarker);
```

Enable the tool to retrieve font information on `click` event
```javascript
myMarker.toggleListener(true);
```

Show the marker elements on `#insideScope` element
```javascript
myMarker.addMarkerToElement(document.getElementByID('insideScope'));
```
