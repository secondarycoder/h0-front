---
source: hzero-dev-skill/references/llms.txt
file: NumberField.md
originalPath: doc\NumberField.md
---

# NumberField 数字输入框

通过鼠标或键盘，输入范围内的数值。

## 何时使用

当需要获取标准数值时。

如果要输入保留两位小数格式的金额，请使用Currency组件。

## 代码演示

## 基本使用

#### 限制输入整数，步距为 1

#### 步距为 2

#### 精确两位小数

#### 小数步距，且限制最大、最小值

#### 小数步距，且限制最小值

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { NumberField, Row, Col } from 'choerodon-ui/pro';

function log(value) {
  console.log(value);
}

ReactDOM.render(
  <div>
    <Row style={{ marginBottom: 10 }} gutter={10}>
      <Col span={12}>
        <h4>限制输入整数，步距为 1</h4>
        <NumberField
          placeholder="请输入整数"
          precision={0}
          step={1}
          onChange={log}
        />
      </Col>
    </Row>
    <Row style={{ marginBottom: 10 }} gutter={10}>
      <Col span={12}>
        <h4>步距为 2</h4>
        <NumberField
          placeholder="请输入整数"
          precision={0}
          step={2}
          onChange={log}
        />
      </Col>
      <Col span={12}>
        <h4>精确两位小数</h4>
        <NumberField placeholder="精确两位小数" precision={2} min={0} />
      </Col>
    </Row>
```

## 受控数字输入框

受控数字输入框

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { NumberField } from 'choerodon-ui/pro';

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
    return <NumberField value={this.state.value} onChange={this.handleChange} onInput={this.handleInput} />;
  }
}
```

## 数据源

绑定数据源。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, NumberField } from 'choerodon-ui/pro';

function handleDataSetChange({ record, name, value, oldValue }) {
  console.log('[dataset newValue]', value, '[oldValue]', oldValue, `[record.get('${name}')]`, record.get(name));
}

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      { name: 'age', type: 'number', defaultValue: 100000000000000, required: true },
    ],
    events: {
      update: handleDataSetChange,
    },
  });

  render() {
    return <NumberField dataSet={this.ds} name="age" />;
  }
}

ReactDOM.render(
  <App />,
  document.getElementById('container')
);
```

## 最大最小值

指定最大最小值。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, NumberField, Row, Col } from 'choerodon-ui/pro';
import moment from 'moment';

function filterDate(currentDate) {
  const dayInWeek = currentDate.get('d');
  return dayInWeek !== 0 && dayInWeek !== 1;
}

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      { name: 'start', type: 'number', max: 'end', step: 1 },
      { name: 'end', type: 'number', min: 'start', step: 1 },
    ],
  });

  render() {
    return (
      <Row gutter={10}>
        <Col span={6}>
          <NumberField dataSet={this.ds} name="start" placeholder="start" />
        </Col>
        <Col span={6}>
          <NumberField dataSet={this.ds} name="end" placeholder="end" />
        </Col>
```

## 范围


```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, NumberField, Row, Col } from 'choerodon-ui/pro';

function handleDataSetChange({ value, oldValue }) {
  console.log('[range dataset newValue]', value, '[oldValue]', oldValue);
}

function handleChange(value, oldValue) {
  console.log('[range newValue]', value, '[oldValue]', oldValue);
}

function rangeValidator(value, name) {
  console.log(`[validation ${name} value]`, value);
  return true;
}

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      {
        name: 'number1',
        type: 'number',
        range: ['start', 'end'],
        defaultValue: { start: 0, end: 4 },
        required: true,
        min: 1,
        max: 10,
        step: 1,
        validator: rangeValidator,
      },
      {
        name: 'number2',
        type: 'number',
        range: true,
        defaultValue: [0, 4],
```

## 多值

通过属性multiple设置为多值。



```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, NumberField, Row, Col } from 'choerodon-ui/pro';

function handleChange(value, oldValue) {
  console.log('[multiple]', value, '[oldValue]', oldValue);
}

function handleDataSetChange({ record, name, value, oldValue }) {
  console.log('[dataset multiple]', value, '[oldValue]', oldValue, `[record.get('${name}')]`, record.get(name));
}

const data = [{
  user: [31],
}];

class App extends React.Component {
  ds = new DataSet({
    data,
    fields: [
      { name: 'size', type: 'number', label: '尺码', multiple: true, step: 1, max: 10, min: 5, required: true },
    ],
    events: {
      update: handleDataSetChange,
    },
  });

  render() {
```

## 大数字

支持大数字。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, NumberField, Form } from 'choerodon-ui/pro';
import BigNumber from 'bignumber.js';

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

function handleChange(value, oldValue) {
  console.log('[range newValue]', value, '[oldValue]', oldValue);
}

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      {
        name: 'age',
        type: 'number',
        required: true,
        max: '12345678901234567890123456',
        min: '-12345678901234567890123456',
        defaultValue: '123456789012345678.213123',
        formatterOptions: {
```

## 数值补零显示

开启全局配置，数值在输入和显示时根据precision补零显示，真实值不受影响。（当前页面设置了 precision 属性的组件都会受全局配置影响，数值都会补零显示）


```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, NumberField, Row, Col } from 'choerodon-ui/pro';
import { configure, Divider } from 'choerodon-ui';

configure({
  // 开启补零显示，不影响真实值
  useZeroFilledDecimal: true,
});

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
      { name: 'age', type: 'number', precision: 3 },
      { name: 'ageRange', type: 'number', precision: 2, range: true },
      { name: 'ageMultiple', type: 'number', precision: 2, multiple: true },
    ],
    events: {
      update: handleDataSetChange,
    },
  });

  render() {
    return (
      <Row gutter={10}>
```

## API

### NumberField

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| min | 最小值 | 类型BigNumber.Value默认值Infinity |
| max | 最大值 | 类型BigNumber.Value默认值-Infinity |
| step | 步距 | 类型BigNumber.Value |
| nonStrictStep | 非严格步距，在非严格步距下，允许输入值不为步距的倍数加上最小值，也允许在设置整数步距的情况下输入小数 | 类型boolean默认值false |
| longPressPlus | 长按累加开关 | 类型boolean默认值true |
| formatter | 格式器,默认值为static的format。设置 stringMode 时，默认值为static的bigNumberFormat | 类型FormatNumberFunc: (value: string, lang: options: Intl.NumberFormatOptions) => string |
| formatterOptions | 格式器参数,可以与全局值以及默认值进行合并,默认值参考 | 类型FormatNumberFuncOptions: lang?: string, options?: Intl.NumberFormatOptions |
| precision | 转换小数点位数 | 类型number版本1.3.0 |
| numberGrouping | 千分位分组显示 | 类型boolean默认值true版本1.3.0 |
| keyboard | 是否启用UP DOWN键盘事件 | 类型boolean默认值true版本1.5.0 |

更多属性请参考TextField。

### Static method

| 名称 | 说明 | 属性名 |
| --- | --- | --- |
| format(value, lang, options) | 数字格式化 | 属性名value- number BigNumberlang- 语言代码options- 详见Intl.NumberFormatOptions |

组件库使用外部库bignumber.js实现大数字，具体使用参见文档大数字支持。
