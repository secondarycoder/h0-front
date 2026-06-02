---
source: hzero-dev-skill/references/llms.txt
file: Radio.md
originalPath: doc\Radio.md
---

# Radio 单选框

单选框表单控件。

## 何时使用

- 用于在多个备选项中选中单个状态。
- 和 Select 的区别是，Radio 所有选项默认可见，方便用户在比较中选择，因此选项不宜过多。

## 代码演示

## 基本使用

请确保Radio具有相同的name属性以实现单选功能。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Radio } from 'choerodon-ui/pro';

function handleChange(value) {
  console.log('[basic]', value);
  document.addEventListener(
    'click',
    {
      handleEvent(e) {
        console.log(e);
      },
    },
    { capture: false, once: true },
  );
}

ReactDOM.render(
  <form>
    <Radio name="base" value="A" onChange={handleChange} defaultChecked>
      A
    </Radio>
    <Radio name="base" value="B" onChange={handleChange}>
      B
    </Radio>
    <Radio name="base" value="C" onChange={handleChange}>
      C
    </Radio>
```

## 受控单选框

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Radio } from 'choerodon-ui/pro';

class App extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      value: 'A',
    };
  }

  handleChange = (value) => {
    console.log('[controlled]', value, '[oldValue]', this.state.value);
    this.setState({
      value,
    });
  };

  render() {
    const { value } = this.state;
    return (
      <form>
        <Radio
          name="controlled"
          value="A"
          checked={value === 'A'}
          onChange={this.handleChange}
```

## 绑定数据源

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Radio } from 'choerodon-ui/pro';

function handleDataSetChange({ value, oldValue }) {
  console.log('[dataset newValue]', value, '[oldValue]', oldValue);
}

const data = [{ bind: 'A' }];

class App extends React.Component {
  ds = new DataSet({
    data,
    fields: [{ name: 'bind' }],
    events: {
      update: handleDataSetChange,
    },
  });

  render() {
    return (
      <form>
        <Radio dataSet={this.ds} name="bind" value="A">
          A
        </Radio>
        <Radio dataSet={this.ds} name="bind" value="B">
          B
        </Radio>
```

## 只读

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Radio, DataSet } from 'choerodon-ui/pro';

const data = [{ rd: 'C' }];

class App extends React.Component {
  ds = new DataSet({
    data,
    fields: [{ name: 'rd', readOnly: true }],
  });

  render() {
    return (
      <form>
        <Radio dataSet={this.ds} name="rd" disabled>
          A
        </Radio>
        <Radio dataSet={this.ds} name="rd" readOnly>
          B
        </Radio>
        <Radio dataSet={this.ds} name="rd" value="C">
          C
        </Radio>
      </form>
    );
  }
}
```

## 按钮显示效果

显示成按钮。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Radio } from 'choerodon-ui/pro';

function handleChange(value, oldValue) {
  console.log('[button]', value, '[oldValue]', oldValue);
}

ReactDOM.render(
  <form>
    <Radio
      mode="button"
      name="base"
      value="A"
      onChange={handleChange}
      defaultChecked
    >
      A
    </Radio>
    <Radio mode="button" name="base" value="B" onChange={handleChange}>
      B
    </Radio>
    <Radio mode="button" name="base" value="C" onChange={handleChange}>
      C
    </Radio>
  </form>,
  document.getElementById('container'),
);
```

## API

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| checked | <受控>是否选中 | 类型boolean |
| defaultChecked | 初始是否选中 | 类型boolean默认值false |
| mode | 显示模式，可选值：box \| button | 类型string默认值box |

更多属性请参考Field。
