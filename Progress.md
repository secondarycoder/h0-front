---
source: hzero-dev-skill/references/llms.txt
file: Progress.md
originalPath: doc\Progress.md
---

# Progress 进度条

展示操作的当前进度。

## 何时使用

在操作需要较长时间才能完成时，为用户显示该操作的当前进度和状态。

- 当一个操作会打断当前界面，或者需要在后台运行，且耗时可能超过 2 秒时；
- 当需要显示一个操作完成的百分比时。

## 代码演示

## 进度条

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Progress } from 'choerodon-ui/pro';

ReactDOM.render(
  <div>
    <Progress value={40} />
    <Progress value={50} status="active" />
    <Progress value={70} status="exception" />
    <Progress value={50} status="success" />
    <Progress value={40} showInfo={false} />
  </div>,
  document.getElementById('container')
);
```

## 受控

```javascript
import React from 'react';
import ReactDOM from 'react-dom';

import { Progress } from 'choerodon-ui/pro';

class App extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      completed: 0,
      status: 'active',
    };
  }

  componentDidMount() {
    this.timer = setTimeout(() => this.progress(5), 1000);
  }

  componentWillUnmount() {
    clearTimeout(this.timer);
  }

  progress(completed) {
    if (completed > 100) {
      this.setState({
        completed: 100,
        status: 'success',
      });
    } else {
      this.setState({
        completed,
      });
```

## 数据源

绑定数据源。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Progress } from 'choerodon-ui/pro';

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      { name: 'percent', type: 'number', defaultValue: 20 },
    ],
  });

  render() {
    return <Progress dataSet={this.ds} name="percent" />;
  }
}

ReactDOM.render(
  <App />,
  document.getElementById('container')
);
```

## 自定义文字格式

自定义文字格式。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Progress } from 'choerodon-ui/pro';

function format() {
  return 'Done';
}

ReactDOM.render(
  <Progress value={100} format={format} status="success" />,
  document.getElementById('container')
);
```

## 圆形进度条

圆形进度条。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Progress } from 'choerodon-ui/pro';

function format() {
  return 'Done';
}

ReactDOM.render(
  <div>
    <Progress
      style={{ marginRight: 10 }}
      value={75}
      type="circle"
      size="small"
    />
    <Progress
      style={{ marginRight: 10 }}
      value={100}
      type="circle"
      format={format}
      status="success"
    />
    <Progress value={35} type="circle" status="exception" size="large" />
  </div>,
  document.getElementById('container'),
);
```

## 仪表盘进度条

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Progress } from 'choerodon-ui/pro';

ReactDOM.render(
  <div>
    <Progress style={{ marginRight: 10 }} value={75} type="dashboard" />
    <Progress
      style={{ marginRight: 10 }}
      value={100}
      type="dashboard"
      status="success"
    />
    <Progress value={25} type="dashboard" status="exception" />
  </div>,
  document.getElementById('container'),
);
```

## 加载

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Progress } from 'choerodon-ui/pro';

ReactDOM.render(
  <div>
    <Progress style={{ marginRight: 10 }} type="loading" size="small" />
    <Progress style={{ marginRight: 10 }} type="loading" status="success" />
    <Progress type="loading" size="large" status="exception" />
  </div>,
  document.getElementById('container'),
);
```

## 进度圈动态展示

会动的进度条才是好进度条。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Form, Progress, NumberField } from 'choerodon-ui/pro';

class App extends React.Component {
  state = {
    percent: 0,
  };

  render() {
    const { percent } = this.state;
    return (
      <div style={{ display: 'flex' }}>
        <Progress type="circle" percent={percent} />
        <Form style={{ width: 200, paddingTop: 30 }}>
          <NumberField
            label="进度"
            addonAfter="%"
            value={percent}
            onChange={(value) => this.setState({ percent: value })}
            step={1}
            min={0}
            max={100}
          />
        </Form>
      </div>
    );
  }
}

ReactDOM.render(<App />, document.getElementById('container'));
```

## 分段进度条

标准的进度条。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Tooltip, Progress } from 'choerodon-ui/pro';

ReactDOM.render(
  <Tooltip title="3 done / 3 in progress / 4 to do">
    <Progress percent={60} successPercent={30} />
  </Tooltip>,
  document.getElementById('container'),
);
```

## API

Progress 的属性说明如下：

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| value | 当前百分比值，同 percent,受控。 | 类型number |
| dataSet | 数据源 | 类型DataSet |
| name | 字段名 | 类型string |
| format | 内容的模板函数 | 类型function(percent)默认值percent => percent '%' |
| gapDegree(type=circle) | 圆形进度条缺口角度，可选值0~360 | 类型number默认值0 |
| gapPosition(type=circle) | 圆形进度条缺口位置 | 类型Enum('top', 'bottom', 'left', 'right')默认值top |
| percent | 百分比 | 类型number默认值0 |
| showInfo | 是否显示进度数值或状态图标 | 类型boolean默认值true |
| showPointer(type=dashboard) | 是否显示指针 | 类型boolean默认值false |
| status | 状态，可选:successexceptionactive | 类型string |
| strokeWidth(type=line) | 进度条的宽度，单位 px | 类型number默认值10 |
| strokeWidth(type=circle) | 圆形进度条线的宽度，单位是进度条画布宽度的百分比 | 类型number默认值6 |
| type | 类型, 可选linecircledashboardloading | 类型string默认值line |
| width(type=circle) | 圆形进度条画布的宽度, 单位 px | 类型number默认值132 |
| successPercent | 已完成的分段百分比,type=line时有效 | 类型number默认值0 |
| strokeColor | 进度条的色彩 | 类型string |
