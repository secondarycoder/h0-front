---
source: hzero-dev-skill/references/llms.txt
file: Range.md
originalPath: doc\Range.md
---

# Range 滑块

滑动型输入器，展示当前值和可选范围。

## 何时使用

当用户需要在数值区间/自定义区间内进行选择时，可为连续或离散值。

## 代码演示

## 基本使用

带有 range 控件的数字字段。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';

import { Range } from 'choerodon-ui/pro';

ReactDOM.render(
  <div style={{ height: '.4rem' }}>
    <Range min={0} max={1} step={0.01} />
    <Range
      style={{ margin: '0.2rem 0 0 0' }}
      value={20}
      min={0}
      max={100}
      step={5}
      disabled
    />
  </div>,
  document.getElementById('container'),
);
```

## 受控

```javascript
import React from 'react';
import ReactDOM from 'react-dom';

import { Range, TextField, Row, Col } from 'choerodon-ui/pro';

class App extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      value: 30,
    };
  }

  handleChange = (value) => {
    this.setState({
      value,
    });
  };

  render() {
    return (
      <Row>
        <Col span={4}>
          <TextField value={this.state.value} />
        </Col>
        <Col span={20}>
          <Range
            onChange={this.handleChange}
            value={this.state.value}
            name="range"
```

## 绑定数据源

绑定数据源。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';

import { DataSet, Range } from 'choerodon-ui/pro';

function handleDataSetChange({ value, oldValue }) {
  console.log('[dataset]', value, '[oldValue]', oldValue);
}

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      { name: 'range', defaultValue: 20, min: 10, max: 100, step: 1 },
    ],
    events: {
      update: handleDataSetChange,
    },
  });

  render() {
    return <Range dataSet={this.ds} name="range" />;
  }
}

ReactDOM.render(
  <App />,
```

## 垂直

垂直方向的 Range，需配置滑块组件或包裹容器自身高度样式。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Range, Row, Col } from 'choerodon-ui/pro';

ReactDOM.render(
  <>
    <Row>
      <Col span={1}>
        <div style={{ height: 200 }}>
          <Range vertical min={0} max={100} step={5} defaultValue={30} />
        </div>
      </Col>
      <Col span={1}>
        <Range
          vertical
          style={{ height: 200 }}
          min={0}
          max={100}
          step={5}
          defaultValue={60}
        />
      </Col>
    </Row>
  </>,
  document.getElementById('container'),
);
```

## 设置标签

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Range } from 'choerodon-ui/pro';

function handleDataSetChange({ value, oldValue }) {
  console.log('[dataset]', value, '[oldValue]', oldValue);
}

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [{ name: 'range', defaultValue: 20, min: 10, max: 100, step: 1 }],
    events: {
      update: handleDataSetChange,
    },
  });

  render() {
    return (
      <div style={{ display: 'flex', flexDirection: 'column' }}>
        <div style={{ width: '90%' }}>
          <Range
            dataSet={this.ds}
            name="range"
            tipFormatter={(value) => `${value}%`}
            marks={{
              25: '当前进度 25%',
              50: '当前进度 50%',
              100: '当前进度 100%',
              60: '当前进度 60%',
              65: '当前进度 65%',
            }}
          />
        </div>
        <div style={{ height: 200, margin: '100px 0 0 100px' }}>
          <Range
            dataSet={this.ds}
            vertical
            name="range"
            tipFormatter={(value) => `${value}%`}
            marks={{
              25: '温度 25℃',
              40: '温度 40℃',
              100: '温度 100℃',
```

## API

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| defaultValue | 设置初始取值。当range为false时，使用number，否则用[number, number] | 类型number\|number[]默认值0 or [0, 0]版本1.5.0-beta.0 |
| disabled | 值为true时，滑块为禁用状态 | 类型boolean默认值false版本1.5.0-beta.0 |
| dots | 是否只能拖拽到刻度上 | 类型boolean默认值false版本1.5.0-beta.0 |
| included | marks不为空对象时有效，值为 true 时表示值为包含关系，false 表示并列 | 类型boolean默认值true版本1.5.0-beta.0 |
| marks | 刻度标记，key 的类型必须为number且取值在闭区间 [min, max] 内，每个标签可以单独设置样式 | 类型object默认值{ number: string\|ReactNode or style: object, label: }版本1.5.0-beta.0 |
| max | 最大值 | 类型number默认值100 |
| min | 最小值 | 类型number默认值0 |
| step | 步长，取值必须大于 0，并且可被 (max - min) 整除 | 类型number默认值1 |
| vertical | 是否垂直 | 类型boolean默认值false |
| range | 双滑块模式 | 类型boolean默认值false版本1.5.0-beta.0 |
| tipFormatter | Slider 会把当前值传给tipFormatter，并在 Tooltip 中显示tipFormatter的返回值，若为 null，则隐藏 Tooltip。 | 类型Function\|null默认值IDENTITY版本1.5.0-beta.0 |
| tooltipVisible | 值为 true 时，Tooltip 将会始终显示；否则始终不显示，哪怕在拖拽及移入时 | 类型boolean默认值true版本1.5.3 |
| value | 设置当前取值。当range为false时，使用number，否则用[number, number] | 类型number\|number[]版本1.5.0-beta.0 |
| onAfterChange | 与onmouseup触发时机一致，把当前值作为参数传入。 | 类型Function(value)版本1.5.0-beta.0 |
| onChange | 当 Slider 的值发生改变时，会触发 onChange 事件，并把改变后的值作为参数传入。 | 类型Function(value)版本1.5.0-beta.0 |

更多属性请参考FormField。
