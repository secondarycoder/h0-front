---
source: hzero-dev-skill/references/llms.txt
file: CheckBox.md
originalPath: doc\CheckBox.md
---

# CheckBox 多选框

## 何时使用

- 在一组可选项中进行多项选择时；
- 单独使用可以表示两种状态之间的切换，和 switch 类似。区别在于切换 switch 会直接触发状态改变，而 checkbox 一般用于状态标记，需要和提交操作配合。

## 代码演示

## 基本使用

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { CheckBox } from 'choerodon-ui/pro';

function handleChange(value, oldValue) {
  console.log('[basic]', value, '[oldValue]', oldValue);
}

const App = () => (
  <div>
    <CheckBox name="base" value="A" onChange={handleChange} defaultChecked>
      A
    </CheckBox>
    <CheckBox name="base" value="B" onChange={handleChange}>
      B
    </CheckBox>
    <CheckBox name="base" value="C" onChange={handleChange}>
      C
    </CheckBox>
    <CheckBox name="base" value="C" onChange={handleChange}>
      C
    </CheckBox>
  </div>
);

ReactDOM.render(<App />, document.getElementById('container'));
```

## 受控复选框

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { CheckBox } from 'choerodon-ui/pro';

class App extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      values: ['A'],
    };
  }

  handleChange = (value, oldValue) => {
    console.log('[controlled]', value, '[oldValues]', oldValue);
    const { values } = this.state;
    if (value) {
      values.push(value);
    } else {
      values.splice(values.indexOf(oldValue), 1);
    }
    console.log('checkedValues', values);
    this.setState({
      values,
    });
  };

  render() {
    const { values } = this.state;
```

## 绑定数据源

### dataSet

### Form label

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, CheckBox, Row, Col, Form } from 'choerodon-ui/pro';

function handleChange({ name, value, oldValue }) {
  console.log(`[dataset:${name}]`, value, '[oldValue]', oldValue);
}

const data = [
  {
    bind: 'A',
  },
];

class App extends React.Component {
  ds = new DataSet({
    fields: [
      { name: 'bind', multiple: true },
      { name: 'bind2', type: 'boolean', label: '是否开启' }, // 组件没有children会用label替代
      { name: 'bind3', type: 'boolean', trueValue: 'Y', falseValue: 'N' },
    ],
    data,
    events: {
      update: handleChange,
    },
  });

  render() {
```

## 只读

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { CheckBox, DataSet, Tooltip } from 'choerodon-ui/pro';

const data = [{ rd: 'C' }];

class App extends React.Component {
  ds = new DataSet({
    fields: [{ name: 'rd', readOnly: true }],
    data,
  });

  render() {
    return (
      <div>
        <Tooltip title="disabled">
          <CheckBox name="rd" disabled>
            A
          </CheckBox>
        </Tooltip>
        <CheckBox name="rd" readOnly>
          B
        </CheckBox>
        <CheckBox dataSet={this.ds} name="rd" value="C">
          C
        </CheckBox>
      </div>
    );
```

## 按钮显示效果

显示成按钮。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { CheckBox } from 'choerodon-ui/pro';

function handleChange(value, oldValue) {
  console.log('[button]', value, '[oldValue]', oldValue);
}

const App = () => (
  <div>
    <CheckBox
      mode="button"
      name="base"
      value="A"
      onChange={handleChange}
      defaultChecked
    >
      A
    </CheckBox>
    <CheckBox mode="button" name="base" value="B" onChange={handleChange}>
      B
    </CheckBox>
    <CheckBox mode="button" name="base" value="C" onChange={handleChange}>
      C
    </CheckBox>
  </div>
);
```

## API

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| unCheckedValue | 未选中时的值 | 类型any |
| unCheckedChildren | 非选中时的内容 | 类型string ReactNode |
| indeterminate | 中间状态 | 类型boolean默认值false |

更多属性请参考Radio。
