[Overview](#overview) |
[Details](#details) |
[Examples](#examples)

# Overview
This widget provides a way to analyze all DOM elements with `background-image` css property set, highlighting for each one all pixels used.

[Constructor](#constructor) |
[Params](#params) |
[Options](#options) |
[Properties](#properties) |
[Methods](#methods)

## Constructor
Extends [`UIBaseWidget`](./UIBaseWidget).
```javascript
function UISpriterWidget(ID, options)
```
## Params
`UISpriterWidget` does not have custom params. See [`UIBaseWidget`](./UIBaseWidget#params) for details.

## Options

| name | type | default | notes |
| --- | --- | --- | --- |
| [`border`](#_optionsborder) | `String` | `'#0f0'` | sprites border color |
| [`callback`](#_optionscallback) | `Function` | `null` | callback triggered when all sprites are loaded |
| [`color`](#_optionscolor) | `String` | `'#f00'` | obscurers color |
| [`domain`](#_optionsdomain) | `String` | `''` | domain accepted (will not load images outside domain) |
| [`image`](#_optionsimage) | `String` | `''` | image used as sprite background pattern |
| [`opacity`](#_optionsopacity) | `Number` | `0.3` | obscurers opacity |
| [`visible`](#_optionsvisible) | `Boolean` | `true` | default visibility before and right after sprites loaded |

## Properties

| name | type | notes |
|---|---|---|
| [`spritesInfo`](#spritesinfo) | `Object` |  |
| [`spritesLoaded`](#spritesloaded) | `Number` |  |
| [`spritesTotal`](#spritestotal) | `Number` |  |

## Methods

| name | returns | notes |
| --- | --- | --- |
| [`analyze()`](#analyze) | `void` | analyze all children of [`reference`](./UIBaseWidget#_optionsreference) |
| [`filenameFromCss(cssUrl, trimExtension)`](#filenamefromcss) | `String` | retrieve filename from `background-image` css property |
| [`toggleSprite(sprite_id)`](#togglesprites) | `String` | display the analyzed sprite with given ID |

---

# Details

## Params detailed
`UISpriterWidget` does not have custom params. See [`UIBaseWidget`](./UIBaseWidget#params-detailed) for details.

## Options detailed

#### _options.border
type `String`  
default value `'#0f0'`

The css `border-color` value used when displaying sprites.

#### _options.callback
type `Function`  
default value `null`

Method called when all sprites are loaded.

#### _options.color
type `String`  
default value `'#f00'`

The css `background-color` value used for sprites obscurer rectangles.

#### _options.domain
type `String`  
default value `''`

Accepted base domain: images will not be loaded if the url doesn't contains this value.

#### _options.image
type `String`  
default value `''`

The image used as sprite background pattern.

#### _options.opacity
type `Number`  
default value `0.3`

The css `opacity` value used for sprites obscurer rectangles.

#### _options.visible
type `Boolean`  
default value `true`

Default visibility before and right after sprites are loaded.

## Properties detailed

#### spritesInfo
type `Object`

#### spritesLoaded
type `Number`

#### spritesTotal
type `Number`

## Methods detailed

#### analyze
```javascript
function analyze()
```
Will analyze all elements in the DOM tree and stores informations about `background-image` css properties.

returns `void`

#### filenameFromCss
```javascript
function filenameFromCss(cssUrl, trimExtension)
```
Retrieves the filename of `background-image` css property.

params
- `cssUrl` `{String}` : the `background-image` css property value
- `trimExtension` `{Boolean}` : whether include extension in the returned string

returns `{String}`

#### toggleSprite
```javascript
function toggleSprite(sprite_id)
```
Shows the analyzed sprite with the given ID.

params
- `sprite_id` `{String}` : the sprite's ID (basically the image file name without extension)

returns `{String}`

## Example
Instantiate a `UISpriterWidget` with custom options
```javascript
var mySpriter = new UISpriterWidget('mySpriter', {
    reference: '#myContainer',
    color     : '#00f',
    border    : '#f33',
    image     : 'http://opengameart.org/sites/default/files/Transparency500.png',
    extension: {
        obscurers_container: {'border-width':'3px'}
    }
});
$('body').append(mySpriter);
```
