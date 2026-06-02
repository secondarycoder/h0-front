---
source: hzero-dev-skill/references/llms.txt
file: Timeline.md
originalPath: doc\Timeline.md
---

# Timeline 时间轴

垂直展示的时间流信息。

## 何时使用

- 当有一系列信息需按时间排列时，可正序和倒序。
- 需要有一条时间轴进行视觉上的串联时。

## 代码演示

## 基本用法

基本的时间轴。

- Create a services site 2015-09-01
- Solve initial network problems 2015-09-01
- Technical testing 2015-09-01
- Network problems being solved 2015-09-01

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Timeline } from 'choerodon-ui';

ReactDOM.render(
  <Timeline>
    <Timeline.Item>Create a services site 2015-09-01</Timeline.Item>
    <Timeline.Item>Solve initial network problems 2015-09-01</Timeline.Item>
    <Timeline.Item>Technical testing 2015-09-01</Timeline.Item>
    <Timeline.Item>Network problems being solved 2015-09-01</Timeline.Item>
  </Timeline>,
  document.getElementById('container'));
```

## 圆圈颜色

圆圈颜色，绿色用于已完成、成功状态，红色表示告警或错误状态，蓝色可表示正在进行或其他默认状态。

- Create a services site 2015-09-01
- Create a services site 2015-09-01
- Solve initial network problems 1Solve initial network problems 2Solve initial network problems 3 2015-09-01
- Technical testing 1Technical testing 2Technical testing 3 2015-09-01

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Timeline } from 'choerodon-ui';

ReactDOM.render(
  <Timeline>
    <Timeline.Item color="green">Create a services site 2015-09-01</Timeline.Item>
    <Timeline.Item color="green">Create a services site 2015-09-01</Timeline.Item>
    <Timeline.Item color="red">
      <p>Solve initial network problems 1</p>
      <p>Solve initial network problems 2</p>
      <p>Solve initial network problems 3 2015-09-01</p>
    </Timeline.Item>
    <Timeline.Item>
      <p>Technical testing 1</p>
      <p>Technical testing 2</p>
      <p>Technical testing 3 2015-09-01</p>
    </Timeline.Item>
  </Timeline>,
  document.getElementById('container'));
```

## 最后一个

当任务状态正在发生，还在记录过程中，可用幽灵节点来表示当前的时间节点（用于时间正序排列）。当 pending 值为 false ，可用定制元件替换默认时间图点。

- Create a services site 2015-09-01
- Solve initial network problems 2015-09-01
- Technical testing 2015-09-01
- Recording...

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Timeline } from 'choerodon-ui';

ReactDOM.render(
  <Timeline pending="Recording...">
    <Timeline.Item>Create a services site 2015-09-01</Timeline.Item>
    <Timeline.Item>Solve initial network problems 2015-09-01</Timeline.Item>
    <Timeline.Item>Technical testing 2015-09-01</Timeline.Item>
  </Timeline>,
  document.getElementById('container'));
```

## 自定义时间轴点

可以设置为图标或其他自定义元素。

- Create a services site 2015-09-01
- Solve initial network problems 2015-09-01
- Technical testing 2015-09-01
- Network problems being solved 2015-09-01

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Timeline, Icon } from 'choerodon-ui';

ReactDOM.render(
  <Timeline>
    <Timeline.Item>Create a services site 2015-09-01</Timeline.Item>
    <Timeline.Item>Solve initial network problems 2015-09-01</Timeline.Item>
    <Timeline.Item
      dot={<Icon type="note" style={{ fontSize: '16px' }} />}
      color="red"
    >
      Technical testing 2015-09-01
    </Timeline.Item>
    <Timeline.Item>Network problems being solved 2015-09-01</Timeline.Item>
  </Timeline>,
  document.getElementById('container'),
);
```

## API

```jsx
<Timeline>
  <Timeline.Item>创建服务现场 2015-09-01</Timeline.Item>
  <Timeline.Item>初步排除网络异常 2015-09-01</Timeline.Item>
  <Timeline.Item>技术测试异常 2015-09-01</Timeline.Item>
  <Timeline.Item>网络异常正在修复 2015-09-01</Timeline.Item>
</Timeline>
```

### Timeline

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| pending | 指定最后一个幽灵节点是否存在或内容 | 类型boolean\|string\|ReactNode默认值false |
| pendingDot | 当最后一个幽灵节点存在時，指定其时间图点 | 类型\|string\|ReactNode默认值<Icon type="loading" /> |

### Timeline.Item

时间轴的每一个节点。

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| color | 指定圆圈颜色blue, red, green，或自定义的色值 | 类型string默认值blue |
| dot | 自定义时间轴点 | 类型string\|ReactNode默认值- |
