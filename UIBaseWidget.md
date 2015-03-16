[Overview](#overview) | 
[Details](#details) | 
[Examples](#examples)

# Overview
The base class for every widget that works with FibOS GUI.

[Constructor](#constructor) | 
[Params](#params) | 
[Options](#options) | 
[Properties](#properties) | 
[Methods (public)](#methods-public) | 
[Methods (overridable)](#methods-overridable)

## Constructor
```javascript
function UIBaseWidget(ID, options)
```

## Params

| name | type | notes |
|---|---|---|
| [`ID`](#param-id) | `String` | main container's ID attribute |
| [`options`](#param-options) | `Object` | custom option object |

## Options

| name | type | default | notes |
| --- | --- | --- | --- |
| [`extension`](#_optionsextension) | `Object` | `{}` | style object to customize widget layout |
| [`reference`](#_optionsreference) | `String` | `'body'` | selector of main element whose children will be affected by the widget |

## Properties

| name | type | notes |
| --- | --- | --- |
| [`$el`](#el) | `jQuery` | main container element as `jQuery object` |
| [`_ID`](#_id) | `String` | ID attribute for `this.$el` |
| [`_globalSelectors`](#_globalselectors) | `Object` |  |
| [`_options`](#_options) | `Object` |  |
| [`_selectorsMapping`](#_selectorsmapping) | `Object` |  |
| [`_styles`](#_styles) | `Object` |  |

## Methods (_public_)

| name | returns | notes |
| --- | --- | --- |
| [`appendTo(parent)`](#appendto) | `void` | `v1.0.2+` shorthand for `$el.appendTo(parent)` |
| [`hide()`](#hide) | `void` | shorthand for `$el.hide()` |
| [`setOptions(...)`](#setoptions) | `void` | `v1.0.2+` extends `this._options` using passed Objects |
| [`setStyles(...)`](#setstyles) | `void` | `v1.0.2+` extends `this._styles` using passed Objects |
| [`show()`](#show) | `void` | shorthand for `$el.show()` |

## Methods (_overridable_)

| name | returns | notes |
| --- | --- | --- |
| [`afterInit()`](#afterinit) | `void` |  |
| [`createSubElements()`](#createsubelements) | `void` |  |
| [`initEvents()`](#initevents) | `void` |  |
| [`initOptions()`](#initoptions) | `void` |  |
| [`initStyles()`](#initstyles) | `void` |  |

---

# Details
[Params](#params-detailed) | 
[Options](#options-detailed) | 
[Properties](#properties-detailed) | 
[Methods](#methods-detailed)

## Params detailed

#### (param) ID
type `String`

Attribute ID that will be assigned to the main container element [`$el`](#el).

#### (param) options
type `Object`

This `Object` should contains all options overrides needed for a single instance.  
Its [`extension`](#_optionsextension) property will override the layout.

## Options detailed

#### _options.extension
type: `Object`  
default value: `{}`

This `Object` contains all custom style overrides passed during instantiation process.

#### _options.reference
type `String`  
default value `'body'`

This `String` represent the selector of reference element, that is the one whose children will be affected by the widget.

## Properties detailed

#### $el
type `jQuery`

Main container element that will be created by `_createElement()` internal method.  
If the widget needs to be rendered, the [`createSubElements()`](#createsubelements) method should be extended.

#### _ID
type `String`

Attribute ID that is assigned to the main container element [`$el`](#el).

#### _globalSelectors
type `Object`

This object will be processed by `_createStyleTag()` internal method.  
It should have all or some of the [`_styles`](#_styles) properties, each of them with a `Boolean` value defining if a specific selector will be appended to the widget's ID or not.  
If in [`_styles`](#_styles) there is a property that is not in `_globalSelectors`, that selector will be appended to the widget's ID (as considered not global).

eg.
```javascript
// extending base prototype
MyWidget.prototype.initStyles = function(extension) {
    this._globalSelectors = {
        spacer_test: true
    };
    this.setStyles({
        spacer :{'font-family':'Arial',color:'#f00'},
        spacer_test :{'font-family':'Open Sans',color:'#00f','text-decoration':'underline'}
    },extension);
};

// create custom instance
var myWidget = new MyWidget('customWidget');
```
will produce this css
```css
#customWidget .spacer {
    font-family: Arial;
    color: #f00;
}
.spacer_test {
    font-family: Open Sans;
    color: #00f;
    text-decoration: underline;
}
```

#### _options
type `Object`

This `Object` will contain all _options_ needed by the widget that can be overridden during instantiation process. By default, all widgets will have [`reference`](#_optionsreference) and [`extension`](#_optionsextension) properties.  
Calling [`setOptions(...)`](#setoptions) will enhance it and the best place to do it is inside [`initOptions(options)`](#initoptions) extension.

#### _selectorsMapping
type `Object`

This object will be processed by `_createStyleTag()` internal method.  
It should have all or some of the [`_styles`](#_styles) properties, each of them with a `String` value defining the selector that will be used when the same property of [`_styles`](#_styles) is processed.  
If in [`_styles`](#_styles) there is a property that is not in `_selectorsMapping`, the same property name will be used as css class.

eg.
```javascript
// extending base prototype
MyWidget.prototype.initStyles = function(extension) {
    this._selectorsMapping = {
        spacer_test: '.spacer div > p'
    };
    this.setStyles({
        spacer :{'font-family':'Arial',color:'#f00'},
        spacer_test :{'font-family':'Open Sans',color:'#00f','text-decoration':'underline'}
    },extension);
};

// create custom instance
var myWidget = new MyWidget('customWidget');
```
will produce this css
```css
#customWidget .spacer {
    font-family: Arial;
    color: #f00;
}
#customWidget .spacer div > p {
    font-family: Open Sans;
    color: #00f;
    text-decoration: underline;
}
```

#### _styles
type `Object`

This `Object` will contain all _styles_ needed by the widget that can be overridden during instantiation process.  
Calling [`setStyles(...)`](#setstyles) will enhance it and the best place to do it is inside [`initStyles(styles)`](#initstyles) extension.

## Methods detailed

#### afterInit
```javascript
function afterInit()
```
returns `void`

#### appendTo
`v1.0.2+`
```javascript
function appendTo(parent)
```
This method simply calls `this.$el.appendTo(parent)`.

params
- `parent` `{jQuery | String}` : could be the parent jQuery object or the parent selector

returns `void`

#### createSubElements
```javascript
function createSubElements()
```
returns `void`

#### hide
```javascript
function hide()
```
This method simply calls `this.$el.hide()`.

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

#### setOptions
`v1.0.2+`
```javascript
function setOptions(...)
```
Use this method to easily extend `this._options` passing a list of options `Object`.

params
- a mutable list of options `Object`

returns `void`

#### setStyles
`v1.0.2+`
```javascript
function setStyles(...)
```
Use this method to easily extend `this._styles` passing a list of styles `Object`.

params
- a mutable list of styles `Object`

returns `void`

#### show
```javascript
function show()
```
This method simply calls `this.$el.show()`.

returns `void`

---

#Examples
