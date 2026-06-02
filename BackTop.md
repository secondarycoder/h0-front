---
source: hzero-dev-skill/references/llms.txt
file: BackTop.md
originalPath: doc\BackTop.md
---

# BackTop 回到顶部

指定BackTop的target属性时(非window)，获取到的值可能为null||undefined，此时请将BackTop置于指定的滚动容器之后，确保target获取到有效滚动容器。此问题将会在后续版本修复。

返回页面顶部的操作按钮。

## 何时使用

- 当页面内容区域比较长时；
- 当用户需要频繁返回顶部查看相关内容时。

## 代码演示

## 基本

最简单的用法。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { BackTop } from 'choerodon-ui';

ReactDOM.render(
  <div>
    <BackTop
      target={() => document.getElementById('main')}
      visibilityHeight={80}
    />
    Scroll down to see the bottom-right
    <strong style={{ color: 'rgba(64, 64, 64, 0.6)' }}> gray </strong>
    button.
  </div>,
  document.getElementById('container'),
);
```

## 自定义样式

可以自定义回到顶部按钮的样式，限制宽高：40px * 40px。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { BackTop } from 'choerodon-ui';

const style = {
  bottom: '1rem',
  height: '40px',
  width: '40px',
  lineHeight: '40px',
  borderRadius: '4px',
  backgroundColor: '#1088e9',
  color: '#fff',
  textAlign: 'center',
  fontSize: '20px',
};

ReactDOM.render(
  <div>
    <BackTop
      style={style}
      target={() => document.getElementById('main')}
      visibilityHeight={80}
    >
      <div className="c7n-back-top-inner">UP</div>
    </BackTop>
    Scroll down to see the bottom-right
    <strong style={{ color: '#1088e9' }}> blue </strong>
    button.
```

## 选定监听滚动元素

可以自定义监听滚动目标元素。

# Content Area

```javascript
import React, { useRef } from 'react';
import ReactDOM from 'react-dom';
import { BackTop } from 'choerodon-ui';

const App = () => {
  const containerRef = useRef();

  return (
    <>
      <div
        id="scrollContainer"
        ref={containerRef}
        style={{ height: 200, overflow: 'scroll' }}
      >
        <div style={{ height: 400, background: 'hotpink' }}>
          <h1>Content Area</h1>
        </div>
      </div>
      <BackTop target={() => containerRef.current} visibilityHeight={80} />
    </>
  );
};

ReactDOM.render(<App />, document.getElementById('container'));
```

## API

有默认样式，距离底部50px，可覆盖。

自定义样式宽高不大于 40px * 40px。

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| target | 设置需要监听其滚动事件的元素，值为一个返回对应 DOM 元素的函数 | 类型Function默认值() => window |
| visibilityHeight | 滚动高度达到此参数值才出现BackTop | 类型number默认值400 |
| onClick | 点击按钮的回调函数 | 类型Function默认值- |

### Q&A

为什么项目中使用BackTop不生效？

##### 问题原因

- BackTop中的target属性默认值为window，在项目中大部分情况window为固定状态，未发生滚动，所以未生效。
- BackTop中的visibilityHeight属性默认值为400，当滚动高度未达到时BackTop也不会生效。

##### 解决方案

设置BackTop中target属性为有效的滚动容器，并根据实际情况将visibilityHeight的属性值设置为有效值。
