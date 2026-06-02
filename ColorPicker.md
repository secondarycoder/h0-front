---
source: hzero-dev-skill/references/llms.txt
file: ColorPicker.md
originalPath: doc\ColorPicker.md
---

# ColorPicker 颜色选择器

## 何时使用

需要获取颜色色值时。

## 代码演示

## ColorPicker

颜色选择器。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { ColorPicker } from 'choerodon-ui/pro';

ReactDOM.render(
  <ColorPicker defaultValue="#f1c7f2" />,
  document.getElementById('container')
);
```

## 受控颜色输入框

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { ColorPicker } from 'choerodon-ui/pro';

class App extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      value: '#0000ff',
    };
  }

  handleChange = (value, oldValue) => {
    console.log('[newValue]', value, '[oldValue]', oldValue);
    this.setState({
      value,
    });
  }

  render() {
    return <ColorPicker value={this.state.value} onChange={this.handleChange} />;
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
import { DataSet, ColorPicker } from 'choerodon-ui/pro';

function handleDataSetChange({ record, name, value, oldValue }) {
  console.log('[dataset newValue]', value, '[oldValue]', oldValue, `[record.get('${name}')]`, record.get(name));
}

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      { name: 'color', type: 'color', defaultValue: '#00ff00', required: true },
    ],
    events: {
      update: handleDataSetChange,
    },
  });

  render() {
    return <ColorPicker dataSet={this.ds} name="color" />;
  }
}

ReactDOM.render(
  <App />,
  document.getElementById('container')
);
```

## 按钮

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Icon } from 'choerodon-ui';
import { ColorPicker } from 'choerodon-ui/pro';

ReactDOM.render(
  <>
    <ColorPicker
      defaultValue="#e88b3463"
      mode="button"
      preset
      style={{ marginRight: 30 }}
    />
    <ColorPicker
      defaultValue="#e88b34"
      mode="button"
      renderer={({ value }) => {
        return <Icon type="color_lens-o" style={{ color: value }} />;
      }}
    />
  </>,
  document.getElementById('container'),
);
```

## API

| 属性 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| defaultValue | 默认值 | 类型string默认值#ff0000 |
| mode | 显示模式，可选值: default \| button | 类型string默认值default版本1.5.5 |
| preset | 是否开启备选色板 | 类型boolean默认值false版本1.5.5 |

注意：ColorPicker 组件设置 multiple 属性为 true 无效, DataSet 的字段属性 multiple 同理

更多属性请参考TriggerField。
