---
source: hzero-dev-skill/references/llms.txt
file: Tree.md
originalPath: doc\Tree.md
---

# Tree 树形控件

## 何时使用

文件夹、组织架构、生物分类、国家地区等等，世间万物的大多数结构都是树形结构。使用树控件可以完整展现其中的层级关系，并具有展开收起选择等交互功能。

- Tree 组件关联 dataSet，数据形式可采用打平或属性嵌套的结构。打平数据通过 Id 和 parentId 字段声明来帮助组件内部构成树形处理嵌套数据通过 childrenField 字段声明来帮助组件内部构成树形处理字段属性详解：https://open.hand-china.com/choerodon-ui/zh/datasetapi/dataset-props/id-field官网 mock 源数据https://github.com/open-hand/choerodon-ui/blob/master/site/theme/mock/tree.js

## 代码演示

## 绑定数据源

绑定数据源。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Tree } from 'choerodon-ui/pro';

function nodeRenderer({ record }) {
  return record.get('text');
}

class App extends React.Component {
  ds = new DataSet({
    primaryKey: 'id',
    queryUrl: '/tree.mock',
    autoQuery: true,
    parentField: 'parentId',
    expandField: 'expand',
    idField: 'id',
    fields: [
      { name: 'id', type: 'number' },
      { name: 'expand', type: 'boolean' },
      { name: 'parentId', type: 'number' },
    ],
    events: {
      select: ({ record, dataSet }) => console.log('select', record, dataSet),
      unSelect: ({ record, dataSet }) =>
        console.log('unSelect', record, dataSet),
    },
  });

  render() {
    return (
      <Tree
        showLine={{
          showLeafIcon: false,
        }}
        showIcon={false}
        dataSet={this.ds}
        checkable
        renderer={nodeRenderer}
      />
    );
  }
}

ReactDOM.render(<App />, document.getElementById('container'));
```

## check和expand使用

expand 和 check 可以配合dataSet的使用方法

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Tree } from 'choerodon-ui/pro';
import { Row, Col } from 'choerodon-ui';

function nodeRenderer({ record }) {
  return record.get('text');
}

class App extends React.Component {
  ds = new DataSet({
    primaryKey: 'id',
    queryUrl: '/tree-less.mock',
    autoQuery: true,
    expandField: 'expand',
    checkField: 'ischecked',
    parentField: 'parentId',
    idField: 'id',
    fields: [
      { name: 'id', type: 'number' },
      { name: 'expand', type: 'boolean' },
      { name: 'parentId', type: 'number' },
    ],
    events: {
      select: ({ record, dataSet }) => console.log('select', record, dataSet),
      unSelect: ({ record, dataSet }) =>
        console.log('unSelect', record, dataSet),
    },
  });

  dsDefault = new DataSet({
    primaryKey: 'id',
    queryUrl: '/tree-less.mock',
    autoQuery: true,
    parentField: 'parentId',
    idField: 'id',
    fields: [
      { name: 'id', type: 'number' },
      { name: 'expand', type: 'boolean' },
      { name: 'parentId', type: 'number' },
    ],
```

## 只使用 check 功能

Tree selectable 属性设置为 false，checkable 为 true 时可实现点击整个节点触发 onCheck 事件及 DataSet select 相关事件。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Tree, Button } from 'choerodon-ui/pro';
import { Row, Col } from 'choerodon-ui';

function nodeRenderer({ record }) {
  return record.get('text');
}

const onCheck = (checkedKeys, e, oldCheckedKeys) => {
  console.log('onCheck', checkedKeys, e, oldCheckedKeys);
};

class App extends React.Component {
  ds = new DataSet({
    primaryKey: 'id',
    queryUrl: '/tree-less.mock',
    autoQuery: true,
    expandField: 'expand',
    checkField: 'ischecked',
    parentField: 'parentId',
    idField: 'id',
    fields: [
      { name: 'id', type: 'number' },
      { name: 'expand', type: 'boolean' },
      { name: 'parentId', type: 'number' },
    ],
    events: {
      select: ({ record, dataSet }) => console.log('select', record, dataSet),
      unSelect: ({ record, dataSet }) =>
        console.log('unSelect', record, dataSet),
    },
  });

  render() {
    return (
      <>
        <Row>
          <Col span={12}>
            <Tree
              selectable={false}
```

## 异步加载

```javascript
import ReactDOM from 'react-dom';
import { DataSet, Tree, Row, Col } from 'choerodon-ui/pro';
import React, { useMemo, useCallback } from 'react';
import axios from 'axios';

// 这里面可以控制node结点的判断来实现是否展示为叶结点
function nodeCover({ record }) {
  const nodeProps = {
    title: record.get('text'),
  };
  if (record.get('text') === '岗位管理') {
    nodeProps.isLeaf = true;
  }
  return nodeProps;
}

const TreeDs = () => ({
  primaryKey: 'id',
  transport: {
    read({ data: { parentId } }) {
      return {
        url: `/tree-async${parentId ? `-${parentId}` : ''}.mock`,
      };
    },
  },
  autoQuery: true,
  parentField: 'parentId',
  expandField: 'expand',
  idField: 'id',
  fields: [
    { name: 'id', type: 'number' },
    { name: 'expand', type: 'boolean' },
    { name: 'parentId', type: 'number' },
  ],
  events: {
    select: ({ record, dataSet }) => console.log('select', record, dataSet),
    unSelect: ({ record, dataSet }) => console.log('unSelect', record, dataSet),
  },
});

const App = () => {
  const dataSet = useMemo(() => new DataSet(TreeDs()), []);

  const onLoadData = useCallback((record) => {
    const { key, children } = record;
    return new Promise((resolve) => {
      if (!children) {
        axios
          .get(`/tree-async-${key}.mock`)
          .then((res) => {
```

## 连接线

节点之间带连接线的树，常用于文件目录结构展示。使用 showLine 开启，可以用 switcherIcon 修改默认图标。

```javascript
import React, { useState, useMemo } from 'react';
import ReactDOM from 'react-dom';
import { Tree, Switch, Icon, DataSet } from 'choerodon-ui/pro';

function nodeRenderer({ record }) {
  return record.get('text');
}

const Demo = () => {
  const [showLine, setShowLine] = useState(true);
  const [showIcon, setShowIcon] = useState(false);
  const [showLeafIcon, setShowLeafIcon] = useState(true);
  const ds = useMemo(() => {
    return new DataSet({
      primaryKey: 'id',
      queryUrl: '/tree.mock',
      autoQuery: true,
      parentField: 'parentId',
      expandField: 'expand',
      idField: 'id',
      fields: [
        { name: 'id', type: 'number' },
        { name: 'expand', type: 'boolean' },
        { name: 'parentId', type: 'number' },
      ],
      events: {
        select: ({ record, dataSet }) => console.log('select', record, dataSet),
        unSelect: ({ record, dataSet }) =>
          console.log('unSelect', record, dataSet),
      },
    });
  }, []);

  const onSelect = (selectedKeys, info) => {
    console.log('selected', selectedKeys, info);
  };

  const onSetLeafIcon = (checked) => {
    setShowLeafIcon(checked);
    setShowLine({
      showLeafIcon: checked,
    });
  };
```

## 拖拽属性

通过配置draggable属性实现Tree组件整体拖拽、单个树节点拖拽以及拖拽图标的控制。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Tree, SelectBox, Form } from 'choerodon-ui/pro';

const { Option } = SelectBox;

const draggableValues = [
  {
    title: 'true',
    value: true,
  },
  {
    title: 'false',
    value: false,
  },
  {
    title: "(node) => node.title !== '组织架构'",
    value: (node) => {
      console.log('node info:', node);
      return node.title !== '组织架构';
    },
  },
  {
    title: '{nodeDraggable: true, icon: true}',
    value: {
      // boolean or node => boolean, same to draggable
      nodeDraggable: true,
      // boolean or ReactNode
      icon: true,
    },
  },
  {
    title: '{nodeDraggable: true, icon: ReactNode}',
    value: {
      // boolean or node => boolean, same to draggable
      nodeDraggable: true,
      // boolean or ReactNode
      icon: (
        <div
          style={{
            width: '100%',
            height: '100%',
            lineHeight: '24px',
            textAlign: 'center',
            border: '1px solid green',
          }}
        >
          🌳
        </div>
      ),
    },
```

## 基本

不关联数据源基本使用，最简单的用法，展示可勾选，可选中，禁用，默认展开等功能。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Tree } from 'choerodon-ui/pro';

const TreeNode = Tree.TreeNode;

class Demo extends React.Component {
  onSelect = (selectedKeys, info) => {
    console.log('selected', selectedKeys, info);
  };

  onCheck = (checkedKeys, info) => {
    console.log('onCheck', checkedKeys, info);
  };

  render() {
    return (
      <Tree
        checkable
        defaultExpandedKeys={['0-0-0', '0-0-1']}
        defaultSelectedKeys={['0-0-0', '0-0-1']}
        defaultCheckedKeys={['0-0-0', '0-0-1']}
        onSelect={this.onSelect}
        onCheck={this.onCheck}
      >
        <TreeNode title="parent 1" key="0-0">
          <TreeNode title="parent 1-0" key="0-0-0" disabled>
            <TreeNode title="leaf" key="0-0-0-0" disableCheckbox />
            <TreeNode title="leaf" key="0-0-0-1" />
          </TreeNode>
          <TreeNode title="parent 1-1" key="0-0-1">
            <TreeNode
              title={<span style={{ color: '#1890ff' }}>sss</span>}
              key="0-0-1-0"
            />
```

## 受控操作示例

不关联数据源，受控操作示例

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Tree } from 'choerodon-ui/pro';

const TreeNode = Tree.TreeNode;

const treeData = [
  {
    title: '0-0',
    key: '0-0',
    children: [
      {
        title: '0-0-0',
        key: '0-0-0',
        children: [
          { title: '0-0-0-0', key: '0-0-0-0' },
          { title: '0-0-0-1', key: '0-0-0-1' },
          { title: '0-0-0-2', key: '0-0-0-2' },
        ],
      },
      {
        title: '0-0-1',
        key: '0-0-1',
        children: [
          { title: '0-0-1-0', key: '0-0-1-0' },
          { title: '0-0-1-1', key: '0-0-1-1' },
          { title: '0-0-1-2', key: '0-0-1-2' },
        ],
      },
      {
        title: '0-0-2',
        key: '0-0-2',
      },
    ],
  },
  {
    title: '0-1',
    key: '0-1',
    children: [
      { title: '0-1-0-0', key: '0-1-0-0' },
      { title: '0-1-0-1', key: '0-1-0-1' },
      { title: '0-1-0-2', key: '0-1-0-2' },
    ],
```

## 自定义图标

可以针对不同节点采用样式覆盖的方式定制图标。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Tree, Icon } from 'choerodon-ui/pro';

const TreeNode = Tree.TreeNode;

class Demo extends React.Component {
  onSelect = (selectedKeys, info) => {
    console.log('selected', selectedKeys, info);
  };

  render() {
    return (
      <Tree
        showIcon
        showLine
        defaultExpandedKeys={['0-0-0', '0-0-1']}
        defaultSelectedKeys={['0-0-0', '0-0-1']}
        onSelect={this.onSelect}
      >
        <TreeNode title="parent 1" key="0-0">
          <TreeNode title="parent 1-0" key="0-0-0">
            <TreeNode
              title="leaf"
              key="0-0-0-0"
              icon={<Icon type="airport_shuttle" />}
            />
            <TreeNode title="leaf" key="0-0-0-1" />
          </TreeNode>
          <TreeNode title="parent 1-1" key="0-0-1">
            <TreeNode title="leaf" key="0-0-1-0" />
          </TreeNode>
          <TreeNode title="leaf" key="0-0-2" />
        </TreeNode>
      </Tree>
```

## 目录

内置的目录树，multiple模式支持ctrl(Windows)/command(Mac)复选。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Tree } from 'choerodon-ui';

const { DirectoryTree } = Tree;

const treeData = [
  {
    title: 'parent 0',
    key: '0-0',
    children: [
      { title: 'leaf 0-0', key: '0-0-0', isLeaf: true },
      { title: 'leaf 0-1', key: '0-0-1', isLeaf: true },
    ],
  },
  {
    title: 'parent 1',
    key: '0-1',
    children: [
      { title: 'leaf 1-0', key: '0-1-0', isLeaf: true },
      { title: 'leaf 1-1', key: '0-1-1', isLeaf: true },
    ],
  },
];

const App = () => {
  const onSelect = (keys, event) => {
    console.log('Trigger Select', keys, event);
  };

  const onExpand = () => {
    console.log('Trigger Expand');
  };

  return (
```

## 虚拟滚动

使用height属性则切换为虚拟滚动。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Tree } from 'choerodon-ui/pro';

function dig(path = '0', level = 3) {
  const list = [];
  for (let i = 0; i < 10; i += 1) {
    const key = `${path}-${i}`;
    const treeNode = {
      title: key,
      key,
    };

    if (level > 0) {
      treeNode.children = dig(key, level - 1);
    }

    list.push(treeNode);
  }
  return list;
}

const treeData = dig();

ReactDOM.render(
  <Tree checkable treeData={treeData} height={233} defaultExpandAll />,
  document.getElementById('container'),
);
```

## API

### Tree props

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| dataSet | 绑定的数据源 | 类型DataSet |
| renderer | 节点 title 渲染钩子，只在绑定数据源时起效 | 类型({ dataSet, record, text }) => ReactNode |
| titleField | 节点文字对应数据源的字段，只在绑定数据源时起效 | 类型string |
| defaultExpandAll | 默认展开所有树节点当 dataSet 绑定 expandField 时候忽略 | 类型boolean默认值false |
| defaultExpandedKeys | 默认展开指定的树节点当 dataSet 绑定 expandField 时候忽略 | 类型string[]默认值[] |
| defaultCheckedKeys | 默认选中复选框的树节点当 dataSet 绑定 checkField 时候忽略 | 类型string[]默认值[] |
| defaultSelectKeys | 默认选择节点当，默认绑定 dataSet 的 idField | 类型string[]默认值[] |
| onTreeNode(1.1.0) | 对于 TreeNode 结点的属性覆盖 | 类型((props: {record?: Record null;dataSet?: DataSet null;}) => TreeNodeRendererProps )默认值() {} |
| async | 异步加载，需要后端接口配合，对应的数据源会自动调用查询接口，接口参数中会带有 parentField 对应的参数名和 idField 对应的参数值，接口返回的数据会附加到已有的数据之中 | 类型((props: {record?: Record null;dataSet?: DataSet null;}) => TreeNodeRendererProps )默认值() {} |
| selectable(1.4.4) | 是否可选中 | 类型boolean默认值true |
| filter(1.5.0) | 数据过滤， 返回值 true - 显示 false - 不显示 | 类型(record) => boolean |
| autoExpandParent | 是否自动展开父节点 | 类型boolean默认值true |
| blockNode | 是否节点占据一行 | 类型boolean默认值false |
| checkable | 节点前添加 Checkbox 复选框 | 类型boolean默认值false |
| checkedKeys | （受控）选中复选框的树节点（注意：父子节点有关联，如果传入父节点 key，则子节点自动选中；相应当子节点 key 都传入，父节点也自动选中。当设置checkable和checkStrictly，它是一个有checked和halfChecked属性的对象，并且父子节点的选中与否不再关联 | 类型string[] {checked: string[], halfChecked: string[]}默认值[] |
| checkStrictly | checkable 状态下节点选择完全受控（父子节点选中状态不再关联）（如果关联了 DataSet, 且设置了 checkField, 需要在 DataSet 设置 treeCheckStrictly 属性） | 类型boolean默认值false |
| defaultExpandParent | 默认展开父节点 | 类型bool默认值true |
| defaultSelectedKeys | 默认选中的树节点 | 类型string[]默认值[] |
| disabled | 将树禁用 | 类型bool默认值false |
| draggable | 设置节点可拖拽（IE>8） | 类型boolean ((node?: DataNode) => boolean) {nodeDraggable: boolean boolean), ReactNode}默认值false |
| expandedKeys | （受控）展开指定的树节点 | 类型string[]默认值[] |
| filterTreeNode | 按需筛选树节点,配置后返回 true 的会新增类名上去（高亮） | 类型function(node)默认值- |
| loadData | 异步加载数据 | 类型function(node)默认值- |
| loadedKeys | （受控）已经加载的节点，需要配合loadData使用 | 类型string[]默认值[] |
| multiple | 支持点选多个节点（节点本身） | 类型boolean默认值false |
| selectedKeys | （受控）设置选中的树节点 | 类型string[]默认值- |
| showIcon | 是否展示 TreeNode title 前的图标，没有默认样式，如设置为 true，需要自行定义图标相关样式 | 类型boolean默认值false |
| switcherIcon | 自定义树节点的展开/折叠图标 | 类型React.ReactElement默认值- |
| showLine | 是否展示连接线 | 类型boolean {showLeafIcon: boolean}默认值false |
| onCheck | 点击复选框触发(1.4.4新增 oldCheckedKeys参数) | 类型function(checkedKeys, e:{checked: bool, checkedNodes, node, event, halfCheckedKeys}, oldCheckedKeys)默认值- |
| onDragEnd | dragend 触发时调用 | 类型function({event, node})默认值- |
| onDragEnter | dragenter 触发时调用 | 类型function({event, node, expandedKeys})默认值- |
| onDragEnterBefore | dragenter 触发完成前调用。可用于处理是否允许拖到节点上方，拖入节点或者拖入到下方。参数中的 dragNode 是拖拽的节点信息，node 是拖入的节点信息，其中 node 中的 dragOver 代表是否拖入，dragOverGapTop 是否拖入到节点上方，dragOverGapBottom 是否拖入节点下方 | 类型function({event, node, dragNode, dragNodesKeys}) => boolean默认值-版本1.6.6 |
| onDragLeave | dragleave 触发时调用 | 类型function({event, node})默认值- |
| onDragOver | dragover 触发时调用 | 类型function({event, node})默认值- |
| onDragStart | 开始拖拽时调用 | 类型function({event, node})默认值- |
| onDragOverBefore | dragover 触发完成前调用。可用于处理是否允许拖到节点上方，拖入节点或者拖入到下方。参数中的 dragNode 是拖拽的节点信息，node 是拖入的节点信息，其中 node 中的 dragOver 代表是否拖入，dragOverGapTop 是否拖入到节点上方，dragOverGapBottom 是否拖入节点下方 | 类型function({event, node, dragNode, dragNodesKeys}) => boolean默认值-版本1.6.6 |
| onDrop | drop 触发时调用 | 类型function({event, node, dragNode, dragNodesKeys})默认值- |
| onDropBefore(1.5.0) | drop 触发之前时调用 | 类型({event, node, dragNode, dragNodesKeys}) => boolean默认值- |
| onExpand | 展开/收起节点时触发 | 类型function(expandedKeys, {expanded: bool, node})默认值- |
| onLoad | 节点加载完毕时触发 | 类型function(loadedKeys, {event, node})默认值- |
| onRightClick | 响应右键点击 | 类型function({event, node})默认值- |
| onSelect | 点击树节点触发 | 类型function(selectedKeys, e:{selected: bool, selectedNodes, node, event})默认值- |
| treeData | treeNodes 数据，如果设置则不需要手动构造 TreeNode 节点（key 在整个树范围内唯一） | 类型array<{key, title, children, [disabled, selectable]}>默认值- |
| checkboxPosition | checkbox 显示位置：默认显示在折叠 icon 后面；设置 left 显示在最前面左对齐 | 类型'default' 'left'默认值全局配置treeCheckboxPosition版本1.6.5 |

### TreeNodeRenderer Props

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| checkable | 当树为 checkable 时，设置独立节点是否展示 Checkbox | 类型boolean |
| disableCheckbox | 禁掉 checkbox | 类型boolean默认值false |
| disabled | 禁掉响应 | 类型boolean默认值false |
| icon | 自定义图标。可接收组件，props 为当前节点 props | 类型ReactNode/Function(props):ReactNode |
| isLeaf | 设置为叶子节点(设置了loadData时有效) | 类型boolean默认值false |
| title | 标题 | 类型string\|ReactNode |
| switcherIcon | 自定义树节点的展开/折叠图标 | 类型React.ReactNode默认值((props: TreeNodeProps) => React.ReactNode) |
| className | 子节点类名 | 类型string |
| style | 子节点样式 | 类型React.CSSProperties |
| key | 被树的 (default)ExpandedKeys / (default)CheckedKeys / (default)SelectedKeys 属性所用。注意：整个树范围内的所有节点的 key 值不能重复！ | 类型string默认值内部计算出的节点位置 |
| selectable | 设置节点是否可被选中 | 类型boolean默认值true |

### DataSet 相关

| 属性名 | 说明 | 类型 |
| --- | --- | --- |
| selection | selection 为 false Tree checkable 为 true 可以实现整个 treenode 点击触发 check | 类型string boolean |

### DirectoryTree props

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| expandAction | 目录展开逻辑，可选false'click''doubleClick' | 类型string默认值click |

## 注意

在之前：树节点可以有很多，但在设置checkable时，将会花费更多的计算时间，因此我们缓存了一些计算结果（this.treeNodesStates）来复用，避免多次重复计算，以此提高性能。但这也带来了一些限制，当你异步加载树节点时，你需要这样渲染树：

```jsx
{
  this.state.treeData.length ? (
    <Tree>
      {this.state.treeData.map(data => (
        <TreeNode />
      ))}
    </Tree>
  ) : (
    'loading tree'
  );
}
```

## FAQ

### 在 showLine 时，如何隐藏子节点图标？

文件图标通过 switcherIcon 来实现，如果不需要你可以覆盖对应的样式：https://codesandbox.io/s/883vo47xp8

### defaultExpandedAll 在异步加载数据时为何不生效？

default前缀属性只有在初始化时生效，因而异步加载数据时defaultExpandedAll已经执行完成。你可以通过受控expandedKeys或者在数据加载完成后渲染 Tree 来实现全部展开。
