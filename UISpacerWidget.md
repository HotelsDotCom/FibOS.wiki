- [Constructor](#constructor)
- [Params](#params)
- [Options](#options)
- [Properties](#properties)
- [Methods](#methods)
- [Example](#example)

## Constructor
Extends [`UIBaseWidget`](./UIBaseWidget).
```javascript
function UISpacerWidget(ID, options)
```
## Params

| name | type | notes |
|---|---|---|
| `ID` | `String` | main container's ID attribute |
| `options` | `Object` | custom option object |

## Options

| name | type | default | notes |
| --- | --- | --- | --- |
| `groupCallback` | `Function` | `null` | callback for new group added |
| `grouping` | `Boolean` | `true` | toggle grouping feature |
| `localStorage` | `String` | `'fibonacciGroups'` | LocalStorage name |
| `moveCallback` | `Function` | `null` | callback for single spacer moved |
| `spacerClass` | `String` | `'fibospacer'` | common class for each spacer |
| `spacerColors` | `Array` | [see below](#spacercolors-default-value) | colors array for spacers |
| `spacerMatch` | `RegExp` | `/fibospacer|fs|_| /g` | RegExp to get only the spacer number |
| `spacerMin` | `Number` | `3` | minimum index for `spacersList` Array |
| `spacersList` | `Array` | [see below](#spacerslist-default-value) | the list of usable spacers |
| `spacerSymbols` | `Array` | [see below](#spacersymbols-default-value) | symbols array with rendering informations |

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
| `defaultGroupName` | `String` |  |
| `dragged` | `jQuery Object` |  |
| `dragging` | `jQuery Object` |  |
| `lastUsedGroup` | `String` |  |
| `mousezero` | `Object` |  |
| `spacersGroups` | `Object` |  |

## Methods

| name | returns | notes |
| --- | --- | --- |
| `addNewSpacer(number, groupName)` | `void` |  |
| `dragSpacer($spacer)` | `void` |  |
| `getLocalStorage(hidden)` | `String` |  |
| `getSpacersList(onlyActive)` | `Array` |  |
| `getSpacerType(spacer)` | `String` |  |
| `jsonToString(json, joinString)` | `String` |  |
| `loadSpacersFromJson(json, hidden)` | `String` |  |
| `offsetCustomGroup(spacersList, offset)` | `void` |  |
| `offsetGroup(offset)` | `void` |  |
| `renameGroup(oldName,newName)` | `Boolean` |  |
| `saveOffsetGroup(offset)` | `void` |  |
| `selectGroup(groupName)` | `void` |  |
| `setLocalStorage()` | `Boolean` |  |
| `setMouseZero(mousezero)` | `void` |  |
| `updateGroups()` | `void` |  |

## Example
```javascript

```