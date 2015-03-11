The base class for every widget that works with FibOS GUI.

- [Constructor](#constructor)
- [Params](#params)
- [Options](#options)
- [Properties](#properties)
- [Methods (public)](#methods-public)
- [Methods (overridable)](#methods-overridable)

## Constructor
```javascript
function UIBaseWidget(ID, options)
```

## Params

| name | type | notes |
|---|---|---|
| `ID` | `String` | main container's ID attribute |
| `options` | `Object` | custom option object |

## Options

| name | type | default | notes |
| --- | --- | --- | --- |
| `extension` | `Object` | `{}` | style object to customize widget layout |
| `reference` | `String` | `'body'` | selector of main element whose children will be affected by the widget |

## Properties

| name | type | notes |
| --- | --- | --- |
| `$el` | `jQuery Object` | main container element as `jQuery object` |
| `_ID` | `String` | ID attribute for `this.$el` |
| `_globalSelectors` | `Object` |  |
| `_options` | `Object` |  |
| `_selectorsMapping` | `Object` |  |
| `_styles` | `Object` |  |

## Methods (_public_)

#### hide
```javascript
function hide()
```
returns `void`

#### show
```javascript
function show()
```
returns `void`

#### setOptions
`v1.1.4+`
```javascript
function setOptions(...)
```
params
- a mutable list of options `Object` that will extend `this._options`

returns `void`

#### setStyles
`v1.1.4+`
```javascript
function setStyles(...)
```
params
- a mutable list of styles `Object` that will extend `this._styles`

returns `void`

## Methods (_overridable_)

#### afterInit
```javascript
function afterInit()
```
returns `void`

#### createSubElements
```javascript
function createSubElements()
```
returns `void`

#### initEvents
```javascript
function initEvents()
```
returns `void`

#### initOptions
```javascript
function initOptions(options)
```
params
- `options` `{Object}` : custom options that override defaults

returns `void`

#### initStyles
```javascript
function initStyles(styles)
```
params
- `styles` `{Object}` : custom css assets that override default rules

returns `void`
