```javascript
function UIBaseWidget(ID, options)
```
The base class for every widget that works with FibOS GUI.

#### Params

| name | type | notes |
|---|---|---|
| `ID` | `String` | main container's ID attribute |
| `options` | `Object` | custom option object |

#### Options

| name | type | default | notes |
| --- | --- | --- | --- |
| `reference` | `String` | `'body'` | selector of main element whose children will be affected by the widget |
| `extension` | `Object` | `{}` | style object to customize widget layout |

#### Properties

| name | type | notes |
| --- | --- | --- |
| `$el` | `jQuery Object` | main container element as `jQuery object` |
| `_ID` | `String` | ID attribute for `this.$el` |
| `_selectorsMapping` | `Object` |  |
| `_globalSelectors` | `Object` |  |
| `_styles` | `Object` |  |
| `_options` | `Object` |  |

#### Methods

_public_

| name | returns | notes |
| --- | --- | --- |
| `show()` | `void` |  |
| `hide()` | `void` |  |

_overridable_

| name | returns | notes |
| --- | --- | --- |
| `initOptions(options)` | `void` |  |
| `initStyles(styles)` | `void` |  |
| `initEvents()` | `void` |  |
| `createSubElements()` | `void` |  |
| `afterInit()` | `void` |  |
