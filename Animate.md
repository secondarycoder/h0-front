---
source: hzero-dev-skill/references/llms.txt
file: Animate.md
originalPath: doc\Animate.md
---

# Animate 动画

## 何时使用

## 代码演示

## 数组成员

- 1
- 2
- 3
- 4

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Animate, Button } from 'choerodon-ui';

class App extends React.PureComponent {
  state = { list: [1, 2, 3, 4] };

  start = 5;

  insert = () => {
    const list = this.state.list.slice();
    list.splice(2, 0, (this.start += 1));
    this.setState({ list });
  };

  remove = value => {
    const list = this.state.list.slice();
    const index = list.indexOf(value);
    if (index !== -1) {
      list.splice(index, 1);
      this.setState({ list });
    }
  };

  renderItems() {
    const { list } = this.state;
    return list.map(value => (
      <li key={value} style={{ border: '1px solid #000' }}>
        <div onClick={() => this.remove(value)}>{value}</div>
      </li>
    ));
  }

  render() {
```

## API

按钮的属性说明如下：

| 属性 | 说明 | 类型/默认值 |
| --- | --- | --- |
| component | 动画容器元素 | 类型reactElement默认值span |
| componentProps | 动画容器元素属性 | 类型object |
| transitionName | 动画名称，可选值：zoomfadeslide-upslide-downslide-leftslide-rightswingmove | 类型string |
| transitionEnter | 子元素进入时是否展示动画 | 类型boolean默认值true |
| transitionAppear | 子元素出现时是否展示动画 | 类型boolean默认值false |
| transitionLeave | 子元素离开时是否展示动画 | 类型boolean默认值true |
| exclusive | 是否立即停止之前的动画 | 类型boolean默认值false |
| onEnd | 动画结束是的钩子 | 类型function |
| onLeave | 子元素离开时的钩子 | 类型function |
| onAppear | 子元素出现时的钩子 | 类型function |
| hiddenProp | 决定子元素是否离开的属性名 | 类型string |
