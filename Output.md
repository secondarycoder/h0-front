---
source: hzero-dev-skill/references/llms.txt
file: Output.md
originalPath: doc\Output.md
---

# Output 文本展示

## 何时使用

单纯用于展示文本，常用在表单中。

## 代码演示

## 基本使用

基本使用，单纯用于展示文本。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Output } from 'choerodon-ui/pro';

ReactDOM.render(
  <Output value="hello" />,
  document.getElementById('container')
);
```

## 覆盖渲染

使用renderer属性覆盖默认渲染行为。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Output } from 'choerodon-ui/pro';

function rendererOne(param) {
  const { text } = param;
  return <span style={{ color: 'red' }}>{text}</span>;
}

ReactDOM.render(
  <Output value="hello" renderer={rendererOne} />,
  document.getElementById('container')
);
```

## 绑定数据源。

绑定数据源 DS，关联数据展示。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Output, Row, Col } from 'choerodon-ui/pro';

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      {
        name: 'first-name',
        type: 'string',
        defaultValue: 'Zhangsan',
        required: true,
      },
      {
        name: 'number',
        type: 'number',
        defaultValue: 18888.11,
        required: true,
        precision: 4,
        formatterOptions: { options: { useGrouping: false } },
      },
    ],
  });

  render() {
    return (
      <Row>
```

## 在表单中使用

表单绑定数据源，与其他字段混合使用。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import {
  DataSet,
  Form,
  Output,
  EmailField,
  NumberField,
  IntlField,
} from 'choerodon-ui/pro';

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    tlsUrl: '/dataset/user/languages',
    fields: [
      {
        name: 'first-name',
        type: 'intl',
        defaultValue: 'Zhangsan',
        required: true,
        label: '姓名',
      },
      {
        name: 'last-name',
        type: 'intl',
        defaultValue:
          '描述描述描述描述描述描述描述描述描述描述描述描述描述描述描述描述描述描述描述描述描述描述描述描述',
        required: true,
        label: '名称',
      },
      {
        name: 'phone',
        defaultValue: '15888888888',
        type: 'string',
        label: '手机号',
        required: true,
      },
      { name: 'age', defaultValue: 18, type: 'number', label: '年龄' },
      {
        name: 'sex',
        defaultValue: 'F',
        type: 'string',
        label: '性别',
        lookupCode: 'HR.EMPLOYEE_GENDER',
      },
```

## 多值

通过属性multiple设置为多值。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Output, Row, Col } from 'choerodon-ui/pro';

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      {
        name: 'user',
        type: 'string',
        label: '用户',
        defaultValue: 'Jack,Rose,Hugh',
        required: true,
        multiple: ',',
      },
    ],
  });

  render() {
    return (
      <Row gutter={10}>
        <Col span={12}>
          <span>绑定数据源：</span>
          <Output dataSet={this.ds} name="user" />
        </Col>
        <Col span={12}>
          <span>直接使用：</span>
```

## 范围值

通过属性range设置为范围值。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Output, Row, Col } from 'choerodon-ui/pro';

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      {
        name: 'user',
        type: 'string',
        label: '用户',
        defaultValue: [1, 10],
        required: true,
        range: true,
      },
    ],
  });

  render() {
    return (
      <Row gutter={10}>
        <Col span={12}>
          <span>绑定数据源：</span>
          <Output dataSet={this.ds} name="user" />
        </Col>
        <Col span={12}>
          <span>直接使用：</span>
          <Output range value={[20, 30]} />
        </Col>
        <Col span={24}>
```

## API

### Output

更多属性请参考FormField。
