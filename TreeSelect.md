---
source: hzero-dev-skill/references/llms.txt
file: TreeSelect.md
originalPath: doc\TreeSelect.md
---

# TreeSelect 树选择

树型选择控件。

## 何时使用

类似 Select 的选择控件，可选择的数据结构是一个树形结构时，可以使用 TreeSelect，例如公司层级、学科系统、分类目录等等。

## 代码演示

## 基本使用

树形下拉选择器。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { TreeSelect, Button, Row, Col } from 'choerodon-ui/pro';

function handleChange(value, oldValue) {
  console.log('[basic new]', value, '[basic old]', oldValue);
}

const { TreeNode } = TreeSelect;

class App extends React.Component {
  state = {
    visible: true,
  };

  handleClick = () => this.setState({ visible: !this.state.visible });

  render() {
    return (
      <Row gutter={10}>
        <Col span={8}>
          <TreeSelect
            placeholder="请选择"
            onChange={handleChange}
            treeDefaultExpandAll
          >
            <TreeNode value="parent 1" title="parent 1">
              <TreeNode value="parent 1-0" title="parent 1-0">
                <TreeNode value="leaf1" title="my leaf" />
```

## 受控下拉选择器

受控下拉选择器。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { TreeSelect } from 'choerodon-ui/pro';

const { TreeNode } = TreeSelect;

class App extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      value: 'parent 1',
      treeDefaultExpandedKeys: ['parent 1', 'parent 1-0'],
    };
  }

  handleChange = (value, oldValue) => {
    console.log('[constrolled]', 'value', value, 'oldValue', oldValue);
    this.setState({
      value,
    });
  };

  render() {
    const { treeDefaultExpandedKeys, value } = this.state;
    return (
      <TreeSelect
        name="last-name"
        placeholder="请选择"
        value={value}
```

## 值列表代码

值列表代码。

- 青浦区
- 徐汇区

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, TreeSelect, Button, Row, Col } from 'choerodon-ui/pro';

function handleDataSetChange({ record, name, value, oldValue }) {
  console.log(
    '[dataset newValue]',
    value,
    '[oldValue]',
    oldValue,
    `[record.get('${name}')]`,
    record.get(name),
  );
}

function handleOption({ record }) {
  return {
    disabled: record.index === 0,
  };
}

class App extends React.Component {
  flag = false;

  ds = new DataSet({
    autoCreate: true,
    fields: [
      { name: 'sex', type: 'string', lookupCode: 'HR.EMPLOYEE_GENDER' },
      {
        name: 'sex2',
        type: 'string',
```

## 绑定数据源

树形下拉选择器。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, TreeSelect } from 'choerodon-ui/pro';

function handleDataSetChange({ record, name, value, oldValue }) {
  console.log(
    '[dataset newValue]',
    value,
    '[oldValue]',
    oldValue,
    `[record.get('${name}')]`,
    record.get(name),
  );
}

const { TreeNode } = TreeSelect;

const data = [
  {
    user: 'leaf1',
  },
];

class App extends React.Component {
  ds = new DataSet({
    data,
    fields: [
      { name: 'user', type: 'string', textField: 'text', label: '用户' },
    ],
```

## 数据源选项

数据源选项。


```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, TreeSelect, Row, Col, Button } from 'choerodon-ui/pro';

function handleDataSetChange({ record, name, value, oldValue }) {
  console.log(
    '[dataset newValue]',
    value,
    '[oldValue]',
    oldValue,
    `[record.get('${name}')]`,
    record.get(name),
  );
}

class App extends React.Component {
  optionDs = new DataSet({
    selection: 'single',
    queryUrl: '/tree.mock',
    autoQuery: true,
    idField: 'id',
    parentField: 'parentId',
  });

  ds = new DataSet({
    fields: [
      {
        name: 'user',
        type: 'number',
```

## 过滤

通过属性optionsFilter过滤选项。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, TreeSelect, Button } from 'choerodon-ui/pro';

const { TreeNode } = TreeSelect;

const data = [
  {
    'last-name': 'huazhen',
  },
];

class App extends React.Component {
  state = {
    key: 'a',
  };

  ds = new DataSet({
    data,
    fields: [{ name: 'last-name', type: 'string', label: '姓' }],
  });

  handleClick = () => {
    this.setState({ key: this.state.key === 'a' ? 'm' : 'a' });
  };

  optionsFilter = (record) => {
    return record.get('meaning').toLowerCase().indexOf(this.state.key) !== -1;
  };
```

## 可搜索

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, TreeSelect, Row, Col } from 'choerodon-ui/pro';

function handleDataSetChange({ record, name, value, oldValue }) {
  console.log(
    '[searchable]',
    value,
    '[oldValue]',
    oldValue,
    `[record.get('${name}')]`,
    record.get(name),
  );
}

const { TreeNode } = TreeSelect;

const data = [
  {
    'last-name': 'huazhen',
  },
];

function searchMatcher({ record, text }) {
  return record.get('value').indexOf(text) !== -1;
}

class App extends React.Component {
  ds = new DataSet({
```

## 只读

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, TreeSelect, Row, Col } from 'choerodon-ui/pro';

const { TreeNode } = TreeSelect;

const data = [
  {
    'first-name': 'huazhen',
  },
];

class App extends React.Component {
  ds = new DataSet({
    data,
    fields: [{ name: 'first-name', readOnly: true }],
  });

  render() {
    return (
      <Row gutter={10}>
        <Col span={12}>
          <TreeSelect
            name="last-name"
            placeholder="请选择"
            readOnly
            defaultValue="jack"
          >
            <TreeNode value="parent 1" title="parent 1">
```

## 复合下拉框

复合下拉框。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, TreeSelect, Row, Col } from 'choerodon-ui/pro';

function handleChange(value) {
  console.log('[combo]', value);
}

const { TreeNode } = TreeSelect;

class App extends React.Component {
  state = {
    value: 'fox',
  };

  ds = new DataSet({
    autoCreate: true,
    fields: [{ name: 'name', defaultValue: 'fox2' }],
  });

  handleChange = (value) => {
    console.log('[combo]', value);
    this.setState({
      value,
    });
    this.ds.current.set('name', value);
  };

  render() {
```

## 多值

通过属性multiple设置为多值。


- sss

- my leaf
- your leaf
- sss




- my leaf
- sss


```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, TreeSelect, Row, Col, SelectBox } from 'choerodon-ui/pro';
const { Option } = SelectBox;

function handleChange(value, oldValue) {
  console.log('[multiple]', value, '[oldValue]', oldValue);
}

function handleDataSetChange({ record, name, value, oldValue }) {
  console.log(
    '[dataset multiple]',
    value,
    '[oldValue]',
    oldValue,
    `[record.get('${name}')]`,
    record.get(name),
  );
}

const { TreeNode } = TreeSelect;

const data = [
  {
    user: ['sss'],
  },
];

class App extends React.Component {
  state = {
    showCheckedStrategy: 'SHOW_ALL',
  };

  ds = new DataSet({
    data,
```

## 选项异步加载

选项异步加载。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import axios from 'axios';
import { DataSet, TreeSelect, Row, Col } from 'choerodon-ui/pro';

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

function handleDataSetChange({ record, name, value, oldValue }) {
  console.log(
    '[dataset newValue]',
    value,
    '[oldValue]',
    oldValue,
    `[record.get('${name}')]`,
    record.get(name),
  );
}

class App extends React.Component {
  optionDs = new DataSet({
    selection: 'single',
    transport: {
      read({ data: { parentId } }) {
        return {
```

## 自定义渲染选项

使用optionRenderer属性。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import {
  DataSet,
  TreeSelect,
  Button,
  Row,
  Col,
  Menu,
  Tooltip,
  Icon,
} from 'choerodon-ui/pro';

const Item = Menu.Item;

const App = () => {
  const optionDs = new DataSet({
    selection: 'single',
    queryUrl: '/tree-less.mock',
    autoQuery: true,
    idField: 'id',
    parentField: 'parentId',
  });

  const ds = new DataSet({
    fields: [
      {
        name: 'user',
        type: 'string',
```

## API

### TreeSelect

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| multiple | 支持多选（当设置 treeCheckable 时自动变为 true） | 类型boolean默认值false版本1.0.0 |
| showCheckedStrategy | 定义选中项回填的方式。SHOWCHILD: 只显示子节点. SHOWPARENT: 只显示父节点(当父节点下所有子节点都选中时). 默认显示所有选中节点(包括父节点). | 类型string默认值SHOW_ALL版本1.4.1 |
| treeCheckable | 显示 checkbox | 类型boolean默认值false版本1.0.0 |
| treeDefaultExpandAll | 默认展开所有树节点 | 类型boolean默认值false版本1.0.0 |
| treeDefaultExpandedKeys | 默认展开的树节点, 对应TreeNode的key或value | 类型string[]默认值-版本1.0.0 |
| checkStrictly | checkable 状态下节点选择完全受控（父子节点选中状态不再关联）。此属性设置后 showCheckedStrategy 属性无效 | 类型boolean版本1.6.4 |

更多属性请参考Select。

### TreeSelect.TreeNode

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| disableCheckbox | 禁掉 checkbox | 类型boolean默认值false |
| disabled | 是否禁用 | 类型boolean默认值false |
| isLeaf | 是否是叶子节点 | 类型boolean默认值false |
| title | 树节点显示的内容 | 类型string\|ReactNode |
| value | 默认根据此属性值进行筛选（其值在整个树范围内唯一） | 类型string |
