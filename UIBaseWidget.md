The base class for every widget that works with FibOS GUI.
```javascript
function UIBaseWidget(ID, options)
```
#### Params

| name | type | notes |
|---|---|---|
| `ID` | `String` | main container's ID attribute |
| `options` | `Object` | custom option object |

#### Options

| name | type | default | notes |
| --- | --- | --- | --- |
| `extension` | `Object` | `{}` | style object to customize widget layout |
| `reference` | `String` | `'body'` | selector of main element whose children will be affected by the widget |

#### Properties

| name | type | notes |
| --- | --- | --- |
| `$el` | `jQuery Object` | main container element as `jQuery object` |
| `_ID` | `String` | ID attribute for `this.$el` |
| `_globalSelectors` | `Object` |  |
| `_options` | `Object` |  |
| `_selectorsMapping` | `Object` |  |
| `_styles` | `Object` |  |

#### Methods

_public_

| name | returns | notes |
| --- | --- | --- |
| `hide()` | `void` |  |
| `show()` | `void` |  |

_overridable_

| name | returns | notes |
| --- | --- | --- |
| `afterInit()` | `void` |  |
| `createSubElements()` | `void` |  |
| `initEvents()` | `void` |  |
| `initOptions(options)` | `void` |  |
| `initStyles(styles)` | `void` |  |
