---
source: hzero-dev-skill/references/llms.txt
file: Responsive.md
originalPath: doc\Responsive.md
---

# Responsive 响应式组件

响应式组件。

## 何时使用

根据屏幕大小响应式展示。

## 代码演示

## 基本使用

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Responsive, Button } from 'choerodon-ui';

class App extends React.Component {
  state = { disabled: true };

  handleClick = () => {
    this.setState({ disabled: !this.state.disabled });
  };

  handleChange = (items) => {
    console.log('responsive change', items);
  };

  renderResponsive = ([size, color], disabled) => {
    const style = disabled
      ? { width: 100, height: 100, backgroundColor: 'gray' }
      : {
          width: size,
          height: size,
          backgroundColor: color,
        };
    return <div style={style} />;
  };

  render() {
    const { disabled } = this.state;
    const items = [
      { xs: 100, sm: 150, md: 200, lg: 250, xl: 300, xxl: 350 }, // responsive size
      {
        xs: 'red',
        sm: 'green',
        md: 'blue',
        lg: 'black',
        xl: 'yellow',
        xxl: 'pink',
      }, // responsive color
      new Date(), // static object
      [1, 2, 3], // static array
      [
        { xs: 100, sm: 150, md: 200, lg: 250, xl: 300, xxl: 350 },
        {
          xs: 'red',
```

## API

| 属性 | 说明 | 类型/默认值 |
| --- | --- | --- |
| items | 响应对象队列，与children的renderProps参数及onChange的参数一一对应 | 类型object[]默认值- |
| disabled | 是否禁用响应 | 类型boolean默认值- |
| children | 子元素 | 类型ReactNode (responsiveItems: any[]) => ReactNode默认值- |
| onChange | 响应值变更钩子 | 类型(responsiveItems: any[]) => void默认值- |

## 方法

| 名称 | 描述 |
| --- | --- |
| blur() | 移除焦点 |
| focus() | 获取焦点 |

### BreakPoints

| 键值 | 响应视宽 |
| --- | --- |
| xs | 576px |
| sm | >= 576px |
| md | >= 768px |
| lg | >= 992px |
| xl | >= 1200px |
| xxl | >= 1600px |
