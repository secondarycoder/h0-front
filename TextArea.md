---
source: hzero-dev-skill/references/llms.txt
file: TextArea.md
originalPath: doc\TextArea.md
---

# TextArea 文本域

文本域用于多行输入。

## 何时使用

当用户需要多行输入内容时。

## 代码演示

## 基本使用

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { TextArea, Row, Col } from 'choerodon-ui/pro';

ReactDOM.render(
  <Row gutter={10}>
    <Col span={8}>
      <TextArea placeholder="Basic usage" />
    </Col>
    <Col span={8}>
      <TextArea placeholder="readOnly" readOnly />
    </Col>
    <Col span={8}>
      <TextArea placeholder="disabled" disabled />
    </Col>
  </Row>,
  document.getElementById('container'),
);
```

## 受控输入框

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { TextArea } from 'choerodon-ui/pro';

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
  };

  handleInput = e => {
    console.log('[textarea]', e.target.value);
  };

  render() {
    return (
      <TextArea value={this.state.value} onChange={this.handleChange} onInput={this.handleInput} />
    );
  }
}
```

## 数据绑定

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { TextArea, DataSet } from 'choerodon-ui/pro';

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
        name: 'content',
        type: 'string',
        defaultValue: 'textarea',
        required: true,
      },
    ],
    events: {
      update: handleDataSetChange,
    },
  });
```

## 拖拽调整大小

拖拽调整大小

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { TextArea, Row, Col } from 'choerodon-ui/pro';

ReactDOM.render(
  <Row gutter={10}>
    <Col span={8}>
      <TextArea placeholder="resize both" resize="both" cols={40} />
    </Col>
    <Col span={8}>
      <TextArea placeholder="resize vertical" resize="vertical" cols={40} />
    </Col>
    <Col span={8}>
      <TextArea placeholder="resize horizontal" resize="horizontal" cols={40} />
    </Col>
  </Row>,
  document.getElementById('container'),
);
```

## 适应文本高度

autoSize属性默认只有高度会自动变化。另外autoSize可以设定为一个对象，指定最大最小行列数。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { TextArea } from 'choerodon-ui/pro';

class App extends React.Component {

  render() {
    return (
      <TextArea
        placeholder="适应文本高度"
        autoSize={{ minRows: 2, maxRows: 8 }}
      />
    );
  }
}

ReactDOM.render(<App />, document.getElementById('container'));
```

## 清除

可清除输入框

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { TextArea } from 'choerodon-ui/pro';

const App = () => {
  return (
    <TextArea
      defaultValue="默认值"
      placeholder="适应文本高度"
      rows="4"
      resize="both"
      clearButton
      maxLength={50}
      showLengthInfo
    />
  );
};

ReactDOM.render(<App />, document.getElementById('container'));
```

## API

| 属性 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| cols | 文本域宽 | 类型number |
| rows | 文本域高 | 类型number |
| resize | 是否能够拖拽调整大小，可选值：none \| both \| vertical \| horizontal | 类型string默认值none |
| autoSize | 自适应内容高度，可设置为 true\| false 或对象：{ minRows: 2, maxRows: 6 } | 类型boolean\| object默认值false |
| onResize | 大小调整回调 | 类型(width, height) => void |
| clearButton | 是否显示清除按钮 | 类型boolean默认值false版本1.5.1 |
| maxLength | 最大长度 | 类型number版本1.5.1 |
| showLengthInfo | 是否显示长度信息 | 类型boolean版本1.5.1 |

更多属性请参考FormField。
