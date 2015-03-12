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

###### `spacerColors` default value:
```javascript
this._options.spacerColors = ['#0071bc','#ed1e79','#8cc63f','#fbb03b'];
```

###### `spacersList` default value:
```javascript
this._options.spacersList = [1,2,3,5,8,13,21,34,55,89,144,233];
```
This value by default is retrieved using `this.getFibonacci(1,12)` method, but it can be replaced with a custom Array of numeric values.

###### `spacerSymbols` default value:
```javascript
this._options.spacerSymbols = [{s:'•',f:2.8,l:1},{s:'★',f:1,l:1.09}];
```
Each index has an Object with `s`,`f`,`l` properties, respectively for the symbol itself, the `font-size` multiplier and the `line-height` multiplier.

## Properties

| name | type | notes |
| --- | --- | --- |
| [`defaultGroupName`](#defaultgroupname) | `String` |  |
| [`dragged`](#dragged) | `jQuery Object` |  |
| [`dragging`](#dragging) | `jQuery Object` |  |
| [`lastUsedGroup`](#lastusedgroup) | `String` |  |
| [`mousezero`](#mousezero) | `Object` |  |
| [`spacersGroups`](#spacersgroups) | `Object` |  |

## Methods

| name | returns | notes |
| --- | --- | --- |
| [`addNewSpacer(number,groupName)`](#addnewspacer) | `void` |  |
| [`dragSpacer($spacer)`](#) | `void` |  |
| [`getLocalStorage(hidden)`](#) | `String` |  |
| [`getSpacersList(onlyActive)`](#) | `Array` |  |
| [`getSpacerType(spacer)`](#) | `String` |  |
| [`jsonToString(json,joinString)`](#) | `String` |  |
| [`loadSpacersFromJson(json,hidden)`](#) | `String` |  |
| [`offsetCustomGroup(spacersList,offset)`](#) | `void` |  |
| [`offsetGroup(offset)`](#) | `void` |  |
| [`renameGroup(oldName,newName)`](#) | `Boolean` |  |
| [`saveOffsetGroup(offset)`](#) | `void` |  |
| [`selectGroup(groupName)`](#) | `void` |  |
| [`setLocalStorage()`](#) | `Boolean` |  |
| [`setMouseZero(mousezero)`](#) | `void` |  |
| [`updateGroups()`](#) | `void` |  |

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

#### _options.spacerSymbols
type `Array`  
default value `[{s:'•',f:2.8,l:1},{s:'★',f:1,l:1.09}]`

## Properties detailed

#### defaultGroupName
type `String`

#### dragged
type `jQuery Object`

#### dragging
type `jQuery Object`

#### lastUsedGroup
type `String`

#### mousezero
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

returns `void`

#### dragSpacer
```javascript
function dragSpacer($spacer)
```
params
- `$spacer` `{jQuery Object}` : 

returns `void`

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

#### loadSpacersFromJson
```javascript
function loadSpacersFromJson(json, hidden)
```

#### offsetCustomGroup
```javascript
function offsetCustomGroup(spacersList, offset)
```

#### offsetGroup
```javascript
function offsetGroup(offset)
```

#### renameGroup
```javascript
function renameGroup(oldName, newName)
```

#### saveOffsetGroup
```javascript
function saveOffsetGroup(offset)
```

#### selectGroup
```javascript
function selectGroup(groupName)
```

#### setLocalStorage
```javascript
function setLocalStorage()
```

#### setMouseZero
```javascript
function setMouseZero(mousezero)
```

#### updateGroups
```javascript
function updateGroups()
```

---

# Examples
```javascript

```