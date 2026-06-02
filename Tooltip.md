---
source: hzero-dev-skill/references/llms.txt
file: Tooltip.md
originalPath: doc\Tooltip.md
---

# Tooltip 文字提示

简单的文字提示气泡框。

- 支持单例模式，优化性能、方便管理控制

## 何时使用

鼠标移入则显示提示，移出消失，气泡浮层不承载复杂文本和操作。

可用来代替系统默认的title提示，提供一个按钮/文字/操作的文案解释。

## 代码演示

## 基本

最简单的用法。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Tooltip } from 'choerodon-ui/pro';

ReactDOM.render(
  <Tooltip title="prompt text" theme="light">
    <span>Tooltip will show when mouse enter.</span>
  </Tooltip>,
  document.getElementById('container'));
```

## 位置

位置有 12 个方向。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Tooltip, Button } from 'choerodon-ui/pro';

const text = <span>prompt text</span>;

const buttonWidth = 70;

const App = () => {
  return (
    <div className="demo">
      <div style={{ marginLeft: buttonWidth, whiteSpace: 'nowrap' }}>
        <Tooltip placement="topLeft" title={text}>
          <Button>TL</Button>
        </Tooltip>
        <Tooltip placement="top" title={text}>
          <Button>Top</Button>
        </Tooltip>
        <Tooltip placement="topRight" title={text}>
          <Button>TR</Button>
        </Tooltip>
      </div>
      <div style={{ width: buttonWidth, float: 'left' }}>
        <Tooltip placement="leftTop" title={text}>
          <Button>LT</Button>
        </Tooltip>
        <Tooltip placement="left" title={text}>
          <Button>Left</Button>
        </Tooltip>
        <Tooltip placement="leftBottom" title={text}>
          <Button>LB</Button>
        </Tooltip>
      </div>
      <div style={{ width: buttonWidth, marginLeft: buttonWidth * 4 + 24 }}>
        <Tooltip placement="rightTop" title={text}>
          <Button>RT</Button>
```

## 箭头指向

设置了arrowPointAtCenter后，箭头将指向目标元素的中心。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Tooltip, Button } from 'choerodon-ui/pro';

ReactDOM.render(
  <div>
    <Tooltip placement="topLeft" title="Prompt Text">
      <Button>Align edge / 边缘对齐</Button>
    </Tooltip>
    <Tooltip placement="topLeft" title="Prompt Text" arrowPointAtCenter>
      <Button>Arrow points to center / 箭头指向中心</Button>
    </Tooltip>
  </div>,
  document.getElementById('container'));
```

## 受控

通过hidden属性控制Tooltip的行为。

设置hidden属性后，将不再监听鼠标悬浮等事件，Tooltip的显示与否完全取决于hidden属性。此特性可用于编程控制错误信息的显示。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Tooltip, Button } from 'choerodon-ui/pro';

class Demo extends React.Component {
  state = {
    hidden: true,
  };

  handleOpen = () => {
    this.setState({
      hidden: false,
    });
  };

  handleClose = () => {
    this.setState({
      hidden: true,
    });
  };

  render() {
    return (
      <div>
        <Button onClick={this.handleOpen}>Open</Button>
        <Button onClick={this.handleClose} color="red">
          Close
        </Button>
        <Tooltip hidden={this.state.hidden} title="Prompt Text">
```

## 主题

通过theme属性控制Tooltip的主题颜色。

显示红色错误信息时，建议使用亮色主题。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Tooltip, Button, Icon } from 'choerodon-ui/pro';

class Demo extends React.Component {
  state = {
    theme: 'dark',
  };

  handleLighten = () => {
    this.setState({
      theme: 'light',
    });
  };

  handleDarken = () => {
    this.setState({
      theme: 'dark',
    });
  };

  render() {
    return (
      <div>
        <Button onClick={this.handleLighten}>Light</Button>
        <Button onClick={this.handleDarken} color="dark">
          Dark
        </Button>
        <Tooltip
```

## 单例模式

单例模式，使用方法调用 Tooltip 开启/隐藏，优化性能。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Tooltip, Row, Col } from 'choerodon-ui/pro';

const App = () => {
  // 注意单例模式修改参数影响当前界面使用的所有单例实例;特别注意挂载节点的修改（getPopupContainer）
  const handleMouseEnter = React.useCallback(
    (e) =>
      Tooltip.show(e.target, {
        title: e.target.textContent,
        placement: 'topLeft',
      }),
    [],
  );
  const handleMouseLeave = React.useCallback(() => Tooltip.hide(), []);
  return (
    <Row>
      <Col span={12}>
        <div onMouseEnter={handleMouseEnter}>mouseEnter</div>
      </Col>
      <Col span={12}>
        <div onMouseEnter={handleMouseEnter} onMouseLeave={handleMouseLeave}>
          mouseEnter & mouseLeave
        </div>
      </Col>
    </Row>
  );
};
```

## API

| 属性名 | 说明 | 类型 |
| --- | --- | --- |
| title | 提示文字 | 类型string\|ReactNode\|() => ReactNode |
| theme | 主题 | 类型dark light |

### 共同的 API

以下 API 为 Tooltip、Popconfirm、Popover 共享的 API。

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| arrowPointAtCenter | 箭头是否指向目标元素中心 | 类型boolean默认值false |
| autoAdjustOverflow | 气泡被遮挡时自动调整位置 | 类型boolean默认值true |
| defaultHidden | 默认是否显隐 | 类型boolean默认值true |
| mouseEnterDelay | 鼠标移入后延时多少才显示 Tooltip，单位：秒 | 类型number默认值0 |
| mouseLeaveDelay | 鼠标移出后延时多少才隐藏 Tooltip，单位：秒 | 类型number默认值0.1 |
| popupClassName | 卡片类名 | 类型string |
| popupStyle | 卡片样式 | 类型object |
| popupInnerStyle | 卡片内容样式 | 类型object版本1.6.0 |
| placement | 气泡框位置，可选 top \| left \| right \| bottom \| topLeft \| topRight \| bottomLeft \| bottomRight \| leftTop \| leftBottom \| rightTop \| rightBottom | 类型string默认值top |
| trigger | 触发行为，可选 hover/focus/click/contextMenu | 类型string默认值hover |
| hidden | 用于手动控制浮层显隐 | 类型boolean默认值true |
| onHiddenBeforeChange | 显示隐藏状态改变前的回调， 返回false将阻止该改变 | 类型(hidden) => boolean |
| onHiddenChange | 显示隐藏的回调 | 类型(hidden) => void |

## 注意

请确保Tooltip的子元素能接受onMouseEnter、onMouseLeave、onFocus、onClick事件。

### static Methods

| 名称 | 说明 |
| --- | --- |
| show(target, tooltipProps, duration) | 显示单例 Tooltip， duration 默认 100 |
| hide(duration) | 隐藏单例 Tooltip， duration 默认 100 |
