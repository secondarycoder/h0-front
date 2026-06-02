---
source: hzero-dev-skill/references/llms.txt
file: Badge.md
originalPath: doc\Badge.md
---

# Badge 徽标数

图标右上角的圆形徽标数字。

## 何时使用

一般出现在通知图标或头像的右上角，用于显示需要处理的消息条数，通过醒目视觉形式吸引用户处理。

## 代码演示

## 基本

简单的徽章展示，当count为0时，默认不显示，但是可以使用showZero修改为显示。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Badge } from 'choerodon-ui';

ReactDOM.render(
  <div>
    <Badge count={5}>
      <a href="#" className="head-example" />
    </Badge>
    <Badge count={0} showZero>
      <a href="#" className="head-example" />
    </Badge>
  </div>,
  document.getElementById('container'));
```

## 独立使用

不包裹任何元素即是独立使用，可自定样式展现。

在右上角的 badge 则限定为红色。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Badge } from 'choerodon-ui';

ReactDOM.render(
  <div>
    <Badge count={25} />
    <Badge count={4} style={{ backgroundColor: '#fff', color: '#999', boxShadow: '0 0 0 1px #d9d9d9 inset' }} />
    <Badge count={109} style={{ backgroundColor: '#52c41a' }} />
  </div>,
  document.getElementById('container'));
```

## 封顶数字

超过overflowCount的会显示为${overflowCount}+，默认的overflowCount为99。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Badge } from 'choerodon-ui';

ReactDOM.render(
  <div>
    <Badge count={99}>
      <a href="#" className="head-example" />
    </Badge>
    <Badge count={100}>
      <a href="#" className="head-example" />
    </Badge>
    <Badge count={99} overflowCount={10}>
      <a href="#" className="head-example" />
    </Badge>
    <Badge count={1000} overflowCount={999}>
      <a href="#" className="head-example" />
    </Badge>
  </div>,
  document.getElementById('container'));
```

## 文字提示红点

没有具体的数字。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Badge, Icon } from 'choerodon-ui';

ReactDOM.render(
  <div>
    <Badge dot>
      <Icon type="notification" />
    </Badge>
    <Badge count={0} dot>
      <Icon type="notification" />
    </Badge>
    <Badge dot>
      <a href="#">Link something</a>
    </Badge>
  </div>,
  document.getElementById('container'));
```

## 可点击

用 a 标签进行包裹即可。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Badge } from 'choerodon-ui';

ReactDOM.render(
  <a href="#">
    <Badge count={5}>
      <span className="head-example" />
    </Badge>
  </a>,
  document.getElementById('container'));
```

## 动态

展示动态变化的效果。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Badge, Button, Icon, Switch } from 'choerodon-ui';

const ButtonGroup = Button.Group;

class Demo extends React.Component {
  state = {
    count: 5,
    show: true,
  };

  increase = () => {
    const count = this.state.count + 1;
    this.setState({ count });
  };

  decline = () => {
    let count = this.state.count - 1;
    if (count < 0) {
      count = 0;
    }
    this.setState({ count });
  };

  onChange = (show) => {
    this.setState({ show });
  };

  render() {
    return (
```

## 状态点

用于表示状态的小圆点。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Badge } from 'choerodon-ui';

ReactDOM.render(
  <div>
    <Badge status="success" />
    <Badge status="error" />
    <Badge status="default" />
    <Badge status="processing" />
    <Badge status="warning" />
    <br />
    <Badge status="success" text="Success" />
    <br />
    <Badge status="error" text="Error" />
    <br />
    <Badge status="default" text="Default" />
    <br />
    <Badge status="processing" text="Processing" />
    <br />
    <Badge status="warning" text="Warning" />
  </div>,
  document.getElementById('container'));
```

## 多彩徽标

我们添加了多种预设色彩的徽标样式，用作不同场景使用。如果预设值不能满足你的需求，可以设置为具体的色值。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Badge, Divider } from 'choerodon-ui';

const colors = [
  'pink',
  'red',
  'yellow',
  'orange',
  'cyan',
  'green',
  'blue',
  'purple',
  'geekblue',
  'magenta',
  'volcano',
  'gold',
  'lime',
  'dark',
  'gray',
];

ReactDOM.render(
  <>
    <Divider orientation="left">Presets</Divider>
    <div>
      {colors.map((color) => (
        <div key={color}>
          <Badge color={color} text={color} />
        </div>
      ))}
    </div>
    <Divider orientation="left">Custom</Divider>
    <>
      <Badge color="#f50" text="#f50" />
      <br />
      <Badge color="#2db7f5" text="#2db7f5" />
      <br />
      <Badge color="#87d068" text="#87d068" />
      <br />
      <Badge color="#108ee9" text="#108ee9" />
    </>
```

## API

```jsx
<Badge count={5}>
  <a href="#" className="head-example" />
</Badge>
```

```jsx
<Badge count={5} />
```

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| count | 展示的数字，大于 overflowCount 时显示为${overflowCount}+，为 0 时隐藏 | 类型ReactNode |
| dot | 不展示数字，只有一个小红点 | 类型boolean默认值false |
| offset | 设置状态点的位置偏移，格式为[x, y] | 类型[number, number] |
| overflowCount | 展示封顶的数字值 | 类型number默认值99 |
| showZero | 当数值为 0 时，是否展示 Badge | 类型boolean默认值false |
| status | 设置 Badge 为状态点 | 类型Enum{ 'success', 'processing, 'default', 'error', 'warning' }默认值'' |
| text | 在设置了status或color的前提下有效，设置状态点的文本 | 类型ReactNode默认值'' |
| color | 自定义小圆点的颜色 | 类型string版本1.5.0-beta.0 |
| size | 在设置了count的前提下有效，设置小圆点的大小 | 类型default\|small默认值default版本1.5.0-beta.0 |
| title | 设置鼠标放在状态点上时显示的文字 | 类型string版本1.5.0-beta.0 |
