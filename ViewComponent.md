---
source: hzero-dev-skill/references/llms.txt
file: ViewComponent.md
originalPath: doc\ViewComponent.md
---

# ViewComponent 抽象组件基类

所有组件的抽象基类。

## API

### ViewComponent

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| id | 组件id | 类型string |
| className | 自定义样式名 | 类型string |
| style | 内链样式 | 类型CSSProperties |
| disabled | 禁用 | 类型boolean默认值false |
| tabIndex | 键盘Tab键焦点序号，设为-1时不会获得焦点，设为0时为节点树的顺序。 | 类型number |
| title | 悬浮提示，建议用[ToolTip]组件 | 类型string |
| hidden | 是否隐藏 | 类型boolean默认值false |
| autoFocus | 自动获取焦点，多个组件同时设置该参数时，以节点树的顺序最末的组件获取焦点 | 类型boolean默认值false |
| accessKey | 快捷键, 通过 Alt + accessKey (或者 Shift + Alt + accessKey) 使组件聚焦 | 类型string |
| contentEditable | 内容可编辑 | 类型boolean 'true' 'false' |
| spellCheck | 拼写检查 | 类型boolean 'true' 'false' |
| draggable | 是否可拖动 | 类型boolean 'true' 'false' |
| dir | 内容的文本方向 | 类型'ltr' 'rtl' |
| size | 组件大小<未实现>，可选值 default \| small \| large | 类型string默认值default |
| onFocus | 获取焦点回调 | 类型Function |
| onBlur | 失去焦点回调 | 类型Function |
| onClick | 单击回调 | 类型Function |
| onDoubleClick | 双击回调 | 类型Function |
| onContextMenu | 右点击回调 | 类型Function |
| onMouseUp | 鼠标抬起回调 | 类型Function |
| onMouseDown | 鼠标点下回调 | 类型Function |
| onMouseMove | 鼠标移动回调 | 类型Function |
| onMouseEnter | 鼠标进入回调 | 类型Function |
| onMouseLeave | 鼠标离开回调 | 类型Function |
| onMouseOver | 鼠标进入回调，与onMouseEnter区别在于鼠标进入子节点时会触发onMouseOut | 类型Function |
| onMouseOut | 鼠标离开回调 | 类型Function |
| onKeyDown | 键盘按下时的回调 | 类型Function |
| onKeyUp | 键盘抬起时的回调 | 类型Function |
| onKeyPress | 键盘敲击后的回调 | 类型Function |

### ViewComponent Methods

| 名称 | 说明 |
| --- | --- |
| blur() | 取消焦点 |
| focus() | 获取焦点 |

注意，有些组件默认不支持获取焦点，请设置tabIndex来开启获取焦点功能

### DataSetComponent

可绑定数据源的组件抽象类。

| 属性名 | 说明 | 类型 |
| --- | --- | --- |
| dataSet | 绑定数据源 | 类型DataSet |

更多属性请参考ViewComponent。
