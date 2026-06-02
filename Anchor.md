---
source: hzero-dev-skill/references/llms.txt
file: Anchor.md
originalPath: doc\Anchor.md
---

# Anchor 锚点

用于跳转到页面指定位置。

## 何时使用

需要展现当前页面上可供跳转的锚点链接，以及快速在锚点之间跳转。

## 代码演示

## 基本

最简单的用法。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Anchor } from 'choerodon-ui';

const { Link } = Anchor;

ReactDOM.render(
  <Anchor>
    <Link href="#基本" title="Basic demo" />
    <Link href="#静态位置" title="Static demo" />
    <Link href="#API" title="API">
      <Link href="#anchor-props" title="Anchor Props" />
      <Link href="#link-props" title="Link Props" />
    </Link>
  </Anchor>,
  document.getElementById('container'),
);
```

## 静态位置

不浮动，状态不随页面滚动变化。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Anchor } from 'choerodon-ui';

const { Link } = Anchor;

ReactDOM.render(
  <Anchor affix={false}>
    <Link href="#基本" title="Basic demo" />
    <Link href="#静态位置" title="Static demo" />
    <Link href="#API" title="API">
      <Link href="#anchor-props" title="Anchor Props" />
      <Link href="#link-props" title="Link Props" />
    </Link>
  </Anchor>,
  document.getElementById('container'),
);
```

## 自定义 onClick 事件

点击锚点不记录历史。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Anchor } from 'choerodon-ui';

const { Link } = Anchor;

const handleClick = (e, link) => {
  e.preventDefault();
  console.log(link);
};

ReactDOM.render(
  <Anchor affix={false} onClick={handleClick}>
    <Link href="#基本" title="Basic demo" />
    <Link href="#静态位置" title="Static demo" />
    <Link href="#API" title="API">
      <Link href="#anchor-props" title="Anchor Props" />
      <Link href="#link-props" title="Link Props" />
    </Link>
  </Anchor>,
  document.getElementById('container'),
);
```

## 自定义锚点高亮

自定义锚点高亮。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Anchor } from 'choerodon-ui';

const { Link } = Anchor;

const getCurrentAnchor = () => {
  return '#components-anchor-demo-static';
};

ReactDOM.render(
  <Anchor affix={false} getCurrentAnchor={getCurrentAnchor}>
    <Link href="#基本" title="Basic demo" />
    <Link href="#静态位置" title="Static demo" />
    <Link href="#API" title="API">
      <Link href="#anchor-props" title="Anchor Props" />
      <Link href="#link-props" title="Link Props" />
    </Link>
  </Anchor>,
  document.getElementById('container'),
);
```

## 设置锚点滚动偏移量

锚点目标滚动到屏幕正中间。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Anchor } from 'choerodon-ui';

const { Link } = Anchor;

class AnchorExample extends React.Component {
  state = {
    targetOffset: undefined,
  };

  componentDidMount() {
    this.setState({
      targetOffset: window.innerHeight / 2,
    });
  }

  render() {
    return (
      <Anchor targetOffset={this.state.targetOffset}>
        <Link href="#基本" title="Basic demo" />
        <Link href="#静态位置" title="Static demo" />
        <Link href="#API" title="API">
          <Link href="#anchor-props" title="Anchor Props" />
          <Link href="#link-props" title="Link Props" />
        </Link>
      </Anchor>
    );
  }
}

ReactDOM.render(<AnchorExample />, document.getElementById('container'));
```

## API

### Anchor Props

| 属性 | 说明 | 类型/默认值 |
| --- | --- | --- |
| affix | 固定模式 | 类型boolean默认值true |
| bounds | 锚点区域边界 | 类型number默认值5(px) |
| getContainer | 指定滚动的容器 | 类型() => HTMLElement默认值() window |
| offsetBottom | 距离窗口底部达到指定偏移量后触发 | 类型number |
| offsetTop | 距离窗口顶部达到指定偏移量后触发 | 类型number |
| showInkInFixed | 固定模式是否显示小圆点 | 类型boolean默认值false |
| onClick | click事件的 handler | 类型Function(e: Event, link: Object)默认值- |
| getCurrentAnchor | 自定义高亮的锚点 | 类型() => string默认值- |
| targetOffset | 锚点滚动偏移量，默认与 offsetTop 相同，例子 | 类型number默认值offsetTop |

### Link Props

| 属性 | 说明 | 类型/默认值 |
| --- | --- | --- |
| href | 锚点链接 | 类型string |
| title | 文字内容 | 类型string\|ReactNode |

### Q&A

为什么点击锚点后页面布局错位？

##### 问题原因

页面布局样式存在一定问题，比如页面结构不规范，使用定位的方式强行布局。锚点组件滚动容器默认为window，而在具体项目中， 若页面的滚动区域不是window，此时点击锚点就有可能会造成页面错位。

##### 解决方案

- 根据具体情况调整页面布局，使页面结构更加规范合理。
- 指定滚动区域，在锚点组件使用getContainer属性指定滚动的区域。

##### 具体实现

```js
const App = () => {
  return(
  	<>
      <div id="scrollContainer" style={{height: 200, overflow: 'scroll'}}>
        <div id="yellow" style={{height: 200, background: 'yellow'}} />
        <div id="red" style={{height: 200, background: 'red'}} />
        <div id="blue" style={{height: 200, background: 'blue'}} />
      </div>
      // 使用 getContainer 属性指定滚动容器
      <Anchor getContainer={() => document.getElementById('scrollContainer')}>
        <Link href="#yellow" title="yellow" />
        <Link href="#red" title="red" />
        <Link href="#blue" title="blue" />
      </Anchor>
    </>
  );
};
```
