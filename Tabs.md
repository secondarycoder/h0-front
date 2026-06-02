---
source: hzero-dev-skill/references/llms.txt
file: Tabs.md
originalPath: doc\Tabs.md
---

# Tabs 标签页

选项卡切换组件。

- 个性化，控制页签顺序、重命名等
- 关联数据源，校验提示及定位
- 分组，分组展示不同类 Tabs

## 何时使用

提供平级的区域将大块内容进行收纳和展现，保持界面整洁。

Choerodon UI 依次提供了三级选项卡，分别用于不同的场景。

- 卡片式的页签，提供可关闭的样式，常用于容器顶部。
- 标准线条式页签，用于容器内部的主功能切换，这是最常用的 Tabs。
- RadioButton可作为更次级的页签来使用。

## 代码演示

## 基本

默认选中第一项。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Tabs } from 'choerodon-ui';

const TabPane = Tabs.TabPane;

function callback(key) {
  console.log(key);
}

ReactDOM.render(
  <Tabs defaultActiveKey="1" onChange={callback}>
    <TabPane tab="Tab 1" key="1">
      Content of Tab Pane 1
    </TabPane>
    <TabPane tab="Tab 2" key="2">
      Content of Tab Pane 2
    </TabPane>
    <TabPane tab="Tab 3" key="3">
      Content of Tab Pane 3
    </TabPane>
  </Tabs>,
  document.getElementById('container'),
);
```

## 禁用

禁用某一项。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Tabs } from 'choerodon-ui';

const TabPane = Tabs.TabPane;

ReactDOM.render(
  <Tabs defaultActiveKey="1">
    <TabPane tab="Tab 1" key="1">
      Tab 1
    </TabPane>
    <TabPane tab="Tab 2" disabled key="2">
      Tab 2
    </TabPane>
    <TabPane tab="Tab 3" key="3">
      Tab 3
    </TabPane>
  </Tabs>,
  document.getElementById('container'),
);
```

## 图标

有图标的标签。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Tabs, Icon } from 'choerodon-ui';

const TabPane = Tabs.TabPane;

ReactDOM.render(
  <Tabs defaultActiveKey="2">
    <TabPane
      tab={
        <span>
          <Icon type="apple" />
          Tab 1
        </span>
      }
      key="1"
    >
      Tab 1
    </TabPane>
    <TabPane
      tab={
        <span>
          <Icon type="android" />
          Tab 2
        </span>
      }
      key="2"
    >
      Tab 2
    </TabPane>
```

## 滑动

可以左右、上下滑动，容纳更多标签。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Tabs, Radio } from 'choerodon-ui';

const TabPane = Tabs.TabPane;

class SlidingTabsDemo extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      mode: 'top',
    };
  }

  handleModeChange = e => {
    const mode = e.target.value;
    this.setState({ mode });
  };

  render() {
    const { mode } = this.state;
    return (
      <div>
        <Radio.Group onChange={this.handleModeChange} value={mode} style={{ marginBottom: 8 }}>
          <Radio.Button value="top">Horizontal</Radio.Button>
          <Radio.Button value="left">Vertical</Radio.Button>
        </Radio.Group>
        <Tabs defaultActiveKey="1" tabPosition={mode} style={{ height: 220 }}>
          <TabPane tab="Tab 1" key="1">
            Content of tab 1
          </TabPane>
          <TabPane tab="Tab 2" key="2">
            Content of tab 2
          </TabPane>
          <TabPane tab="Tab 3" key="3">
            Content of tab 3
          </TabPane>
          <TabPane tab="Tab 4" key="4">
            Content of tab 4
```

## 附加内容

可以在页签右边添加附加操作。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Tabs, Button } from 'choerodon-ui';

const TabPane = Tabs.TabPane;

const operations = <Button>Extra Action</Button>;

ReactDOM.render(
  <Tabs tabBarExtraContent={operations}>
    <TabPane tab="Tab 1" key="1">
      Content of tab 1
    </TabPane>
    <TabPane tab="Tab 2" key="2">
      Content of tab 2
    </TabPane>
    <TabPane tab="Tab 3" key="3">
      Content of tab 3
    </TabPane>
  </Tabs>,
  document.getElementById('container'),
);
```

## 大小

大号页签用在页头区域，小号用在弹出框等较狭窄的容器内。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Tabs, Radio } from 'choerodon-ui';

const { TabPane } = Tabs;

class Demo extends React.Component {
  state = { size: 'small' };

  onChange = e => {
    this.setState({ size: e.target.value });
  };

  render() {
    const { size } = this.state;
    return (
      <div>
        <Radio.Group value={size} onChange={this.onChange} style={{ marginBottom: 16 }}>
          <Radio.Button value="small">Small</Radio.Button>
          <Radio.Button value="default">Default</Radio.Button>
          <Radio.Button value="large">Large</Radio.Button>
        </Radio.Group>
        <Tabs defaultActiveKey="1" size={size}>
          <TabPane tab="Tab 1" key="1">
            Content of tab 1
          </TabPane>
          <TabPane tab="Tab 2" key="2">
            Content of tab 2
          </TabPane>
          <TabPane tab="Tab 3" key="3">
            Content of tab 3
          </TabPane>
```

## 位置

有四个位置，tabPosition="left|right|top|bottom"。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Tabs, Select } from 'choerodon-ui';

const TabPane = Tabs.TabPane;
const Option = Select.Option;

class Demo extends React.Component {
  state = {
    tabPosition: 'top',
  };

  changeTabPosition = tabPosition => {
    this.setState({ tabPosition });
  };

  render() {
    return (
      <div>
        <div style={{ marginBottom: 16 }}>
          Tab position：
          <Select
            value={this.state.tabPosition}
            onChange={this.changeTabPosition}
            dropdownMatchSelectWidth={false}
          >
            <Option value="top">top</Option>
            <Option value="bottom">bottom</Option>
            <Option value="left">left</Option>
            <Option value="right">right</Option>
          </Select>
        </div>
        <Tabs tabPosition={this.state.tabPosition}>
          <TabPane tab="Tab 1" key="1">
            Content of Tab 1
          </TabPane>
```

## 卡片式页签

另一种样式的页签，不提供对应的垂直样式。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Tabs } from 'choerodon-ui';

const TabPane = Tabs.TabPane;

function callback(key) {
  console.log(key);
}

ReactDOM.render(
  <Tabs onChange={callback} type="card">
    <TabPane tab="Tab 1" key="1">
      Content of Tab Pane 1
    </TabPane>
    <TabPane tab="Tab 2" key="2">
      Content of Tab Pane 2
    </TabPane>
    <TabPane tab="Tab 3" key="3">
      Content of Tab Pane 3
    </TabPane>
  </Tabs>,
  document.getElementById('container'),
);
```

## 新增和关闭页签

只有卡片样式的页签支持新增和关闭选项。使用closable={false}禁止关闭。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Tabs } from 'choerodon-ui';

const TabPane = Tabs.TabPane;

class Demo extends React.Component {
  constructor(props) {
    super(props);
    this.newTabIndex = 0;
    const panes = [
      { title: 'Tab 1', content: 'Content of Tab 1', key: '1' },
      { title: 'Tab 2', content: 'Content of Tab 2', key: '2' },
      { title: 'Tab 3', content: 'Content of Tab 3', key: '3', closable: false },
    ];
    this.state = {
      activeKey: panes[0].key,
      panes,
    };
  }

  onChange = activeKey => {
    this.setState({ activeKey });
  };

  onEdit = (targetKey, action) => {
    this[action](targetKey);
  };

  add = () => {
```

## 卡片式页签容器

用于容器顶部，需要一点额外的样式覆盖。

Content of Tab Pane 1

Content of Tab Pane 1

Content of Tab Pane 1

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Tabs } from 'choerodon-ui';

const TabPane = Tabs.TabPane;

ReactDOM.render(
  <div className="card-container">
    <Tabs type="card">
      <TabPane tab="Tab Title 1" key="1">
        <p>Content of Tab Pane 1</p>
        <p>Content of Tab Pane 1</p>
        <p>Content of Tab Pane 1</p>
      </TabPane>
      <TabPane tab="Tab Title 2" key="2">
        <p>Content of Tab Pane 2</p>
        <p>Content of Tab Pane 2</p>
        <p>Content of Tab Pane 2</p>
      </TabPane>
      <TabPane tab="Tab Title 3" key="3">
        <p>Content of Tab Pane 3</p>
        <p>Content of Tab Pane 3</p>
        <p>Content of Tab Pane 3</p>
      </TabPane>
    </Tabs>
  </div>,
  document.getElementById('container'),
);
```

## 自定义新增页签触发器

隐藏默认的页签增加图标，给自定义触发器绑定事件。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Tabs, Button } from 'choerodon-ui';

const TabPane = Tabs.TabPane;

class Demo extends React.Component {
  constructor(props) {
    super(props);
    this.newTabIndex = 0;
    const panes = [
      { title: 'Tab 1', content: 'Content of Tab Pane 1', key: '1' },
      { title: 'Tab 2', content: 'Content of Tab Pane 2', key: '2' },
    ];
    this.state = {
      activeKey: panes[0].key,
      panes,
    };
  }

  onChange = activeKey => {
    this.setState({ activeKey });
  };

  onEdit = (targetKey, action) => {
    this[action](targetKey);
  };

  add = () => {
    const panes = this.state.panes;
```

## 分组

分组展示不同类 Tabs。

- Group 1
- Group 2

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Tabs, Radio } from 'choerodon-ui';

const { TabPane, TabGroup } = Tabs;

function callback(key) {
  console.log(key);
}

const App = () => {
  const [mode, setMode] = React.useState('top');
  const handleChange = React.useCallback((e) => setMode(e.target.value), []);
  return (
    <>
      <Radio.Group
        onChange={handleChange}
        value={mode}
        style={{ marginBottom: 8 }}
      >
        <Radio.Button value="top">Horizontal</Radio.Button>
        <Radio.Button value="left">Vertical</Radio.Button>
      </Radio.Group>
      <Tabs
        keyboard={false}
        defaultActiveKey="1"
        onChange={callback}
        tabPosition={mode}
        customizable
        customizedCode="customized-group"
      >
        <TabGroup tab="Group 1" key="group-1" defaultActiveKey="2">
          <TabPane tab="Tab A" key="1" count={117}>
            Content of Tab Pane 1
          </TabPane>
```

## 个性化

支持对 Tabs 的各项属性进行配置并个性化存储。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Tabs } from 'choerodon-ui';

const { TabPane } = Tabs;

function callback(key) {
  console.log(key);
}

const App = () => {
  const tabARender = React.useCallback(
    (title) => <span style={{ color: 'red' }}>{title}</span>,
    [],
  );
  const [activeKey, setActiveKey] = React.useState('1');
  const handleChange = React.useCallback((key) => {
    setActiveKey(key);
    callback(key);
  }, []);
  return (
    <Tabs
      keyboard={false}
      activeKey={activeKey}
      onChange={handleChange}
      customizable
      customizedCode="customized"
    >
      <TabPane tab={tabARender} title="Tab A" key="1" count={117}>
        Content of Tab Pane 1
```

## 绑定数据源

页签结合数据源，控制是否可切换。

- Group 1
- Group 2

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { observer } from 'mobx-react-lite';
import { Tabs } from 'choerodon-ui';
import { useDataSet, Button, Form, TextField } from 'choerodon-ui/pro';

const { TabPane } = Tabs;
const { TabGroup } = Tabs;

const App = observer(() => {
  const ds = useDataSet(
    () => ({
      autoCreate: true,
      fields: [{ name: 'name', required: true, label: '姓名' }],
      events: {
        validate: async ({ dataSet, result }) => {
          dataSet.setState('disabled', !(await result));
        },
      },
    }),
    [],
  );
  return (
    <>
      <Button onClick={() => ds.validate()}>validate</Button>
      <Tabs>
        <TabGroup tab="Group 1">
          <TabPane tab="Auto expand by dataSet" key="1" dataSet={ds}>
            <Form dataSet={ds}>
              <TextField name="name" />
            </Form>
          </TabPane>
          <TabPane
            tab="Auto expand by context but need forceRender"
            key="2"
            disabled={ds.getState('disabled')}
```

## 柔性布局

当为整个Tabs设置固定高度或者使用flex=1撑满整个外部容器时，内部标签头部能固定而内容柔性并出现滚动条。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Tabs, Select } from 'choerodon-ui';

const { TabPane } = Tabs;
const { Option } = Select;

function callback(key) {
  console.log(key);
}

const App = () => {
  const [mode, setMode] = React.useState('top');

  return (
    <div>
      <div style={{ marginBottom: 16 }}>
        Tab position：
        <Select
          value={mode}
          onChange={setMode}
          dropdownMatchSelectWidth={false}
        >
          <Option value="top">top</Option>
          <Option value="bottom">bottom</Option>
          <Option value="left">left</Option>
          <Option value="right">right</Option>
        </Select>
      </div>
      <Tabs
        defaultActiveKey="1"
        onChange={callback}
        flex
        tabPosition={mode}
        style={{ height: 300 }}
      >
        <TabPane tab="Tab 1" key="1">
          <div style={{ height: 400 }}>Content of Tab Pane 1</div>
        </TabPane>
        <TabPane tab="Tab 2" key="2">
          Content of Tab Pane 2
        </TabPane>
        <TabPane tab="Tab 3" key="3">
          Content of Tab Pane 3
```

## 校验限制跳转

结合数据源，校验限制页签跳转的不同交互示例。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { observer } from 'mobx-react-lite';
import { Tabs } from 'choerodon-ui';
import { useDataSet, Button, Form, TextField, message } from 'choerodon-ui/pro';

const { TabPane } = Tabs;

const App = observer(() => {
  const ds = useDataSet(
    () => ({
      autoCreate: true,
      fields: [{ name: 'name', required: true, label: '姓名' }],
      events: {
        validate: async ({ dataSet, result }) => {
          dataSet.setState('disabled', !(await result));
        },
      },
    }),
    [],
  );
  const handleTabClick = React.useCallback((key) => {
    console.log('key', key);
    if (key === '2' && ds.getState('disabled')) {
      const validationMessage = ds.current
        .getValidationErrors()
        .map((error) => error.errors[0].validationMessage)
        .join(' ');
      message.warning(validationMessage);
    } else {
      ds.setState('activeKey', key);
    }
  }, []);
  return (
    <>
      <Button onClick={() => ds.validate()}>validate</Button>
```

## 校验定位页签

结合数据源，校验后设置页签跳转交互示例。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { observer } from 'mobx-react-lite';
import { Tabs } from 'choerodon-ui';
import { useDataSet, Button, Form, TextField } from 'choerodon-ui/pro';

const { TabPane } = Tabs;

const App = observer(() => {
  const ds = useDataSet(
    () => ({
      autoCreate: true,
      fields: [{ name: 'name', required: true, label: '姓名DS-1' }],
    }),
    [],
  );
  const ds2 = useDataSet(
    () => ({
      autoCreate: true,
      fields: [{ name: 'name', required: true, label: '姓名DS-2' }],
    }),
    [],
  );

  const handleTabClick = React.useCallback((key) => {
    console.log('key', key);
    ds.setState('activeKey', key);
  }, []);

  return (
    <>
      <Button
        onClick={async () => {
          const result1 = await ds.validate();
          const result2 = await ds2.validate();
          if (result1 === false) {
```

## 可拖拽标签

使用 renderTabBar 属性 和 dnd-kit 实现标签可拖拽。

```javascript
import React, { useState } from 'react';
import ReactDOM from 'react-dom';
import { Tabs } from 'choerodon-ui';
import { TextField } from 'choerodon-ui/pro';
import {
  DndContext,
  PointerSensor,
  useSensor,
  DragEndEvent,
} from '@dnd-kit/core';
import {
  arrayMove,
  horizontalListSortingStrategy,
  SortableContext,
  useSortable,
} from '@dnd-kit/sortable';
import { CSS } from '@dnd-kit/utilities';

const DraggableTabNode = ({ ...props }) => {
  const {
    attributes,
    listeners,
    setNodeRef,
    transform,
    transition,
  } = useSortable({
    id: props['data-node-key'],
  });

  const style = {
    ...props.style,
    transform: CSS.Transform.toString(transform && { ...transform, scaleX: 1 }),
    transition: transition || 'none',
    cursor: 'move',
  };
```

## API

### Tabs

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| activeKey | 当前激活 tab 面板的 key | 类型string默认值无 |
| animated | 是否使用动画切换 Tabs，在tabPosition=top\|bottom时有效 | 类型boolean {inkBar:boolean, tabPane:boolean}默认值true, type="card" 时为 false |
| defaultActiveKey | 初始化选中面板的 key，如果没有设置 activeKey | 类型string默认值第一个面板 |
| hideAdd | 是否隐藏加号图标，在type="editable-card"时有效 | 类型boolean默认值false |
| hideOnlyGroup | 是否隐藏单独的组 | 类型boolean默认值false版本1.4.5 |
| size | 大小，提供largedefault和small三种大小 | 类型string默认值'default' |
| tabBarExtraContent | tab bar 上额外的元素 | 类型React.ReactNode默认值无 |
| tabBarStyle | tab bar 的样式对象 | 类型object |
| inkBarStyle | ink bar 的样式对象 | 类型object版本1.4.5 |
| tabPosition | 页签位置，可选值有toprightbottomleft | 类型string默认值'top' |
| type | 页签的基本样式，可选line、card、editable-card、second-level(1.5.0) 类型 | 类型string默认值'line' |
| onChange | 切换面板的回调 | 类型(activeKey) => void默认值无 |
| onEdit | 新增和删除页签的回调，在type="editable-card"时有效 | 类型(targetKey, action): void默认值无 |
| onTabClick | tab 被点击的回调 | 类型(tabKey) => void默认值无 |
| tabBarGutter | tabs 之间的间隙 | 类型number默认值无 |
| keyboard | keyboard events | 类型boolean默认值true |
| customizable | 是否显示个性化设置入口按钮 | 类型boolean版本1.4.5 |
| customizedCode | 个性化编码，设置后默认将会存储列拖拽等个性化设置更改到 localStorage，如果要存储到后端, 请重写全局配置中的表格个性化钩子：customizedSavecustomizedLoad | 类型string版本1.4.5 |
| tabDraggable | <个性化>是否可拖拽 | 类型boolean默认值true版本1.5.0 |
| tabTitleEditable | <个性化>是否可编辑标题 | 类型boolean默认值true版本1.5.0 |
| tabCountHideable | <个性化>是否可隐藏计数 | 类型boolean默认值true版本1.5.0 |
| defaultChangeable | <个性化>是否可改变默认显示 | 类型boolean默认值true版本1.5.0 |
| restoreDefault | <个性化>是否开启恢复默认 | 类型boolean默认值true版本1.6.3 |
| showMore | 页签超过容器宽度是否显示更多 | 类型boolean默认值false版本1.5.0-beta.0 |
| flex | 是否柔性布局 | 类型boolean版本1.5.4 |
| renderTabBar | 替换 TabBar，用于二次封装标签头。DefaultTabBar 为组件库默认 TabBar 组件，props 为组件默认参数 | 类型(props: TabBarProps, DefaultTabBar: React.ComponentType) => React.ReactElement版本1.6.5 |
| showMorePopupClassName | showMore 下拉 popup 的自定义类名 | 类型string版本1.6.5 |
| showInvalidTips | 是否开启 DataSet 校验 | 类型boolean默认值全局配置tabsShowInvalidTips版本1.6.5 |

### Tabs.TabPane

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| forceRender | 被隐藏时是否渲染 DOM 结构 | 类型boolean默认值false |
| key | 对应 activeKey | 类型string默认值无 |
| tab | 选项卡头显示文字或钩子 | 类型string\|ReactNode (title) => ReactNode默认值无版本1.4.5 |
| title | 选项卡头显示文字 | 类型string默认值无版本1.4.5 |
| disabled | 是否禁用 | 类型boolean默认值无 |
| count | 选项卡头内显示数字 | 类型number\| () => number默认值无 |
| countRenderer | 数字渲染器 | 类型({ text, count, overflowCount }) => ReactNode默认值({ text if (text) return text; }版本1.5.0-beta.0 |
| overflowCount | 展示封顶的数字值 | 类型number默认值99 |
| showCount | 显示数字 | 类型boolean默认值true版本1.4.5 |
| dataSet | 数据集对象，当数据集校验失败时会出现提示标记 | 类型DataSet DataSet[]版本1.5.3 |
| hidden | 是否隐藏 | 类型boolean默认值false版本1.5.7 |

### Tabs.TabGroup

1.4.4 版本支持

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| tab | 选项组显示文字 | 类型string\|ReactNode默认值无 |
| disabled | 是否禁用 | 类型boolean默认值无 |
| dot | 是否显示小红点 | 类型boolean默认值无 |
| defaultActiveKey | 初始化组时默认展示的 TabPane 对应的 key | 类型string默认值无 |
| hidden | 是否隐藏 | 类型boolean默认值false |
