---
source: hzero-dev-skill/references/llms.txt
file: Form.md
originalPath: doc\Form.md
---

# Form 表单

- 默认开启校验失败自定定位
- 默认表格布局模式，使用方便；也支持栅格布局
- 支持组合输入框展示
- 可控校验提示方式、label 展示方式及超出 tooltip 处理

## 何时使用

## 代码演示

## 基本使用

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import {
  Form,
  TextField,
  Password,
  NumberField,
  EmailField,
  UrlField,
  DatePicker,
  Select,
  SelectBox,
  Button,
  Menu,
  Dropdown,
  Icon,
} from 'choerodon-ui/pro';

const { Option } = Select;

function passwordValidator(value, name, form) {
  if (value !== form.getField('password').getValue()) {
    return '您两次输入的密码不一致，请重新输入';
  }
  return true;
}

function validationRenderer(error, props) {
  if (error.ruleName === 'valueMissing' && props.name === 'password') {
    return (
      <span style={{ color: 'blue' }}>{error.validationMessage}(自定义)</span>
    );
  }
}

const menu = (
  <Menu>
    <Menu.Item>
      <a target="_blank" rel="noopener noreferrer" href="https://choerodon.io/">
        1st menu item
      </a>
    </Menu.Item>
    <Menu.Item>
      <a
        target="_blank"
        rel="noopener noreferrer"
        href="https://choerodon.com.cn/"
      >
        2nd menu item
      </a>
    </Menu.Item>
    <Menu.Item>
      <a
```

## 数据源

表单绑定数据源。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import {
  DataSet,
  Form,
  TextField,
  NumberField,
  Password,
  EmailField,
  UrlField,
  DatePicker,
  Select,
  SelectBox,
  Switch,
  Lov,
  Button,
} from 'choerodon-ui/pro';

const { Option } = Select;

function passwordValidator(value, name, record) {
  if (value !== record.get('password')) {
    return '您两次输入的密码不一致，请重新输入';
  }
  return true;
}

const defaultValidationMessages = {
  valueMissing: '请输入{label}。（自定义）',
};

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      {
        name: 'phone',
        type: 'string',
        label: '手机号',
        labelWidth: 150,
        required: true,
        pattern: '^1[3-9]\\d{9}$',
      },
      {
        name: 'password',
        type: 'string',
        label: '密码',
        required: true,
        defaultValidationMessages,
      },
      {
        name: 'confirmPassword',
        type: 'string',
        label: '确认密码',
        required: true,
        validator: passwordValidator,
      },
      {
        name: 'age',
        type: 'number',
```

## 数据源记录

表单绑定数据源某条记录。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Form, TextField, NumberField, Password, EmailField, UrlField, DatePicker, Select, SelectBox, Lov, Button } from 'choerodon-ui/pro';

const { Option } = Select;

function passwordValidator(value, name, record) {
  if (value !== record.get('password')) {
    return '您两次输入的密码不一致，请重新输入';
  }
  return true;
}

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      { name: 'phone', type: 'string', label: '手机号', required: true },
      { name: 'password', type: 'string', label: '密码', required: true },
      { name: 'confirmPassword', type: 'string', label: '确认密码', required: true, validator: passwordValidator },
      { name: 'age', type: 'number', label: '年龄', required: true, help: '我们需要确定你的年龄' },
      { name: 'sex', type: 'string', label: '性别', required: true },
      { name: 'language', type: 'string', label: '语言', required: true, help: '超过两行的帮助信息超过两行的帮助信息超过两行的帮助信息' },
      { name: 'email', type: 'email', label: '邮箱', required: true },
      { name: 'homepage', type: 'url', label: '个人主页', required: true },
      { name: 'birth', type: 'date', label: '生日', required: true },
      { name: 'code', type: 'object', label: '代码描述', lovCode: 'LOV_CODE' },
    ],
  });

  render() {
    return (
      <Form record={this.ds.current} style={{ width: '4rem' }}>
        <TextField pattern="1[3-9]\d{9}" name="phone" />
        <Password name="password" />
        <Password name="confirmPassword" />
        <NumberField name="age" min={18} step={1} addonAfter="周岁" showHelp="tooltip" />
        <SelectBox name="sex">
          <Option value="M">男</Option>
          <Option value="F">女</Option>
        </SelectBox>
        <Select name="language">
          <Option value="zh-cn">简体中文</Option>
          <Option value="en-us">英语(美国)</Option>
          <Option value="ja-jp">日本語</Option>
        </Select>
        <EmailField name="email" />
        <UrlField name="homepage" />
        <DatePicker name="birth" />
        <Lov name="code" />
        <div>
          <Button type="submit">注册</Button>
          <Button type="reset" style={{ marginLeft: 8 }}>重置</Button>
        </div>
      </Form>
```

## 标签布局

不同标签布局展示。

```javascript
import ReactDOM from 'react-dom';
import React from 'react';
import {
  Form,
  TextField,
  Password,
  NumberField,
  EmailField,
  UrlField,
  DatePicker,
  Switch,
  CheckBox,
  Select,
  SelectBox,
  TextArea,
  CodeArea,
  Range,
  Icon,
  Button,
  Output,
} from 'choerodon-ui/pro';

const { Option } = Select;

function passwordValidator(value, name, form) {
  if (value !== form.getField('password').getValue()) {
    return '您两次输入的密码不一致，请重新输入';
  }
  return true;
}

const fixedLabelWidth = '60,70,90';

const App = () => {
  const [labelLayout, setLabelLayout] = React.useState('horizontal');
  const [labelWidth, setLabelWidth] = React.useState(fixedLabelWidth);
  const [labelAlign, setLabelAlign] = React.useState('right');
  const [useColon, setUseColon] = React.useState(true);
  const [showHelp, setShowHelp] = React.useState('label');
  const [
    separateSpacingHorizontal,
    setSeparateSpacingHorizontal,
  ] = React.useState(0);
  const [separateSpacingVertical, setSeparateSpacingVertical] = React.useState(
    0,
  );
  const [spacingType, setSpacingType] = React.useState('around');
  return (
    <>
      <Form
        columns={2}
        labelLayout="vertical"
        separateSpacing={{ width: 20, height: 20 }}
        spacingType="around"
      >
        <SelectBox
          label="labelLayout"
          value={labelLayout}
          onChange={setLabelLayout}
        >
```

## 浮动标签

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import {
  Form,
  CheckBox,
  TextField,
  Password,
  NumberField,
  EmailField,
  UrlField,
  DatePicker,
  Range,
  Select,
  SelectBox,
  Switch,
  TextArea,
  Button,
  Icon,
} from 'choerodon-ui/pro';

const { Option } = Select;

function passwordValidator(value, name, form) {
  if (value !== form.getField('password').getValue()) {
    return '您两次输入的密码不一致，请重新输入';
  }
  return true;
}

ReactDOM.render(
  <Form labelLayout="float" columns={3} header="Float Label">
    <TextField
      colSpan={3}
      label="手机号"
      pattern="1[3-9]\d{9}"
      name="phone"
      required
      placeholder="请输入手机号"
      addonBefore="+86"
      addonAfter="中国大陆"
    />
    <Password label="密码" name="password" required />
    <Password
      label="确认密码"
      name="confirmPassword"
      required
      validator={passwordValidator}
      help="请输入与左侧相同的密码"
      disabled
    />
    <NumberField
      rowSpan={2}
      label="年龄"
      name="age"
      min={18}
      step={1}
      required
    />
    <SelectBox label="性别" name="sex" required>
      <Option value="M">男</Option>
```

## 表单头

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Form, TextField, Password, NumberField, EmailField, UrlField, DatePicker, Select, SelectBox, Button } from 'choerodon-ui/pro';

const { Option } = Select;

function passwordValidator(value, name, form) {
  if (value !== form.getField('password').getValue()) {
    return '您两次输入的密码不一致，请重新输入';
  }
  return true;
}

ReactDOM.render(
  <Form header="Custom Header">
    <TextField label="手机号" pattern="1[3-9]\d{9}" name="phone" required clearButton />
    <Password label="密码" name="password" required />
    <Password label="确认密码" name="confirmPassword" required validator={passwordValidator} />
    <NumberField label="年龄" name="age" min={18} step={1} required />
    <SelectBox label="性别" name="sex" required>
      <Option value="M">男</Option>
      <Option value="F">女</Option>
    </SelectBox>
    <Select label="语言" name="language" required>
      <Option value="zh-cn">简体中文</Option>
      <Option value="en-us">英语(美国)</Option>
      <Option value="ja-jp">日本語</Option>
    </Select>
    <EmailField label="邮箱" name="email" required />
    <UrlField label="个人主页" name="homepage" required />
    <DatePicker label="生日" name="birth" required />
    <div>
      <Button type="submit">注册</Button>
      <Button type="reset" style={{ marginLeft: 8 }}>重置</Button>
    </div>
  </Form>,
  document.getElementById('container')
);
```

## 响应式

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import {
  Form,
  TextField,
  Password,
  NumberField,
  EmailField,
  UrlField,
  DatePicker,
  Select,
  SelectBox,
  Button,
} from 'choerodon-ui/pro';

const { Option } = Select;

ReactDOM.render(
  <Form
    columns={{ xs: 1, sm: 1, md: 2, lg: 3, xl: 4, xxl: 5 }}
    labelWidth={{ xs: 'auto', sm: 50, md: 50, lg: 100, xl: 100, xxl: 'auto' }}
    labelLayout={{ xs: 'vertical', sm: 'float', md: 'horizontal' }}
  >
    <TextField
      label="手机号"
      pattern="1[3-9]\d{9}"
      name="phone"
      required
      clearButton
      addonBefore="+86"
      addonAfter="中国大陆"
    />
    <Password label="密码" name="password" required />
    <Password
      label="确认密码"
```

## 禁用

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import {
  DataSet,
  Form,
  TextField,
  Password,
  NumberField,
  EmailField,
  UrlField,
  Lov,
  Switch,
  DatePicker,
  Select,
  SelectBox,
  Button,
  Menu,
  Dropdown,
  Icon,
} from 'choerodon-ui/pro';

const { Option } = Select;

function passwordValidator(value, name, form) {
  if (value !== form.getField('password').getValue()) {
    return '您两次输入的密码不一致，请重新输入';
  }
  return true;
}

const menu = (
  <Menu>
    <Menu.Item>
      <a target="_blank" rel="noopener noreferrer" href="https://choerodon.io/">
        1st menu item
      </a>
    </Menu.Item>
    <Menu.Item>
      <a
        target="_blank"
        rel="noopener noreferrer"
        href="https://choerodon.com.cn/"
      >
        2nd menu item
      </a>
    </Menu.Item>
    <Menu.Item>
      <a
        target="_blank"
        rel="noopener noreferrer"
        href="https://github.com/open-hand/choerodon-ui"
      >
        3rd menu item
      </a>
```

## 显示原始值

显示原始值。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import {
  DataSet,
  Form,
  TextField,
  NumberField,
  Password,
  EmailField,
  UrlField,
  DatePicker,
  Select,
  SelectBox,
  Switch,
  Lov,
  Button,
  Row,
  Col,
} from 'choerodon-ui/pro';

const { Option } = Select;

function passwordValidator(value, name, record) {
  if (value !== record.get('password')) {
    return '您两次输入的密码不一致，请重新输入';
  }
  return true;
}

class App extends React.Component {
  ds = new DataSet({
    data: [
      {
        phone: 1800000000,
        age: 18,
        sex: 'F',
        language: 'zh-cn',
        email: 'xxx@choerodon.io',
        homepage: 'https://choerodon.io',
        birth: '1984-11-22',
        code: 'HR.EMPLOYEE_GENDER',
        frozen: 'true',
      },
    ],
    fields: [
      {
        name: 'phone',
        type: 'string',
        label: '手机号',
        required: true,
        pattern: '^1[3-9]\\d{9}$',
      }, // /^1[3-9]\d{9}$/
      { name: 'password', type: 'string', label: '密码', required: true },
      {
        name: 'confirmPassword',
        type: 'string',
        label: '确认密码',
```

## Modal中使用浮动标签

Modal中使用浮动标签Form。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import {
  Form,
  CheckBox,
  TextField,
  Password,
  NumberField,
  EmailField,
  UrlField,
  DatePicker,
  Range,
  Select,
  SelectBox,
  Switch,
  TextArea,
  Button,
  Modal,
} from 'choerodon-ui/pro';

const { Option } = Select;

function passwordValidator(value, name, form) {
  if (value !== form.getField('password').getValue()) {
    return '您两次输入的密码不一致，请重新输入';
  }
  return true;
}
```

## 栅格布局

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import {
  DataSet,
  Form,
  TextField,
  NumberField,
  Password,
  EmailField,
  UrlField,
  DatePicker,
  Select,
  SelectBox,
  Switch,
  Lov,
  Button,
  Row,
  Col,
} from 'choerodon-ui/pro';
import { observer } from 'mobx-react';

const { Option } = Select;
const { FormVirtualGroup } = Form;

function passwordValidator(value, name, record) {
  if (value !== record.get('password')) {
    return '您两次输入的密码不一致，请重新输入';
  }
  return true;
}

@observer
class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      { name: 'phone', type: 'string', label: '手机号', required: true },
      { name: 'password', type: 'string', label: '密码', required: true },
      {
        name: 'confirmPassword',
        type: 'string',
        label: '确认密码',
        required: true,
        validator: passwordValidator,
      },
      {
        name: 'age',
        type: 'number',
        label: '年龄',
        required: true,
        help: '我们需要确定你的年龄',
      },
      { name: 'sex', type: 'string', label: '性别', required: true },
      {
        name: 'language',
        type: 'string',
        label: '语言',
        required: true,
        help: '超过两行的帮助信息超过两行的帮助信息超过两行的帮助信息',
```

## 输入框组合

输入框的组合展现。

## 非Form下使用：

## Form下使用：

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import {
  DataSet,
  Form,
  TextField,
  NumberField,
  DatePicker,
  Select,
  Button,
  Row,
  Col,
} from 'choerodon-ui/pro';

const { Option } = Select;
const { ItemGroup } = Form;

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      {
        name: 'phonePrefix',
        type: 'string',
        label: '手机区号',
        required: true,
      },
      {
        name: 'phone',
        type: 'string',
        label: '手机号',
        labelWidth: 150,
        required: true,
        pattern: '^1[3-9]\\d{9}$',
      },
      {
        name: 'ageLevel',
        type: 'string',
        label: '年龄阶段',
        required: true,
      },
      {
        name: 'age',
        type: 'number',
        label: '年龄',
        required: true,
        min: 18,
        step: 1,
        help: '我们需要确定你的年龄',
      },
```

## API

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| action | 表单提交请求地址，当设置了 dataSet 时，该属性无作用 | 类型string |
| method | 表单提交的 HTTP Method，可选值 GET \| POST | 类型string默认值POST |
| target | 表单提交的目标，当表单设置了设置 target 且没有 dataSet 时作浏览器默认提交，否则作 Ajax 提交 | 类型string |
| layout | 布局, 可选值： table \| none | 类型string默认值table版本1.4.0 |
| processParams | Ajax 提交时的参数回调 | 类型(event) => object |
| useColon | 是否使用冒号当开启时会在所有的label后面加上冒号, 在没有label时不显示。 | 类型boolean默认值false |
| requiredMarkAlign | 控制必输星号位置 | 类型left right默认值left版本1.6.3 |
| labelWidth | 内部控件的标签宽度。如果为数组则分别对应每列的标签宽度。数组长度不够列数，以默认值补全, 响应式参考Responsive, 如果为auto，则根据内部label最大长度来对齐所有label。设置 minWidth 或 maxWidth 时，table 布局样式为 auto | 类型number\| 'auto' ('auto' number)[] ({ minWidth?: number; maxWidth?: number }) object默认值全局配置labelWidth |
| labelAlign | 标签文字对齐方式，只在 labelLayout 为 horizontal 时起作用，可选值：left \| center \| right，响应式参考Responsive | 类型string object默认值right |
| labelLayout | 标签位置，可选值 horizontal \| vertical \| placeholder \| float \| none，响应式参考Responsive | 类型string object默认值horizontal |
| labelTooltip | 用 Tooltip 显示标签内容。可选值 'none'\|'always'\|'overflow' | 类型string默认值'none' |
| dataIndex | 对照 record 在 DataSet 中的 index | 类型number默认值ds.currentIndex |
| record | 对照 record，优先级高于 dataSet 和 dataIndex | 类型Record |
| columns | 列数，响应式参考Responsive | 类型number object默认值1 |
| pristine | 显示原始值 | 类型boolean默认值false |
| onSubmit | 提交回调 | 类型Function |
| onReset | 重置回调 | 类型Function |
| onSuccess | 提交成功回调 | 类型Function |
| onError | 提交失败回调 | 类型Function |
| separateSpacing | 切分单元格间隔，当label布局为默认值 horizontal 时候使用 padding 修改单元格横向间距可能需要结合 labelWidth 效果会更好 | 类型number [number, number {width:number,height:number} |
| spacingType | 间隔类型， 可选值 between\| around\| evenly | 类型SpacingType [SpacingType, SpacingType] {width:SpacingType,height:SpacingType}默认值between版本1.5.2 |
| fieldHighlightRenderer | 高亮渲染器 | 类型({ title, content, dataSet, record, name, className, style }, element) => ReactNode |
| showValidation | 校验信息提示方式 | 类型tooltip newLine版本1.4.4 |
| autoValidationLocate | 校验失败自动定位。如果多个组件的定位有冲突， 可以关闭自动定位， 通过手动调用 focus 方法来定位 | 类型boolean默认值true版本1.5.3 |
| labelWordBreak | 设置标签是否换行显示 (仅支持 labelWidth 为固定宽度) | 类型boolean版本1.6.5 |

更多属性请参考DataSetComponent。

### Form Layout

#### Form 子元素属性

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| rowSpan | 表单下控件跨越的行数 | 类型number默认值1 |
| colSpan | 表单下控件跨越的列数 | 类型number默认值1 |
| newLine | 另起新行 | 类型boolean |
| label | 标签 | 类型string ReactNode |
| name | 字段名。可获取 DataSet 的字段属性，如 label，require 等，一般用于控件外需要嵌套其他元素时使用。 | 类型string |
| labelWidth | 标签宽度。同列控件中标签宽度取最大设定值。子元素的 labelWidth 无法响应式。 | 类型number版本1.1.0 |
| useColon | 是否使用冒号当开启时会在所有的label后面加上冒号, 在没有label时不显示。 | 类型boolean默认值false |
| requiredMarkAlign | 控制必输星号位置 | 类型left right默认值left版本1.6.3 |
| hidden | 是否隐藏字段（依然会校验字段） | 类型boolean版本1.4.4 |
| labelWordBreak | 设置标签是否换行显示 (仅支持 labelWidth 为固定宽度) | 类型boolean版本1.6.5 |

#### Form.Item

| 属性名 | 说明 | 类型/版本 |
| --- | --- | --- |
| label | 标签 | 类型string ReactNode版本1.4.2 |
| name | 字段名。可获取 DataSet 的字段属性，如 label，require 等，一般用于控件外需要嵌套其他元素时使用。 | 类型string版本1.4.2 |
| labelWidth | 标签宽度。同列控件中标签宽度取最大设定值。子元素的 labelWidth 无法响应式。 | 类型number版本1.4.2 |
| labelTooltip | 用 Tooltip 显示标签内容。可选值 'none'\|'always'\|'overflow' | 类型string版本'none' |
| useColon | 是否使用冒号当开启时会在所有的label后面加上冒号, 在没有label时不显示。 | 类型boolean版本false |
| requiredMarkAlign | 控制必输星号位置 | 类型left right版本left |
| hidden | 是否隐藏字段（依然会校验字段） | 类型boolean |
| labelWordBreak | 设置标签是否换行显示 (仅支持 labelWidth 为固定宽度) | 类型boolean |

#### Form.ItemGroup

1.5.3 新增组件。

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| className | 自定义类名 | 类型string |
| style | 自定义样式 | 类型React.CSSProperties |
| label | 标签 | 类型string ReactNode |
| labelWidth | 标签宽度。同列控件中标签宽度取最大设定值。 | 类型number |
| labelTooltip | 用 Tooltip 显示标签内容。可选值 none \| always \| overflow | 类型string |
| help | 帮助信息(显示在label旁) | 类型string |
| required | 是否显示必填样式(不做校验) | 类型boolean |
| useColon | 是否使用冒号, 当开启时会在所有的 label 后面加上冒号, 并且必填的 * 号会被移到最前方, 无 label 时不显示。未设置时沿用Form的useColon属性 | 类型boolean |
| compact | 是否用紧凑模式 | 类型boolean |
| hidden | 是否隐藏字段（依然会校验字段） | 类型boolean |
| rowSpan | 表单下控件跨越的行数 | 类型number默认值1 |
| colSpan | 表单下控件跨越的列数 | 类型number默认值1 |
| newLine | 另起新行 | 类型boolean |
| labelWordBreak | 设置标签是否换行显示 (仅支持 labelWidth 为固定宽度) | 类型boolean |

### Form.FormVirtualGroup

当需要对 Form 的一些表单控件进行分组控制的时候可以使用，例如统一控制某些表单控件的显隐，此外，使用FormVirtualGroup可以统一对表单控件进行属性注入，例如统一的className等.注意，FormVirtualGroup组件本身不会产生实际的dom结果，其结果与去掉FormVirtualGroup然后将显隐控制等逐一写入表单控件中的写法完全一致，

### Form Responsive

响应式可设置参数 columns | labelWidth | labelAlign | labelLayout 为一个键值对。

键值可参考Responsive BreakPoints。
