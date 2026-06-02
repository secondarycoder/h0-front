---
source: hzero-dev-skill/references/llms.txt
file: Collapse.md
originalPath: doc\Collapse.md
---

# Collapse 折叠面板

可以折叠/展开的内容区域。

- 可关联数据源 DataSet，校验后自动展开、定位

## 何时使用

- 对复杂区域进行分组和隐藏，保持页面的整洁。
- 手风琴是一种特殊的折叠面板，只允许单个内容区域展开。

## 代码演示

## 折叠面板

可以同时展开多个面板，这个例子默认展开了第一个。

A dog is a type of domesticated animal.
  Known for its loyalty and faithfulness,
  it can be found as a welcome guest in many households across the world.

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Collapse } from 'choerodon-ui';

const Panel = Collapse.Panel;

function callback(key) {
  console.log(key);
}

const text = `
  A dog is a type of domesticated animal.
  Known for its loyalty and faithfulness,
  it can be found as a welcome guest in many households across the world.
`;

ReactDOM.render(
  <Collapse defaultActiveKey={['1']} onChange={callback}>
    <Panel header="This is panel header 1" key="1">
      <p>{text}</p>
    </Panel>
    <Panel header="This is panel header 2" key="2">
      <p>{text}</p>
    </Panel>
    <Panel header="This is panel header 3" key="3" disabled>
      <p>{text}</p>
    </Panel>
  </Collapse>,
  document.getElementById('container'),
);
```

## 手风琴

手风琴，每次只打开一个 tab。默认打开第一个。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Collapse } from 'choerodon-ui';

const Panel = Collapse.Panel;

const text = `
  A dog is a type of domesticated animal.
  Known for its loyalty and faithfulness,
  it can be found as a welcome guest in many households across the world.
`;

ReactDOM.render(
  <Collapse accordion>
    <Panel header="This is panel header 1" key="1">
      <p>{text}</p>
    </Panel>
    <Panel header="This is panel header 2" key="2">
      <p>{text}</p>
    </Panel>
    <Panel header="This is panel header 3" key="3">
      <p>{text}</p>
    </Panel>
  </Collapse>,
  document.getElementById('container'),
);
```

## 面板嵌套

嵌套折叠面板。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Collapse } from 'choerodon-ui';

const Panel = Collapse.Panel;

function callback(key) {
  console.log(key);
}

const text = `
  A dog is a type of domesticated animal.
  Known for its loyalty and faithfulness,
  it can be found as a welcome guest in many households across the world.
`;

ReactDOM.render(
  <Collapse onChange={callback}>
    <Panel header="This is panel header 1" key="1">
      <Collapse defaultActiveKey="1">
        <Panel header="This is panel nest panel" key="1">
          <p>{text}</p>
        </Panel>
      </Collapse>
    </Panel>
    <Panel header="This is panel header 2" key="2">
      <p>{text}</p>
    </Panel>
    <Panel header="This is panel header 3" key="3">
      <p>{text}</p>
    </Panel>
  </Collapse>,
  document.getElementById('container'),
);
```

## 自定义面板

自定义各个面板的背景色、圆角和边距。

A dog is a type of domesticated animal.
  Known for its loyalty and faithfulness,
  it can be found as a welcome guest in many households across the world.

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Collapse } from 'choerodon-ui';

const Panel = Collapse.Panel;

const text = `
  A dog is a type of domesticated animal.
  Known for its loyalty and faithfulness,
  it can be found as a welcome guest in many households across the world.
`;

const customPanelStyle = {
  background: '#f7f7f7',
  borderRadius: 4,
  marginBottom: 24,
  border: 0,
  overflow: 'hidden',
};

ReactDOM.render(
  <Collapse bordered={false} defaultActiveKey={['1']}>
    <Panel header="This is panel header 1" key="1" style={customPanelStyle}>
      <p>{text}</p>
    </Panel>
    <Panel header="This is panel header 2" key="2" style={customPanelStyle}>
      <p>{text}</p>
    </Panel>
    <Panel header="This is panel header 3" key="3" style={customPanelStyle}>
      <p>{text}</p>
    </Panel>
  </Collapse>,
  document.getElementById('container'),
);
```

## 隐藏箭头

你可以通过showArrow={false}隐藏CollapsePanel组件的箭头图标。

A dog is a type of domesticated animal.
  Known for its loyalty and faithfulness,
  it can be found as a welcome guest in many households across the world.

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Collapse } from 'choerodon-ui';

const Panel = Collapse.Panel;

function callback(key) {
  console.log(key);
}

const text = `
  A dog is a type of domesticated animal.
  Known for its loyalty and faithfulness,
  it can be found as a welcome guest in many households across the world.
`;

ReactDOM.render(
  <Collapse defaultActiveKey={['1']} onChange={callback}>
    <Panel header="This is panel header with arrow icon" key="1">
      <p>{text}</p>
    </Panel>
    <Panel showArrow={false} header="This is panel header with no arrow icon" key="2">
      <p>{text}</p>
    </Panel>
  </Collapse>,
  document.getElementById('container'),
);
```

## 简洁风格

一套没有边框的简洁样式。

A dog is a type of domesticated animal. Known for its loyalty and faithfulness, it can be found as a welcome guest in many households across the world.

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Collapse } from 'choerodon-ui';

const Panel = Collapse.Panel;

const text = (
  <p style={{ paddingLeft: 24 }}>
    A dog is a type of domesticated animal. Known for its loyalty and faithfulness, it can be found
    as a welcome guest in many households across the world.
  </p>
);

ReactDOM.render(
  <Collapse bordered={false} defaultActiveKey={['1']}>
    <Panel header="This is panel header 1" key="1">
      {text}
    </Panel>
    <Panel header="This is panel header 2" key="2">
      {text}
    </Panel>
    <Panel header="This is panel header 3" key="3">
      {text}
    </Panel>
  </Collapse>,
  document.getElementById('container'),
);
```

## 自定义图标

自定义图标、位置、点击触发区域。

A dog is a type of domesticated animal.
  Known for its loyalty and faithfulness,
  it can be found as a welcome guest in many households across the world.

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Collapse } from 'choerodon-ui';

const Panel = Collapse.Panel;

function callback(key) {
  console.log(key);
}

const text = `
  A dog is a type of domesticated animal.
  Known for its loyalty and faithfulness,
  it can be found as a welcome guest in many households across the world.
`;

ReactDOM.render(
  <Collapse
    defaultActiveKey={['1']}
    onChange={callback}
    trigger="icon"
    expandIconPosition="right"
    expandIcon="text"
  >
    <Panel header="This is panel header 1" key="1">
      <p>{text}</p>
    </Panel>
    <Panel header="This is panel header 2" key="2">
      <p>{text}</p>
    </Panel>
    <Panel header="This is panel header 3" key="3" disabled>
      <p>{text}</p>
    </Panel>
  </Collapse>,
  document.getElementById('container'),
```

## 绑定数据源

面板结合数据源。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Collapse } from 'choerodon-ui';
import { useDataSet, Button, Form, TextField } from 'choerodon-ui/pro';

const Panel = Collapse.Panel;

const App = () => {
  const ds = useDataSet(
    () => ({
      autoCreate: true,
      fields: [{ name: 'name', required: true, label: '姓名' }],
    }),
    [],
  );

  return (
    <>
      <Button onClick={() => ds.validate()}>validate</Button>
      <Collapse>
        <Panel header="Auto expand by dataSet" key="1" dataSet={ds}>
          <Form dataSet={ds}>
            <TextField name="name" />
          </Form>
        </Panel>
        <Panel
          header="Auto expand by context but need forceRender"
          key="2"
          forceRender
        >
          <Form dataSet={ds}>
            <TextField name="name" />
          </Form>
        </Panel>
        <Panel
          header="Disabled will not auto expand"
```

## 指定区域展开

可指定点击 icon、header 区域进行展开，设置 disabled 则禁用。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Collapse } from 'choerodon-ui';

const { Panel } = Collapse;

const text = `
  A dog is a type of domesticated animal.
  Known for its loyalty and faithfulness,
  it can be found as a welcome guest in many households across the world.
`;

ReactDOM.render(
  <>
    <Collapse collapsible="icon">
      <Panel header="This panel can't be collapsed" key="1">
        <p>{text}</p>
      </Panel>
    </Collapse>
    <br />
    <Collapse>
      <Panel collapsible="icon" header="This panel can't be collapsed" key="1">
        <p>{text}</p>
      </Panel>
    </Collapse>
    <br />
    <Collapse collapsible="header">
      <Panel
        collapsible="disabled"
        header="This panel can't be collapsed"
        key="1"
      >
        <p>{text}</p>
      </Panel>
    </Collapse>
    <br />
    <Collapse collapsible="disabled">
      <Panel
        collapsible="header"
        header="This panel can't be collapsed"
        key="1"
      >
        <p>{text}</p>
      </Panel>
    </Collapse>
```

## API

### Collapse

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| activeKey | 当前激活 tab 面板的 key | 类型string[]\|string默认值默认无，accordion模式下默认第一个元素 |
| defaultActiveKey | 初始化选中面板的 key | 类型string默认值无 |
| onChange | 切换面板的回调 | 类型Function默认值无 |
| bordered | 带边框风格的折叠面板 | 类型boolean默认值true |
| accordion | 手风琴模式 | 类型boolean默认值false |
| expandIcon | 自定义切换图标 | 类型(panelProps) => ReactNode \|text(预置icon 展开收起文字)默认值无 |
| expandIconPosition | 设置图标位置 | 类型left\|right\|text-right默认值left |
| destroyInactivePanel | 销毁折叠隐藏的面板 | 类型boolean默认值false |
| collapsible | 所有子面板是否可折叠或指定可折叠触发区域（1.5.7 以下版本使用 trigger 属性） | 类型header\|icon\|disabled版本1.5.7 |
| ghost | 使折叠面板透明且无边框 | 类型boolean默认值false |

### Collapse.Panel

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| disabled | 禁用后的面板展开与否将无法通过用户交互改变 | 类型boolean默认值false |
| header | 面板头内容 | 类型string\|ReactNode默认值无 |
| key | 对应 activeKey | 类型string默认值无 |
| forceRender | 被隐藏时是否渲染 DOM 结构 | 类型boolean默认值false |
| showArrow | 是否展示当前面板上的箭头 | 类型boolean默认值true |
| extra | 自定义渲染每个面板右上角的内容 | 类型ReactNode默认值无 |
| dataSet | 数据集对象，当数据集校验失败时会自动展开 | 类型DataSet DataSet[]版本1.5.3 |
| collapsible | 是否可折叠或指定可折叠触发区域，优先级高于 disabled | 类型header\|icon\|disabled版本1.5.7 |
| hidden | 是否隐藏 | 类型boolean默认值false版本1.5.7 |
