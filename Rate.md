---
source: hzero-dev-skill/references/llms.txt
file: Rate.md
originalPath: doc\Rate.md
---

# Rate 评分

## 何时使用

- 对评价进行展示
- 对事物进行快速的评级操作

## 代码演示

## 基本使用

最简单的用法。


```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Rate } from 'choerodon-ui/pro';

ReactDOM.render(<Rate />, document.getElementById('container'));
```

## 绑定数据源

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Rate, Form, DataSet, Button, Radio } from 'choerodon-ui/pro';

class App extends React.Component {
  state = {
    labelLayout: 'horizontal',
  };

  ds = new DataSet({
    autoCreate: true,
    fields: [
      { name: 'rate', label: '评分测试', type: 'number', required: true },
    ],
  });

  changeLayout = (value) => {
    this.setState({ labelLayout: value });
  };

  render() {
    return (
      <>
        <div>
          <Radio
            name="labelLayout"
            value="horizontal"
            onChange={this.changeLayout}
            defaultChecked
          >
            horizontal
          </Radio>
          <Radio
            name="labelLayout"
            value="placeholder"
            onChange={this.changeLayout}
          >
```

## 半星

支持选中半星。


```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Rate } from 'choerodon-ui/pro';

ReactDOM.render(
  <Rate allowHalf defaultValue={2.5} />,
  document.getElementById('container'),
);
```

## 只读

只读，无法进行鼠标交互。


```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Rate } from 'choerodon-ui/pro';

ReactDOM.render(
  <Rate disabled defaultValue={2} />,
  document.getElementById('container'),
);
```

## 清除

支持允许或者禁用清除。



```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Rate } from 'choerodon-ui/pro';

ReactDOM.render(
  <div>
    <Rate defaultValue={3} /> allowClear: true
    <br />
    <Rate allowClear={false} defaultValue={3} /> allowClear: false
  </div>,
  document.getElementById('container'),
);
```

## 其他字符

可以将星星替换为其他字符，比如字母，数字，字体图标甚至中文。


- AA
- AA
- AA
- AA
- AA

- 好好
- 好好
- 好好
- 好好
- 好好

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Rate, Icon } from 'choerodon-ui';

ReactDOM.render(
  <div>
    <Rate character={<Icon type="heart" />} allowHalf />
    <br />
    <Rate character="A" allowHalf style={{ fontSize: 36 }} />
    <br />
    <Rate character="好" allowHalf />
  </div>,
  document.getElementById('container'),
);
```

## API

| 属性 | 说明 | 类型/默认值 |
| --- | --- | --- |
| onChange | 值变化回调 | 类型(value, oldValue, form) => void |
| allowClear | 是否允许再次点击后清除 | 类型boolean默认值true |
| allowHalf | 是否允许半选 | 类型boolean默认值false |
| autoFocus | 自动获取焦点 | 类型boolean默认值false |
| character | 自定义字符 | 类型ReactNode默认值<Icon type="star" /> |
| className | 自定义样式类名 | 类型string默认值- |
| count | star 总数 | 类型number默认值5 |
| defaultValue | 默认值 | 类型number默认值0 |
| disabled | 只读，无法进行交互 | 类型boolean默认值false |
| style | 自定义样式对象 | 类型object默认值- |
| value | 当前数，受控值 | 类型number默认值- |
| onBlur | 失去焦点时的回调 | 类型Function()默认值- |
| onFocus | 获取焦点时的回调 | 类型Function()默认值- |
| onHoverChange | 鼠标经过时数值变化的回调 | 类型Function(value: number)默认值- |
| onKeyDown | 按键回调 | 类型Function(event)默认值- |

## 方法

| 名称 | 描述 |
| --- | --- |
| blur() | 移除焦点 |
| focus() | 获取焦点 |

更多属性请参考FormField。
