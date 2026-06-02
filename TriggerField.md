---
source: hzero-dev-skill/references/llms.txt
file: TriggerField.md
originalPath: doc\TriggerField.md
---

# TriggerField 抽象下拉表单控件

所有有下拉菜单的表单控件的抽象基类。

## API

### TriggerField

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| popupContent | 下拉框的自定义内容 | 类型ReactNode (props) => ReactNode |
| popupCls | 下拉框的自定义样式名 | 类型string |
| popupStyle | 下拉框的内链样式 | 类型CSSProperties |
| popupPlacement | 气泡框位置，可选 top \| left \| right \| bottom \| topLeft \| topRight \| bottomLeft \| bottomRight \| leftTop \| leftBottom \| rightTop \| rightBottom \| | 类型string默认值top |
| trigger | 触发下拉框的方式组，可选值：click \| focus \| hover \| contextMenu | 类型string[] |
| triggerShowDelay | 下拉框显示延迟 | 类型number默认值150 |
| triggerHiddenDelay | 下拉框隐藏延迟 | 类型number默认值50 |
| onPopupHiddenChange | 下拉框变化的钩子 | 类型(hidden: boolean) => void |
| getPopupContainer | 定义浮层的容器，默认为 body | 类型(triggerNode: HTMLElement) => HTMLElement; |
| getPopupAlignTarget | 定义浮层对齐的目标，默认为组件最外层元素 | 类型() => HTMLElement;版本1.4.4 |
| tabIntoPopupContent | 按 Tab 键进入下拉框中可获焦的元素 | 类型boolean默认值false版本1.4.1 |
| viewMode | 内容的显示模式, Lov 默认值是 modal, 且目前只有 Lov 实现了 modal \| drawer | 类型modal popup drawer(1.5.0)默认值popup版本1.4.4 |
| clearButton | 是否显示清除按钮 | 类型boolean默认值true |

更多属性请参考TextField。
