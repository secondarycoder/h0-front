---
source: hzero-dev-skill/references/llms.txt
file: Currency.md
originalPath: doc\Currency.md
---

# Currency 货币输入框

货币输入框。

## 何时使用

当用户需要输入货币类型值时。

## 代码演示

## 基本使用

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Currency, Row, Col } from 'choerodon-ui/pro';

ReactDOM.render(
  <div>
    <Row gutter={10}>
      <Col span={8}>
        <Currency defaultValue={123456.789} />
      </Col>
      <Col span={8}>
        <Currency currency="CNY" defaultValue={123456.789} precision={3} />
      </Col>
      <Col span={8}>
        <Currency currency="EUR" lang="de-DE" defaultValue={123456.789} />
      </Col>
    </Row>
  </div>,
  document.getElementById('container'),
);
```

## 受控货币输入框

受控货币输入框

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Currency } from 'choerodon-ui/pro';

class App extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      value: 100,
    };
  }

  handleChange = (value, oldValue) => {
    console.log('[newValue]', value, '[oldValue]', oldValue);
    this.setState({
      value,
    });
  }

  render() {
    return <Currency value={this.state.value} onChange={this.handleChange} />;
  }
}

ReactDOM.render(
  <App />,
  document.getElementById('container')
);
```

## 数据源

绑定数据源。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Currency } from 'choerodon-ui/pro';

function handleDataSetChange({ record, name, value, oldValue }) {
  console.log('[dataset newValue]', value, '[oldValue]', oldValue, `[record.get('${name}')]`, record.get(name));
}

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      { name: 'money', type: 'number', defaultValue: 100000000000000, required: true, currency: 'USD' },
    ],
    events: {
      update: handleDataSetChange,
    },
  });

  render() {
    return <Currency dataSet={this.ds} name="money" />;
  }
}

ReactDOM.render(
  <App />,
  document.getElementById('container')
);
```

## 精度控制

根据字段值，控制值显示及精度。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Currency, NumberField, Row, Col } from 'choerodon-ui/pro';

function handleDataSetChange({ record, name, value, oldValue }) {
  console.log('[dataset newValue]', value, '[oldValue]', oldValue, `[record.get('${name}')]`, record.get(name));
}

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      { name: 'precision', type: 'number', defaultValue: 4, min: 0, max: 100 },
      { name: 'money', type: 'number', defaultValue: 1000000.123, required: true },
    ],
    events: {
      update: handleDataSetChange,
    },
  });

  render() {
    return (
      <Row gutter={10}>
        <Col span="12">
          <NumberField placeholder="精度" dataSet={this.ds} name="precision" />
        </Col>
        <Col span="12">
          <Currency 
            dataSet={this.ds} 
            name="money" 
            renderer={({ value, record }) => {
```

## 字符串模式

字符串模式, 支持大数据。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Currency, Row, Col } from 'choerodon-ui/pro';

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
        type: 'bigNumber',
        step: 2,
        required: true,
        max: '12345678901234567890123456',
        min: '-12345678901234567890123456',
        defaultValue: '123456789012345678',
```

## 数值补零显示

未设置precision属性时，小数位数显示受 currency 和 lang 属性影响，默认显示 2 位小数，输入时为真实值。还可以设置 NumberFormatOptions 来控制小数显示位数。开启补零全局配置后，数值在输入和显示时根据precision补零显示，真实值不受影响。（当前页面设置了 precision 属性的组件都会受全局配置影响，数值都会补零显示）

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Currency, Row, Col } from 'choerodon-ui/pro';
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
      { name: 'money', type: 'number', defaultValue: 123.123, currency: 'CNY' },
      {
        name: 'moneyPrecision',
        type: 'number',
        defaultValue: 123.123,
        currency: 'CNY',
        precision: 2,
      },
```

## API

### Currency

| 属性名 | 说明 | 类型 |
| --- | --- | --- |
| currency | 货币代码，详见Current currency & funds code list. | 类型string |

更多属性请参考NumberField。

### Static method

| 名称 | 说明 | 属性名 |
| --- | --- | --- |
| format(value, lang, options) | 货币格式化 | 属性名value 数值 lang 语言代码 options 详见Intl.NumberFormatOptions |
| bigNumberFormat(value, lang, options, bigNumberTarget) | stringMode 字符串格式化(组件为Currency时,bigNumberTarget传入currency) | 属性名value- 字符串lang- 语言代码options- 详见Intl.NumberFormatOptions-BigNumberTarget可选值：currency\|number-field |
