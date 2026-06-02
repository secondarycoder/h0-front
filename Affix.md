---
source: hzero-dev-skill/references/llms.txt
file: Affix.md
originalPath: doc\Affix.md
---

# Affix 固钉

将页面元素钉在可视范围。

## 何时使用

当内容区域比较长，需要滚动页面时，这部分内容对应的操作或者导航需要在滚动范围内始终展现。常用于侧边菜单和按钮组合。

页面可视范围过小时，慎用此功能以免遮挡页面内容。

## 代码演示

## 基本

最简单的用法。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Affix, Button } from 'choerodon-ui';

class Demo extends React.Component {
  state = {
    top: 200,
    bottom: 50,
  };

  render() {
    return (
      <div>
        <Affix offsetTop={this.state.top}>
          <Button
            type="primary"
            onClick={() => {
              this.setState({
                top: this.state.top + 10,
              });
            }}
          >
            Affix top
          </Button>
        </Affix>
        <br />
        <Affix offsetBottom={this.state.bottom}>
          <Button
            type="primary"
            onClick={() => {
              this.setState({
```

## 固定状态改变的回调

可以获得是否固定的状态。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Affix, Button } from 'choerodon-ui';

ReactDOM.render(
  <Affix offsetTop={120} onChange={affixed => console.log(affixed)}>
    <Button>120px to affix top</Button>
  </Affix>,
  document.getElementById('container'),
);
```

## 滚动容器

用target设置Affix需要监听其滚动事件的元素，默认为window。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Affix, Button } from 'choerodon-ui';

class Demo extends React.Component {
  render() {
    return (
      <div
        className="scrollable-content"
        style={{ height: 100, overflowY: 'scroll' }}
        ref={(node) => {
          this.container = node;
        }}
      >
        <div
          className="background"
          style={{
            paddingTop: 60,
            height: 300,
            backgroundImage:
              "url('https://zos.alipayobjects.com/rmsportal/RmjwQiJorKyobvI.jpg')",
          }}
        >
          <Affix target={() => this.container}>
            <Button type="primary">Fixed at the top of container</Button>
          </Affix>
        </div>
      </div>
```

## API

| 属性 | 说明 | 类型/默认值 |
| --- | --- | --- |
| offsetBottom | 距离窗口底部达到指定偏移量后触发 | 类型number |
| offsetTop | 距离窗口顶部达到指定偏移量后触发 | 类型number |
| target | 设置Affix需要监听其滚动事件的元素，值为一个返回对应 DOM 元素的函数 | 类型() => HTMLElement默认值() window |
| onChange | 固定状态改变时触发的回调函数 | 类型Function(affixed)默认值无 |

注意：Affix内的元素不要使用绝对定位，如需要绝对定位的效果，可以直接设置Affix为绝对定位：

```jsx
<Affix style={{ position: 'absolute', top: y, left: x}}>
  ...
</Affix>
```
