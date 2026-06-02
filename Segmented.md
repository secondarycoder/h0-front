---
source: hzero-dev-skill/references/llms.txt
file: Segmented.md
originalPath: doc\Segmented.md
---

# Segmented 分段控制器

分段控制器。

## 何时使用

- 用于展示多个选项并允许用户选择其中单个选项；
- 当切换选中选项时，关联区域的内容会发生变化。

## 代码演示

## 基本使用

```javascript
import React, { PureComponent } from 'react';
import ReactDOM from 'react-dom';
import { Segmented } from 'choerodon-ui/pro';

const { Option } = Segmented;

function handleChange(value, oldValue) {
  console.log('[basic new]', value, '[basic old]', oldValue);
}

class App extends PureComponent {
  render() {
    return (
      <div>
        <Segmented onChange={handleChange}>
          <Option value="react">React</Option>
          <Option value="angular">Augular</Option>
          <Option value="vue">Vue</Option>
        </Segmented>
        <br />
        <Segmented onChange={handleChange} vertical>
          <Option value="react">React</Option>
          <Option value="angular">Augular</Option>
          <Option value="vue">Vue</Option>
        </Segmented>
      </div>
    );
  }
}

ReactDOM.render(<App />, document.getElementById('container'));
```

## 受控模式

这是 react 框架

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Segmented } from 'choerodon-ui/pro';

const { Option } = Segmented;

class App extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      value: 'wu',
    };
  }

  handleChange = (value, oldValue) => {
    console.log('[constrolled]', 'newValue', value, '[oldValue]', oldValue);
    this.setState({
      value,
    });
  };

  render() {
    const { value } = this.state;
    return (
      <div>
        <Segmented value={value} onChange={this.handleChange}>
          <Option value="react">React</Option>
          <Option value="angular">Augular</Option>
          <Option value="vue">Vue</Option>
        </Segmented>
        <p
          style={{
```

## 绑定数据源

绑定数据源。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Segmented } from 'choerodon-ui/pro';

function handleDataSetChange({ record, name, value, oldValue }) {
  console.log(
    '[dataset newValue]',
    value,
    '[oldValue]',
    oldValue,
    '[record.get(name)]',
    record.get(name),
  );
  console.log(record.toJSONData());
}

const optionData = [
  { text: 'Jack', value: 'jack' },
  { text: 'Huazhen', value: 'huazhen' },
  { text: 'Lucy', value: 'lucy' },
  { text: 'Niu', value: 'jiaqin' },
  { text: 'Shao', value: 'shao' },
];

const data = [
  {
    'first-name': 'lucy',
```

## 过滤

通过属性 optionsFilter 过滤选项。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Segmented } from 'choerodon-ui/pro';

const { Option } = Segmented;

function handleChange(value, oldValue) {
  console.log('[filter new]', value, '[filter old]', oldValue);
}

class App extends React.Component {
  optionsFilter = (record) => {
    return record.get('value') !== 'angular';
  };

  render() {
    return (
      <Segmented onChange={handleChange} optionsFilter={this.optionsFilter}>
        <Option value="react">React</Option>
        <Option value="angular">Augular</Option>
        <Option value="vue">Vue</Option>
      </Segmented>
    );
  }
}

ReactDOM.render(<App />, document.getElementById('container'));
```

## optionRenderer 输入属性

使用 optionRenderer 属性。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Segmented, Tooltip, Icon } from 'choerodon-ui/pro';

const { Option } = Segmented;

function handleChange(value, oldValue) {
  console.log('[optionRenderer new]', value, '[optionRenderer old]', oldValue);
}

class App extends React.Component {
  renderer = ({ text }) => {
    return (
      <div
        style={{
          width: '100%',
          display: 'flex',
          alignItems: 'center',
          justifyContent: 'center',
        }}
      >
        {text && <Icon type="flag-o" />} {text}
      </div>
    );
  };

  optionRenderer = ({ text }) => {
    return (
      <Tooltip title={text} placement="top">
        {this.renderer({ text })}
      </Tooltip>
    );
```

## 适应父级宽度

适应父级宽度。

```javascript
import React, { PureComponent } from 'react';
import ReactDOM from 'react-dom';
import { Segmented } from 'choerodon-ui/pro';

const { Option } = Segmented;

function handleChange(value, oldValue) {
  console.log('[fullWidth new]', value, '[fullWidth old]', oldValue);
}

class App extends PureComponent {
  render() {
    return (
      <div>
        <Segmented onChange={handleChange} fullWidth>
          <Option value="react">React</Option>
          <Option value="angular">Augular</Option>
          <Option value="vue">Vue</Option>
        </Segmented>
        <br />
        <Segmented onChange={handleChange} vertical fullWidth>
          <Option value="react">React</Option>
          <Option value="angular">Augular</Option>
          <Option value="vue">Vue</Option>
        </Segmented>
      </div>
    );
  }
}

ReactDOM.render(<App />, document.getElementById('container'));
```

## 大小

具有 small default large 三种大小。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Segmented, Icon } from 'choerodon-ui/pro';

const { Option } = Segmented;

function handleChange(value, oldValue) {
  console.log('[optionRenderer new]', value, '[optionRenderer old]', oldValue);
}

class App extends React.Component {
  optionRenderer = ({ text }) => {
    return (
      <div
        style={{
          width: '100%',
          display: 'flex',
          alignItems: 'center',
          justifyContent: 'center',
        }}
      >
        {text && <Icon type="flag-o" />} {text}
      </div>
    );
  };

  render() {
    return (
      <div>
        <Segmented
          onChange={handleChange}
```

## API

### Segmented

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| fullWidth | 将宽度调整为父元素宽度的选项 | 类型boolean |
| vertical | 是否垂直显示 | 类型boolean默认值false |

更多属性请参考SelectBox。

### Segmented.OptGroup

该属性未实装。

### Segmented.Option

该属性请参考SelectBox.Option。
