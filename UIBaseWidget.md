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

| name | returns | notes |
| --- | --- | --- |
| [`hide()`](#hide) | `void` | shorthand for `$el.hide()` |
| [`show()`](#show) | `void` | shorthand for `$el.show()` 
| [`setOptions(...)`](#setoptions) | `void` | extends `this._options` using passed Objects |
| [`setStyles(...)`](#setstyles) | `void` | extends `this._styles` using passed Objects |

---

#### hide
```javascript
function hide()
```
This method simply calls `this.$el.hide()`.

returns `void`

#### show
```javascript
function show()
```
This method simply calls `this.$el.show()`.

returns `void`

#### setOptions
`v1.1.4+`
```javascript
function setOptions(...)
```
Use this method to easily extend `this._options` passing a list of options `Object`.

params
- a mutable list of options `Object`

returns `void`

#### setStyles
`v1.1.4+`
```javascript
function setStyles(...)
```
Use this method to easily extend `this._styles` passing a list of styles `Object`.

params
- a mutable list of styles `Object`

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
