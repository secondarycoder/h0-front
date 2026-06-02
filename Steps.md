---
source: hzero-dev-skill/references/llms.txt
file: Steps.md
originalPath: doc\Steps.md
---

# Steps 步骤条

引导用户按照流程完成任务的导航条。

## 何时使用

当任务复杂或者存在先后关系时，将其分解成一系列步骤，从而简化任务。

## 代码演示

## 基本用法

简单的步骤条。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Steps } from 'choerodon-ui';

const Step = Steps.Step;

ReactDOM.render(
  <Steps current={1}>
    <Step title="Finished" description="This is a description." />
    <Step title="In Progress" description="This is a description." />
    <Step title="Waiting" description="This is a description." />
  </Steps>,
  document.getElementById('container'),
);
```

## 迷你版

迷你版的步骤条，通过设置<Steps size="small">启用.

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Steps } from 'choerodon-ui';

const Step = Steps.Step;

ReactDOM.render(
  <Steps size="small" current={1}>
    <Step title="Finished" />
    <Step title="In Progress" />
    <Step title="Waiting" />
  </Steps>,
  document.getElementById('container'),
);
```

## 带图标的步骤条

通过设置Steps.Step的icon属性，可以启用自定义图标。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Steps, Icon } from 'choerodon-ui';

const Step = Steps.Step;

ReactDOM.render(
  <Steps>
    <Step status="finish" title="Login" icon={<Icon type="person_outline" />} />
    <Step status="finish" title="Verification" icon={<Icon type="panorama_vertical" />} />
    <Step status="process" title="Pay" icon={<Icon type="schedule" />} />
    <Step status="wait" title="Done" icon={<Icon type="tag_faces" />} />
  </Steps>,
  document.getElementById('container'),
);
```

## 步骤切换

通常配合内容及按钮使用，表示一个流程的处理进度。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Steps, Button, message } from 'choerodon-ui';

const Step = Steps.Step;

const steps = [
  {
    title: 'First',
    content: 'First-content',
  },
  {
    title: 'Second',
    content: 'Second-content',
  },
  {
    title: 'Last',
    content: 'Last-content',
  },
];

class App extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      current: 0,
    };
  }

  next() {
    const current = this.state.current + 1;
    this.setState({ current });
  }

  prev() {
    const current = this.state.current - 1;
    this.setState({ current });
  }

  render() {
    const { current } = this.state;
```

## 竖直方向的步骤条

简单的竖直方向的步骤条。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Steps } from 'choerodon-ui';

const Step = Steps.Step;

ReactDOM.render(
  <Steps direction="vertical" current={1}>
    <Step title="Finished" description="This is a description." />
    <Step title="In Progress" description="This is a description." />
    <Step title="Waiting" description="This is a description." />
  </Steps>,
  document.getElementById('container'),
);
```

## 竖直方向的小型步骤条

简单的竖直方向的小型步骤条。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Steps } from 'choerodon-ui';

const Step = Steps.Step;

ReactDOM.render(
  <Steps direction="vertical" size="small" current={1}>
    <Step title="Finished" description="This is a description." />
    <Step title="In Progress" description="This is a description." />
    <Step title="Waiting" description="This is a description." />
  </Steps>,
  document.getElementById('container'),
);
```

## 步骤运行错误

使用 Steps 的status属性来指定当前步骤的状态。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Steps } from 'choerodon-ui';

const Step = Steps.Step;

ReactDOM.render(
  <Steps current={1} status="error">
    <Step title="Finished" description="This is a description" />
    <Step title="In Process" description="This is a description" />
    <Step title="Waiting" description="This is a description" />
  </Steps>,
  document.getElementById('container'),
);
```

## 点状步骤条

包含步骤点的进度条。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Steps } from 'choerodon-ui';

const Step = Steps.Step;

ReactDOM.render(
  <Steps progressDot current={1}>
    <Step title="Finished" description="This is a description." />
    <Step title="In Progress" description="This is a description." />
    <Step title="Waiting" description="This is a description." />
  </Steps>,
  document.getElementById('container'),
);
```

## 自定义点状步骤条

为点状步骤条增加自定义展示。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Steps, Popover } from 'choerodon-ui';

const Step = Steps.Step;

const customDot = (dot, { status, index }) => (
  <Popover
    content={
      <span>
        step {index} status: {status}
      </span>
    }
  >
    {dot}
  </Popover>
);

ReactDOM.render(
  <Steps current={1} progressDot={customDot}>
    <Step title="Finished" description="You can hover on the dot." />
    <Step title="In Progress" description="You can hover on the dot." />
    <Step title="Waiting" description="You can hover on the dot." />
    <Step title="Waiting" description="You can hover on the dot." />
  </Steps>,
  document.getElementById('container'),
);
```

## 导航步骤条

导航条样式的步骤条。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Steps, Button, message } from 'choerodon-ui';

const { Step } = Steps;

const stepsList = [];

for (let i = 1; i <= 17; i += 1) {
  stepsList.push({
    title: `导航-${i}`,
    content: `${i}`,
  });
}

class App extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      current: 0,
    };
  }

  onChange = (current) => {
    this.setState({
      current,
    });
  };

  onClickItem = (e) => {
    console.log(e);
  };

  next() {
    const { current } = this.state;
    this.setState({ current: current + 1 });
  }

  prev() {
    const { current } = this.state;
    this.setState({ current: current - 1 });
```

## API

```jsx
<Steps>
  <Step title="第一步" />
  <Step title="第二步" />
  <Step title="第三步" />
</Steps>
```

### Steps

整体步骤条。

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| current | 指定当前步骤，从 0 开始记数。在子 Step 元素中，可以通过status属性覆盖状态 | 类型number默认值0 |
| direction | 指定步骤条方向。目前支持水平（horizontal）和竖直（vertical）两种方向 | 类型string默认值horizontal |
| progressDot | 点状步骤条，可以设置为一个 function | 类型Boolean or (iconDot, {index, status, title, description}) => ReactNode默认值false |
| size | 指定大小，目前支持普通（default）和迷你（small） | 类型string默认值default |
| status | 指定当前步骤的状态，可选waitprocessfinisherror | 类型string默认值process |
| headerRender | 头部对应渲染 | 类型headerRender?: () => React.ReactElement<any> |
| headerIcon | 头部对应icon | 类型string |
| headerText | 头部对应描述 | 类型string |
| type | 步骤条类型，有default和navigation两种,navigation类型只在横向时支持 | 类型string默认值default版本1.5.0-beta.0 |
| onChange | 点击切换步骤时触发 | 类型function默认值(current) => void版本1.5.0-beta.0 |

### Steps.Group

### Steps.Step

步骤条内的每一个步骤。

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| description | 步骤的详情描述，可选 | 类型string\|ReactNode默认值- |
| icon | 步骤图标的类型，可选 | 类型string\|ReactNode默认值- |
| status | 指定状态。当不配置该属性时，会使用 Steps 的current来自动指定状态。可选：waitprocessfinisherror | 类型string默认值wait |
| title | 标题 | 类型string\|ReactNode默认值- |
