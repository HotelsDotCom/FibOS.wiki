[Overview](#overview) |
[Details](#details) |
[Examples](#examples)

# Overview
[Constructor](#constructor) |
[Params](#params) |
[Options](#options) |
[Properties](#properties) |
[Methods](#methods)

## Constructor
Extends [`UIBaseWidget`](./UIBaseWidget).
```javascript
function UISpacerWidget(ID, options)
```
## Params
`UISpacerWidget` does not have custom params. See [`UIBaseWidget`](./UIBaseWidget#params) for details.

## Options

| name | type | default | notes |
| --- | --- | --- | --- |
| [`groupCallback`](#_optionsgroupcallback) | `Function` | `null` | callback for new group added |
| [`grouping`](#_optionsgrouping) | `Boolean` | `true` | toggle grouping feature |
| [`localStorage`](#_optionslocalstorage) | `String` | `'fibonacciGroups'` | LocalStorage name |
| [`moveCallback`](#_optionsmovecallback) | `Function` | `null` | callback for single spacer moved |
| [`spacerClass`](#_optionsspacerclass) | `String` | `'fibospacer'` | common class for each spacer |
| [`spacerColors`](#_optionsspacercolors) | `Array` | [see below](#_optionsspacercolors) | colors array for spacers |
| [`spacerMatch`](#_optionsspacermatch) | `RegExp` | `/fibospacer|fs|_| /g` | RegExp to get only the spacer number |
| [`spacerMin`](#_optionsspacermin) | `Number` | `3` | minimum index for `spacersList` Array |
| [`spacersList`](#_optionsspacerslist) | `Array` | [see below](#_optionsspacerslist) | the list of usable spacers |
| [`spacerSymbols`](#_optionsspacersymbols) | `Array` | [see below](#_optionsspacersymbols) | symbols array with rendering informations |

## Properties

| name | type | notes |
| --- | --- | --- |
| [`_defaultGroupName`](#_defaultgroupname) | `String` |  |
| [`_dragged`](#_dragged) | `jQuery` |  |
| [`_dragging`](#_dragging) | `jQuery` |  |
| [`_lastUsedGroup`](#_lastusedgroup) | `String` |  |
| [`_mousezero`](#_mousezero) | `Object` |  |
| [`spacerObjects`](#spacerobjects) | `Object` |  |
| [`spacersGroups`](#spacersgroups) | `Object` |  |

## Methods

| name | returns | notes |
| --- | --- | --- |
| [`addNewSpacer(number,groupName)`](#addnewspacer) | `jQuery` |  |
| [`dragAddNewSpacer(spacer,mzero,pos)`](#dragaddnewspacer) | `Boolean` |  |
| [`dragSpacer($spacer)`](#dragspacer) | `void` |  |
| [`getFibonacci(min,max)`](#getfibonacci) | `String` |  |
| [`getLocalStorage(hidden)`](#getlocalstorage) | `String` |  |
| [`getSpacersList(onlyActive)`](#getspacerslist) | `Array` |  |
| [`getSpacerType(spacer)`](#getspacertype) | `String` |  |
| [`jsonToString(json,joinString)`](#jsontostring) | `String` |  |
| [`loadSpacersFromJson(json,hidden)`](#loadspacersfromjson) | `String` |  |
| [`moveSpacerTo(spacer,pos)`](#movespacerto) | `void` |  |
| [`offsetCustomGroup(spacersList,offset)`](#offsetcustomgroup) | `void` |  |
| [`offsetGroup(offset)`](#offsetgroup) | `void` |  |
| [`renameGroup(oldName,newName)`](#renamegroup) | `Boolean` |  |
| [`saveOffsetGroup(offset)`](#saveoffsetgroup) | `void` |  |
| [`selectGroup(groupName)`](#selectgroup) | `void` |  |
| [`setLocalStorage()`](#setlocalstorage) | `Boolean` |  |
| [`setMouseZero(mousezero)`](#setmousezero) | `void` |  |
| [`spacersGroupLength(groupName)`](#spacersgrouplength) | `void` |  |
| [`updateGroups()`](#updategroups) | `void` |  |

---

# Details
[Params](#params-detailed) |
[Options](#options-detailed) |
[Properties](#properties-detailed) |
[Methods](#methods-detailed)

## Params detailed
`UISpacerWidget` does not have custom params. See [`UIBaseWidget`](./UIBaseWidget#params-detailed) for details.

## Options detailed

#### _options.groupCallback
type `Function`  
default value `null`

#### _options.grouping
type `Boolean`  
default value `true`

#### _options.localStorage
type `String`  
default value `'fibonacciGroups'`

#### _options.moveCallback
type `Function`  
default value `null`

#### _options.spacerClass
type `String`  
default value `'fibospacer'`

#### _options.spacerColors
type `Array`  
default value `['#0071bc','#ed1e79','#8cc63f','#fbb03b']`

#### _options.spacerMatch
type `RegExp`  
default value `/fibospacer|fs|_| /g`

#### _options.spacerMin
type `Number`  
default value `3`

#### _options.spacersList
type `Array`  
default value `[1,2,3,5,8,13,21,34,55,89,144,233]`

This value by default is retrieved using [`this.getFibonacci(1,12)`](#getfibonacci), but it can be replaced with a custom Array of numeric values.

#### _options.spacerSymbols
type `Array`  
default value `[{s:'•',f:2.8,l:1},{s:'★',f:1,l:1.09}]`

Each index has an Object with `s`,`f`,`l` properties, respectively for the symbol itself, the `font-size` multiplier and the `line-height` multiplier.

## Properties detailed

#### _defaultGroupName
type `String`

#### _dragged
type `jQuery`

#### _dragging
type `jQuery`

#### _lastUsedGroup
type `String`

#### _mousezero
type `Object`

#### spacerObjects
type `Object`

#### spacersGroups
type `Object`

## Methods detailed

#### addNewSpacer
```javascript
function addNewSpacer(number, groupName)
```
params
- `number` `{Number}` : 
- `groupName` `{String}` : 

returns `jQuery`

#### dragAddNewSpacer
`v1.0.6+`
```javascript
function dragAddNewSpacer(spacer, mzero, pos)
```
params
- `spacer` `{DOMElement}` : 
- `mzero` `{Object}` : 
- `pos` `{Object}` : 

returns `{Boolean}`

#### dragSpacer
```javascript
function dragSpacer($spacer)
```
params
- `$spacer` `{jQuery}` : 

returns `void`

#### getFibonacci
```javascript
function getFibonacci(min, max)
```
params
- `min` `{Number}` : 
- `max` `{Number}` : 

returns `{Array}`

#### getLocalStorage
```javascript
function getLocalStorage(hidden)
```
params
- `hidden` `{Boolean}` : 

returns `{String}`

#### getSpacersList
```javascript
function getSpacersList(onlyActive)
```
params
- `onlyActive` `{Boolean}` : 

returns `{String}`

#### getSpacerType
```javascript
function getSpacerType(spacer)
```
params
- `spacer` `{DOMElement}` : 

returns `{String}`

#### jsonToString
```javascript
function jsonToString(json, joinString)
```
params
- `json` `{String}` : 
- `joinString` `{String}` : 

returns `{String}`

#### moveSpacerTo
`v1.0.6+`
```javascript
function moveSpacerTo(spacer, pos)
```
params
- `spacer` `{DOMElement}` : 
- `pos` `{Object}` : 

returns `void`

#### loadSpacersFromJson
```javascript
function loadSpacersFromJson(json, hidden)
```
params
- `json` `{String}` : 
- `hidden` `{Boolean}` : 

returns `{String}`

#### offsetCustomGroup
```javascript
function offsetCustomGroup(spacersList, offset)
```
params
- `spacersList` `{Array}` : 
- `offset` `{Object}` : 

returns `void`

#### offsetGroup
```javascript
function offsetGroup(offset)
```
params
- `offset` `{Object}` : 

returns `void`

#### renameGroup
```javascript
function renameGroup(oldName, newName)
```
params
- `oldName` `{String}` : 
- `newName` `{String}` : 

returns `{Boolean}`

#### saveOffsetGroup
```javascript
function saveOffsetGroup(offset)
```
params
- `offset` `{Object}` : 

returns `void`

#### selectGroup
```javascript
function selectGroup(groupName)
```
params
- `groupName` `{String}` : 

returns `void`

#### setLocalStorage
```javascript
function setLocalStorage()
```
returns `{Boolean}`

#### setMouseZero
```javascript
function setMouseZero(mousezero)
```
params
- `mousezero` `{Object}` : 

returns `void`

#### spacersGroupLength
`v1.0.2+`  
```javascript
function spacersGroupLength(groupName)
```
params
- `groupName` `{String}` : the group name to count spacers into; if none passed, it counts spacers on `lastUsedGroup`

returns `{Number}`

#### updateGroups
```javascript
function updateGroups()
```
returns `void`

---

# Examples
```javascript

```