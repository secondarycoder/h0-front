---
source: hzero-dev-skill/references/llms.txt
file: Popover.md
originalPath: doc\Popover.md
---

# Popover 气泡卡片

点击/鼠标移入元素，弹出气泡式的卡片浮层。

## 何时使用

当目标元素有进一步的描述和相关操作时，可以收纳到卡片中，根据用户的操作行为进行展现。

和Tooltip的区别是，用户可以对浮层上的元素进行操作，因此它可以承载更复杂的内容，比如链接或按钮等。

## 代码演示

## 基本

最简单的用法，浮层的大小由内容区域决定。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Popover, Button } from 'choerodon-ui';

const content = (
  <div>
    <p>Content</p>
    <p>Content</p>
  </div>
);

ReactDOM.render(
  <Popover content={content} title="Title">
    <Button type="primary">Hover me</Button>
  </Popover>,
  document.getElementById('container'));
```

## 四种触发方式

鼠标移入、聚集、点击。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Popover, Button } from 'choerodon-ui';

const content = (
  <div>
    <p>Content</p>
    <p>Content</p>
  </div>
);

ReactDOM.render(
  <div>
    <Popover content={content} title="Title" trigger="hover">
      <Button>Hover me</Button>
    </Popover>
    <Popover content={content} title="Title" trigger="focus">
      <Button>Focus me</Button>
    </Popover>
    <Popover content={content} title="Title" trigger="click">
      <Button>Click me</Button>
    </Popover>
    <Popover content={content} title="Title" trigger="contextMenu">
      <Button>Right mouse click</Button>
    </Popover>
  </div>,
  document.getElementById('container'),
);
```

## 位置

位置有十二个方向。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Popover, Button } from 'choerodon-ui';

const text = <span>Title</span>;
const content = (
  <div>
    <p>Content</p>
    <p>Content</p>
  </div>
);

const buttonWidth = 70;

ReactDOM.render(
  <div className="demo">
    <div style={{ marginLeft: buttonWidth, whiteSpace: 'nowrap' }}>
      <Popover placement="topLeft" title={text} content={content} trigger="click">
        <Button>TL</Button>
      </Popover>
      <Popover placement="top" title={text} content={content} trigger="click">
        <Button>Top</Button>
      </Popover>
      <Popover placement="topRight" title={text} content={content} trigger="click">
        <Button>TR</Button>
      </Popover>
    </div>
    <div style={{ width: buttonWidth, float: 'left' }}>
      <Popover placement="leftTop" title={text} content={content} trigger="click">
        <Button>LT</Button>
      </Popover>
      <Popover placement="left" title={text} content={content} trigger="click">
        <Button>Left</Button>
      </Popover>
      <Popover placement="leftBottom" title={text} content={content} trigger="click">
        <Button>LB</Button>
```

## 从浮层内关闭

使用visible属性控制浮层显示。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Popover, Button } from 'choerodon-ui';

class App extends React.Component {
  state = {
    visible: false,
  }

  hide = () => {
    this.setState({
      visible: false,
    });
  }

  handleVisibleChange = (visible) => {
    this.setState({ visible });
  }

  render() {
    return (
      <Popover
        content={<a onClick={this.hide}>Close</a>}
        title="Title"
        trigger="click"
        visible={this.state.visible}
        onVisibleChange={this.handleVisibleChange}
      >
        <Button type="primary">Click me</Button>
```

## 箭头指向

设置了arrowPointAtCenter后，箭头将指向目标元素的中心。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Popover, Button } from 'choerodon-ui';

const text = <span>Title</span>;
const content = (
  <div>
    <p>Content</p>
    <p>Content</p>
  </div>
);

ReactDOM.render(
  <div>
    <Popover placement="topLeft" title={text} content={content}>
      <Button>Align edge / 边缘对齐</Button>
    </Popover>
    <Popover placement="topLeft" title={text} content={content} arrowPointAtCenter>
      <Button>Arrow points to center / 箭头指向中心</Button>
    </Popover>
  </div>,
  document.getElementById('container'));
```

## API

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| content | 卡片内容 | 类型ReactNode () => ReactNode |
| title | 卡片标题 | 类型ReactNode () => ReactNode |

## 共同的API

以下 API 为 Tooltip、Popconfirm、Popover 共享的 API。

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| arrowPointAtCenter | 箭头是否指向目标元素中心 | 类型boolean默认值false |
| autoAdjustOverflow | 气泡被遮挡时自动调整位置 | 类型boolean默认值true |
| defaultVisible | 默认是否显隐 | 类型boolean默认值false |
| getPopupContainer | 浮层渲染父节点，默认渲染到 body 上。2.5.2之前请使用getTooltipContainer | 类型Function(triggerNode)默认值() => document.body |
| mouseEnterDelay | 鼠标移入后延时多少才显示 Tooltip，单位：秒 | 类型number默认值0 |
| mouseLeaveDelay | 鼠标移出后延时多少才隐藏 Tooltip，单位：秒 | 类型number默认值0.1 |
| overlayClassName | 卡片类名 | 类型string默认值无 |
| overlayStyle | 卡片样式 | 类型object默认值无 |
| placement | 气泡框位置，可选topleftrightbottomtopLefttopRightbottomLeftbottomRightleftTopleftBottomrightToprightBottom | 类型string默认值top |
| trigger | 触发行为，可选hover/focus/click/contextMenu | 类型string默认值hover |
| visible | 用于手动控制浮层显隐 | 类型boolean默认值false |
| onVisibleChange | 显示隐藏的回调 | 类型(visible) => void默认值无 |

## 注意

请确保Popover的子元素能接受onMouseEnter、onMouseLeave、onFocus、onClick事件。
