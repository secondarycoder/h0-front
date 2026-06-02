---
source: hzero-dev-skill/references/llms.txt
file: Avatar.md
originalPath: doc\Avatar.md
---

# Avatar 头像

用来代表用户或事物，支持图片、图标或字符展示。

## 何时使用

当想简单展示用户时。

## 代码演示

## 基本

头像有三种尺寸，两种形状可选。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Avatar } from 'choerodon-ui';

ReactDOM.render(
  <div>
    <div>
      <span style={{ marginRight: 10 }}>
        <Avatar size={64} icon="person" />
      </span>
      <span style={{ marginRight: 10 }}>
        <Avatar size="large" icon="person" />
      </span>
      <span style={{ marginRight: 10 }}>
        <Avatar icon="person" />
      </span>
      <Avatar size="small" icon="person" />
    </div>
    <div>
      <span style={{ marginRight: 10 }}>
        <Avatar shape="square" size={64} icon="person" />
      </span>
      <span style={{ marginRight: 10 }}>
        <Avatar shape="square" size="large" icon="person" />
      </span>
      <span style={{ marginRight: 10 }}>
        <Avatar shape="square" icon="person" />
      </span>
      <Avatar shape="square" size="small" icon="person" />
    </div>
  </div>,
  document.getElementById('container'),
);
```

## 类型

支持三种类型：图片、Icon 以及字符，其中 Icon 和字符型可以自定义图标颜色及背景色。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Avatar } from 'choerodon-ui';

ReactDOM.render(
  <div>
    <span style={{ marginRight: 10 }}>
      <Avatar icon="person" />
    </span>
    <span style={{ marginRight: 10 }}>
      <Avatar>U</Avatar>
    </span>
    <span style={{ marginRight: 10 }}>
      <Avatar>USER</Avatar>
    </span>
    <span style={{ marginRight: 10 }}>
      <Avatar src="https://zos.alipayobjects.com/rmsportal/ODTLcjxAfvqbxHnVXCYX.png" />
    </span>
    <span style={{ marginRight: 10 }}>
      <Avatar style={{ color: '#f56a00', backgroundColor: '#fde3cf' }}>
        U
      </Avatar>
    </span>
    <Avatar style={{ backgroundColor: '#87d068' }} icon="user" />
  </div>,
  document.getElementById('container'),
);
```

## 自动调整字符大小

对于字符型的头像，当字符串较长时，字体大小可以根据头像宽度自动调整。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Avatar, Button } from 'choerodon-ui';

const UserList = ['U', 'Lucy', 'Tom', 'Edward'];
const colorList = ['#f56a00', '#7265e6', '#ffbf00', '#00a2ae'];

class Autoset extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      user: UserList[0],
      color: colorList[0],
    };
  }

  changeUser = () => {
    const index = UserList.indexOf(this.state.user);
    this.setState({
      user: index < UserList.length - 1 ? UserList[index + 1] : UserList[0],
      color: index < colorList.length - 1 ? colorList[index + 1] : colorList[0],
    });
  }

  render() {
    return (
      <div>
        <Avatar style={{ backgroundColor: this.state.color, verticalAlign: 'middle' }} size="large">
          {this.state.user}
```

## 带徽标的头像

通常用于消息提示。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Avatar, Badge } from 'choerodon-ui';

ReactDOM.render(
  <div>
    <span style={{ marginRight: 24 }}>
      <Badge count={1}><Avatar shape="square" icon="person" /></Badge>
    </span>
    <span>
      <Badge dot><Avatar shape="square" icon="person" /></Badge>
    </span>
  </div>,
  document.getElementById('container'));
```

## 头像组

头像组合展现。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Avatar, Divider, Tooltip } from 'choerodon-ui';

ReactDOM.render(
  <>
    <Avatar.Group>
      <Avatar src="https://zos.alipayobjects.com/rmsportal/ODTLcjxAfvqbxHnVXCYX.png" />
      <Avatar style={{ backgroundColor: '#f56a00' }}>K</Avatar>
      <Tooltip title="User" placement="top">
        <Avatar style={{ backgroundColor: '#87d068' }} icon="person" />
      </Tooltip>
      <Avatar style={{ backgroundColor: '#1890ff' }} icon="event_available-o" />
    </Avatar.Group>
    <Divider />
    <Avatar.Group size={64}>
      <Avatar src="https://zos.alipayobjects.com/rmsportal/ODTLcjxAfvqbxHnVXCYX.png" />
      <Avatar style={{ backgroundColor: '#f56a00' }}>K</Avatar>
      <Tooltip title="User" placement="top">
        <Avatar style={{ backgroundColor: '#87d068' }} icon="person" />
      </Tooltip>
      <Avatar style={{ backgroundColor: '#1890ff' }} icon="event_available-o" />
    </Avatar.Group>
    <Divider />
    <Avatar.Group maxCount={2} size="large">
      <Avatar src="https://zos.alipayobjects.com/rmsportal/ODTLcjxAfvqbxHnVXCYX.png" />
      <Avatar style={{ backgroundColor: '#f56a00' }}>K</Avatar>
      <Tooltip title="User" placement="top">
        <Avatar style={{ backgroundColor: '#87d068' }} icon="person" />
      </Tooltip>
      <Avatar style={{ backgroundColor: '#1890ff' }} icon="event_available-o" />
    </Avatar.Group>
    <Divider />
    <Avatar.Group maxCount={2} size="small" maxPopoverTrigger="click">
      <Avatar src="https://zos.alipayobjects.com/rmsportal/ODTLcjxAfvqbxHnVXCYX.png" />
      <Avatar style={{ backgroundColor: '#f56a00' }}>K</Avatar>
      <Tooltip title="User" placement="top">
        <Avatar style={{ backgroundColor: '#87d068' }} icon="person" />
      </Tooltip>
      <Avatar style={{ backgroundColor: '#1890ff' }} icon="event_available-o" />
    </Avatar.Group>
    <Divider />
    <Avatar.Group maxCount={2} size="small" maxPopoverTrigger="click">
      <Avatar src="https://zos.alipayobjects.com/rmsportal/ODTLcjxAfvqbxHnVXCYX.png" />
      <Avatar style={{ backgroundColor: '#f56a00' }}>K</Avatar>
      <Tooltip title="User" placement="top">
```

## API

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| icon | 设置头像的图标类型，参考Icon组件 | 类型string默认值- |
| shape | 指定头像的形状 | 类型Enum{ 'circle', 'square' }默认值circle |
| size | 设置头像的大小 | 类型Enum{ 'large', 'small', 'default' }默认值default |
| src | 图片类头像的资源地址 | 类型string默认值- |
| alt | 图像无法显示时的替代文本 | 类型string默认值- |

### Avatar.Group (1.5.6)

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| maxCount | 显示的最大头像个数 | 类型number默认值- |
| maxPopoverPlacement | 多余头像气泡弹出位置 | 类型top\|bottom默认值top |
| maxPopoverTrigger | 设置多余头像 Popover 的触发方式 | 类型hover\|focus\|click默认值hover |
| maxStyle | 多余头像样式 | 类型CSSProperties默认值- |
| size | 设置头像的大小 | 类型Enum{ 'large', 'small', 'default' number默认值default |
