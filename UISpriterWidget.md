- [Constructor](#constructor)
- [Params](#params)
- [Options](#options)
- [Properties](#properties)
- [Methods](#methods)
- [Example](#example)

## Constructor
Extends [`UIBaseWidget`](./UIBaseWidget).
```javascript
function UISpriterWidget(ID, options)
```
## Params

| name | type | notes |
|---|---|---|
| `ID` | `String` | main container's ID attribute |
| `options` | `Object` | custom option object |

## Options

| name | type | default | notes |
| --- | --- | --- | --- |
| `border` | `String` | `'#0f0'` | sprites border color |
| `callback` | `Function` | `null` | callback triggered when all sprites are loaded |
| `color` | `String` | `'#f00'` | obscurers color |
| `domain` | `String` | `''` | domain accepted (will not load images outside domain) |
| `image` | `String` | `''` | image used as sprite background pattern |
| `opacity` | `Number` | `0.3` | obscurers opacity |
| `visible` | `Boolean` | `true` | default visibility before and right after sprites loaded |

## Properties

| name | type | notes |
|---|---|---|
| `spritesInfo` | `Object` |  |
| `spritesLoaded` | `Number` |  |
| `spritesTotal` | `Number` |  |

## Methods

#### analyze
Will analyze all elements in the DOM tree and stores informations about `background-image` css properties.
```javascript
function analyze()
```
returns `void`

#### filenameFromCss
Retrieves the filename of `background-image` css property.
```javascript
function filenameFromCss(cssUrl, trimExtension)
```
params
- `cssUrl` `{String}` : the `background-image` css property value
- `trimExtension` `{Boolean}` : whether include extension in the returned string

returns `{String}`

#### toggleSprite
Shows the analyzed sprite with the given ID.
```javascript
function toggleSprite(sprite_id)
```
params
- `sprite_id` `{String}` : the sprite's ID (basically the image file name without extension)

returns `{String}`

## Example
```javascript

```