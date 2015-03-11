## UISpacerWidget
Extends [`UIBaseWidget`](./UIBaseWidget).
```javascript
function UISpacerWidget(ID, options)
```
#### Params

| name | type | notes |
|---|---|---|
| `ID` | `String` | main container's ID attribute |
| `options` | `Object` | custom option object |

#### Options

| name | type | default | notes |
| --- | --- | --- | --- |
| `localStorage` | `String` | `'fibonacciGroups'` | LocalStorage name |
| `spacerClass` | `String` | `'fibospacer'` | common class for each spacer |
| `spacerMatch` | `RegExp` | `/fibospacer|fs|_| /g` | RegExp to get only the spacer number |
| `grouping` | `Boolean` | `true` | toggle grouping feature |
| `moveCallback` | `Function` | `null` | callback for single spacer moved |
| `groupCallback` | `Function` | `null` | callback for new group added |
| `spacersList` | `Array` | `[1,2,3,5,8,13,21,34,55,89,144,233]` | the list of usable spacers |
| `spacerMin` | `Number` | `3` | minimum index for `spacersList` Array |
| `spacerSymbols` | `Array` | `[{s:'•',f:2.8,l:1},{s:'★',f:1,l:1.09}]` | each index has an Object with `s`,`f`,`l` properties |
| `spacerColors` | `Array` | `['#0071bc','#ed1e79','#8cc63f','#fbb03b']` | colors array for spacers |

#### Properties

| name | type | notes |
| --- | --- | --- |
| `defaultGroupName` | `String` |  |
| `lastUsedGroup` | `String` |  |
| `spacersGroups` | `Object` |  |
| `mousezero` | `Object` |  |
| `dragging` | `jQuery Object` |  |
| `dragged` | `jQuery Object` |  |

#### Methods

| name | returns | notes |
| --- | --- | --- |
| `getSpacersList` | `Array` |  |
