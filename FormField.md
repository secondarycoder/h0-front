---
source: hzero-dev-skill/references/llms.txt
file: FormField.md
originalPath: doc\FormField.md
---

# FormField 抽象表单控件

表单控件的抽象基类。

## API

### FormField

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| label | 标签，只在 Form 下生效 | 类型ReactNode |
| name | 字段名 | 类型string |
| value | <受控>当前值 | 类型any |
| defaultValue | 默认值 | 类型any |
| required | 是否必输 | 类型boolean默认值false |
| readOnly | 是否只读 | 类型boolean默认值false |
| disabled | 是否禁用 | 类型boolean默认值false |
| form | 对照表单 id | 类型string |
| dataIndex | 对照 record 在 DataSet 中的 index | 类型number默认值ds.currentIndex |
| record | 对照 record，优先级高于 dataSet 和 dataIndex | 类型Record |
| multiple | 是否是多值 | 类型boolean默认值false |
| validator | 校验器，回调返回值为 true 或 Promise.resolve(true) 为校验通过，否则为不通过 | 类型(value, name, form) => string boolean Promise<string boolean> |
| help | 额外信息，常用于提示 | 类型ReactNode |
| showHelp | 表单展示提示(帮助)信息的方式，tooltip 只有在 TextField 及其子类上生效， 可选值 tooltip \| newLine \| none | 类型string默认值newLine |
| helpTooltipProps | 用于配置 help 提示信息的 Tooltip 相关参数 | 类型TooltipProps版本1.6.2 |
| renderer | 渲染器，覆盖默认渲染行为 | 类型({ value, text, name, record, dataSet }) => ReactNode默认值({ text |
| tagRenderer | 多值 Tag 渲染器 | 类型({ value, text, key, readOnly, invalid, disabled, onClose, className, inputBoxIsFocus }: TagRendererProps) => ReactNode版本1.6.2 |
| noValidate | 不校验，不影响 DataSet 校验 | 类型boolean默认值false |
| maxTagPlaceholder | 多值标签超出最大数量时的占位描述 | 类型ReactNode (restValues) => ReactNode |
| maxTagCount | 多值标签最大数量 | 类型number |
| maxTagTextLength | 多值标签文案最大长度 | 类型number |
| overMaxTagCountTooltip | 超过多值标签最大数量是否显示 tooltip, 或者自定义 tooltip 内容 | 类型boolean (options: title: string, record?: Record }) => ReactNode默认值true版本1.6.6 |
| pristine | 显示原始值 | 类型boolean默认值false |
| trim | 字符串值是否去掉首尾空格，如果绑定 DataSet 需要在 DataSet 的 Field 上设置 trim，可选值: both \| left \| right \| none | 类型string默认值both |
| format | 字符串格式化，可选值: uppercase \| lowercase \| capitalize | 类型string |
| validationRenderer | 校验信息渲染 | 类型(validationResult, validationProps) => ReactNode |
| highlight | 高亮 | 类型boolean ReactNode title, content, className, style }版本1.4.0 |
| highlightRenderer | 高亮渲染器 | 类型({ title, content, dataSet, record, name, className, style }, element) => ReactNode版本1.4.0 |
| onInvalid | 校验失败回调 | 类型(validationResults, validity, name) => void |
| onBeforeChange | 值变化前回调, 返回 false 或 Promise.resolve(false) 时将阻止onChange | 类型(value, oldValue, form) => boolean Promise版本1.3.2 |
| onChange | 值变化回调 | 类型(value, oldValue, form) => void |
| onInput | 输入回调 | 类型Function |
| onEnterDown | 键盘回车回调 | 类型Function |
| onClear | 值清空回调 | 类型Function |
| showValidation | 校验信息提示方式 | 类型tooltip newLine默认值tooltip版本1.4.4 |
| showHelp | 显示提示信息的方式 | 类型tooltip newLine\| label\| none默认值newline版本1.5.0 |
| processValue | 值变更时，拦截并返回一个新的值 | 类型(value: any, range?: 1) => any版本1.4.4 |

注意，当绑定 DataSet 时，以 DataSet 的校验为主，校验规则应设置在 DataSet 的 Field 上。

更多属性请参考DataSetComponent。

#### RenderParam

```ts
export type RendererParam = {
  value?: any;
  text?: any;
  record?: Record | null;
  name?: string;
  dataSet?: DataSet | null;
};
```
