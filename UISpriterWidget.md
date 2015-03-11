Extends [`UIBaseWidget`](./UIBaseWidget).
```javascript
function UISpriterWidget(ID, options)
```
#### Params

| name | type | notes |
|---|---|---|
| `ID` | `String` | main container's ID attribute |
| `options` | `Object` | custom option object |

#### Options

| name | type | default | notes |
| --- | --- | --- | --- |
| `border` | `String` | `'#0f0'` | sprites border color |
| `callback` | `Function` | `null` | callback triggered when all sprites are loaded |
| `color` | `String` | `'#f00'` | obscurers color |
| `domain` | `String` | `''` | domain accepted (will not load images outside domain) |
| `image` | `String` | `''` | image used as sprite background pattern |
| `opacity` | `Number` | `0.3` | obscurers opacity |
| `visible` | `Boolean` | `true` | default visibility before and right after sprites loaded |

#### Properties

| name | type | notes |
|---|---|---|
| `spritesInfo` | `Object` |  |
| `spritesLoaded` | `Number` |  |
| `spritesTotal` | `Number` |  |

#### Methods

| name | returns | notes |
| --- | --- | --- |
| `analyze` | `void` |  |
| `filenameFromCss` | `String` |  |
| `toggleSprite` | `void` |  |
