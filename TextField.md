---
source: hzero-dev-skill/references/llms.txt
file: TextField.md
originalPath: doc\TextField.md
---

# TextField 文本输入框

文本输入框。

## 何时使用

- 需要用户输入表单域内容时。
- 提供组合型输入框，带搜索的输入框，限制输入配置等。

## 代码演示

## 基本使用

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { TextField, Row, Col, Tooltip } from 'choerodon-ui/pro';

function log(value) {
  console.log('[basic]', value);
}

ReactDOM.render(
  <Row gutter={10}>
    <Col span={8}>
      <TextField placeholder="请输入" onChange={log} />
    </Col>
    <Col span={8}>
      <TextField
        placeholder="清除按钮"
        defaultValue="点击清除"
        clearButton
        onChange={log}
      />
    </Col>
    <Col span={8}>
      <Tooltip title="disabled">
        <TextField value="不可用" disabled />
      </Tooltip>
    </Col>
  </Row>,
  document.getElementById('container'),
```

## 受控输入框

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { TextField } from 'choerodon-ui/pro';

class App extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      value: 'default',
    };
  }

  handleChange = (value, oldValue) => {
    console.log('[newValue]', value, '[oldValue]', oldValue);
    this.setState({
      value,
    });
  }

  handleInput = (e) => {
    console.log('[input]', e.target.value);
  }

  render() {
    return <TextField value={this.state.value} onChange={this.handleChange} onInput={this.handleInput} />;
  }
}
```

## 数据源

绑定数据源。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, TextField } from 'choerodon-ui/pro';

function handleDataSetChange({ record, name, value, oldValue }) {
  console.log(
    '[dataset newValue]',
    value,
    '[oldValue]',
    oldValue,
    `[record.get('${name}')]`,
    record.get(name),
  );
}

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      {
        name: 'first-name',
        type: 'string',
        defaultValue: 'Zhangsan',
        readOnly: true,
      },
    ],
    events: {
      update: handleDataSetChange,
```

## Format

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, TextField, Row, Col } from 'choerodon-ui/pro';

function handleDataSetChange({ record, name, value, oldValue }) {
  console.log(
    '[dataset newValue]',
    value,
    '[oldValue]',
    oldValue,
    `[record.get('${name}')]`,
    record.get(name),
  );
}

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      {
        name: 'first-name',
        type: 'string',
        defaultValue: 'zhangsan',
        required: true,
        format: 'uppercase',
      },
      {
        name: 'middle-name',
```

## 只读

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, TextField, Row, Col, Button } from 'choerodon-ui/pro';

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [{ name: 'bind', readOnly: true, defaultValue: 'zhangsan' }],
  });

  handleClick = () => {
    this.ds.getField('bind').readOnly = false;
  };

  render() {
    return (
      <Row gutter={10}>
        <Col span="12">
          <TextField placeholder="只读" readOnly />
        </Col>
        <Col span="6">
          <TextField
            dataSet={this.ds}
            name="bind"
            placeholder="DataSet限定只读"
            clearButton
          />
        </Col>
```

## 数据索引

使用dataIndex进行指定数据所在数据源的索引，默认取数据源的当前索引。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, TextField, Row, Col } from 'choerodon-ui/pro';

const data = [
  { bind: 'data1' },
  { bind: 'data2' },
  { bind: 'data3' },
];

class App extends React.Component {
  ds = new DataSet({
    fields: [
      { name: 'bind' },
    ],
    data,
  });

  render() {
    return (
      <Row gutter={10}>
        <Col span="8">
          <TextField dataSet={this.ds} name="bind" dataIndex={0} />
        </Col>
        <Col span="8">
          <TextField dataSet={this.ds} name="bind" dataIndex={1} />
        </Col>
        <Col span="8">
```

## 前后缀

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { TextField, Row, Col, Icon } from 'choerodon-ui/pro';

ReactDOM.render(
  <Row gutter={10}>
    <Col span={12}>
      <TextField placeholder="前缀" prefix={<Icon type="person" />} />
    </Col>
    <Col span={12}>
      <TextField placeholder="后缀" suffix={<Icon type="person" />} />
    </Col>
  </Row>,
  document.getElementById('container')
);
```

## 多值

通过属性multiple设置为多值。


- wu

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, TextField, Row, Col } from 'choerodon-ui/pro';

function handleChange(value, oldValue) {
  console.log('[multiple]', value, '[oldValue]', oldValue);
}

function handleDataSetChange({ record, name, value, oldValue }) {
  console.log('[dataset multiple]', value, '[oldValue]', oldValue, `[record.get('${name}')]`, record.get(name));
}

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      { name: 'user', type: 'string', label: '用户', defaultValue: '', required: true, multiple: ',' },
    ],
    events: {
      update: handleDataSetChange,
    },
  });

  render() {
    return (
      <Row gutter={10}>
        <Col span={12}>
          <TextField dataSet={this.ds} name="user" placeholder="数据源多选" />
```

## 渲染器

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, TextField, Icon, Row, Col } from 'choerodon-ui/pro';

function valueRenderer({ value }) {
  return `${value}个`;
}

function colorRenderer({ text }) {
  return <span style={{ color: 'red' }}>{text}</span>;
}

class App extends React.Component {
  ds = new DataSet({
    data: [{ count: '30' }],
    fields: [{ name: 'count' }],
  });

  render() {
    return (
      <Row gutter={10}>
        <Col span="12">
          <TextField value="50" renderer={valueRenderer} />
        </Col>
        <Col span="12">
          <TextField
            dataSet={this.ds}
            name="count"
```

## 限制输入

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { TextField } from 'choerodon-ui/pro';

ReactDOM.render(
  <TextField placeholder="限制数字" restrict="0-9" />,
  document.getElementById('container')
);
```

## 清除-后缀-长度

各种后缀元素组合场景展示，特殊应用下需要自定义样式进行适配。

#### 清除按钮：

#### 文字后缀：

#### 展示长度信息：

#### 文字后缀 & 长度：

#### 清除 & 长度：

#### 清除 & Icon 后缀：

#### 清除 & Icon 后缀 & 长度：

#### 清除 & Icon onClick 后缀 & 长度：

#### 清除 & onClick 后缀：

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { TextField, Row, Col, Icon, Button } from 'choerodon-ui/pro';

function handleCustom() {
  console.log('handleCustom');
}

// <style>
// .custom-suffix-button label .c7n-pro-input-suffix {
//   height: 28px;
// }
// .custom-suffix-text label .c7n-pro-input-suffix {
//   line-height: 20px;
// }
// </style>

const App = () => {
  return (
    <div>
      <Row gutter={10}>
        <Col span={8}>
          <h4>清除按钮：</h4>
          <TextField
            defaultValue="clearButton-clearButton-clearButton"
            clearButton
          />
        </Col>
        <Col span={8}>
          <h4>文字后缀：</h4>
          <TextField
            // custom-suffix-text 用户自定义类名，适配后缀样式
            className="custom-suffix-text"
            defaultValue="suffix-suffix-suffix-suffix-suffix"
            suffix="文字后缀"
          />
        </Col>
```

## API

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| placeholder | 占位词。当为 range 时，可以设定两个占位词 | 类型string string[] |
| prefix | 前缀，一般用于放置图标 | 类型ReactNode |
| suffix | 后缀，一般用于放置图标 | 类型ReactNode |
| clearButton | 是否显示清除按钮 | 类型boolean默认值false |
| minLength | 最小长度 | 类型number |
| maxLength | 最大长度 | 类型number |
| pattern | 正则校验 | 类型string RegExp |
| autoComplete | 自动完成，可选值：on \| off | 类型string默认值off |
| addonBefore | 设置前置标签 | 类型string ReactNode |
| addonAfter | 设置后置标签 | 类型string ReactNode |
| addonBeforeStyle | 设置前置标签样式 | 类型CSSProperties |
| addonAfterStyle | 设置后置标签样式 | 类型CSSProperties |
| restrict | 限制可输入的字符 | 类型string RegExp |
| valueChangeAction | 触发值变更的动作, 可选值：blur \| input | 类型blur版本1.1.0 |
| wait | 设置值变更间隔时间，只有在 valueChangeAction 为 input 时起作用 | 类型number版本1.1.0 |
| waitType | 设置值变更间隔类型，可选值：throttle \| debounce | 类型string默认值debounce版本1.1.0 |
| showLengthInfo | 是否显示长度信息 | 类型boolean版本1.4.0 |
| border | 是否显示边框 | 类型boolean默认值true版本1.4.4 |
| isFlat | 自动宽度模式 | 类型boolean默认值false版本1.4.5 |

更多属性请参考FormField。
