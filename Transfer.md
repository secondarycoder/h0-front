---
source: hzero-dev-skill/references/llms.txt
file: Transfer.md
originalPath: doc\Transfer.md
---

# Transfer 穿梭框

双栏穿梭选择框。

## 何时使用

- 需要在多个可选项中进行多选时。
- 比起 Select 和 TreeSelect，穿梭框占据更大的空间，可以展示可选项的更多信息。

穿梭选择框用直观的方式在两栏中移动元素，完成选择行为。

选择一个或以上的选项后，点击对应的方向键，可以把选中的选项移动到另一栏。其中，左边一栏为 source，右边一栏为 target，API 的设计也反映了这两个概念。

## 代码演示

## 基本使用

- Jack
- Lucy
- Wu

- 无匹配结果。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Transfer, Switch } from 'choerodon-ui/pro';

function handleChange(value, oldValue) {
  console.log('[basic new]', value, '[basic old]', oldValue);
}

const { Option } = Transfer;

class App extends React.Component {
  state = { disabled: false };

  handleDisableChange = value => this.setState({ disabled: value });

  render() {
    return (
      <div>
        <Switch onChange={this.handleDisableChange}>disabled</Switch>
        <br />
        <Transfer onChange={handleChange} disabled={this.state.disabled} titles={['Source', 'Target']}>
          <Option value="jack">Jack</Option>
          <Option value="lucy">Lucy</Option>
          <Option value="wu">Wu</Option>
        </Transfer>
      </div>
    );
  }
}

ReactDOM.render(
  <App />,
  document.getElementById('container')
);
```

## 受控穿梭框

受控穿梭框。

- Jack
- Lucy

- Wu

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Transfer } from 'choerodon-ui/pro';

const { Option } = Transfer;

class App extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      value: 'wu',
    };
  }

  handleChange = (value, oldValue) => {
    console.log('[constrolled]', 'newValue', value, '[oldValue]', oldValue);
    this.setState({
      value,
    });
  }

  render() {
    return (
      <Transfer value={this.state.value} onChange={this.handleChange}>
        <Option value="jack">Jack</Option>
        <Option value="lucy">Lucy</Option>
        <Option value="wu">Wu</Option>
      </Transfer>
    );
  }
}

ReactDOM.render(
  <App />,
  document.getElementById('container')
);
```

## 绑定数据源

绑定数据源。

- Jack
- Lucy
- Niu
- Shao

- Zhangsan

- Jack
- Lucy

- Wu

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Transfer, Row, Col } from 'choerodon-ui/pro';

function handleDataSetChange({ record, name, value, oldValue }) {
  console.log(
    '[dataset newValue]',
    value,
    '[oldValue]',
    oldValue,
    '[record.get(name)]',
    record.get(name),
  );
}

const { Option } = Transfer;

const optionData = [
  { text: 'Jack', value: 'jack' },
  { text: 'Zhangsan', value: 'zhangsan' },
  { text: 'Lucy', value: 'lucy' },
  { text: 'Niu', value: 'jiaqin' },
  { text: 'Shao', value: 'shao' },
];

const data = [
  {
    'first-name': 'zhangsan',
    'last-name': 'wu',
  },
];

class App extends React.Component {
  optionDs = new DataSet({
    data: optionData,
    selection: 'single',
```

## 值列表代码

值列表代码。

- 男

- 女

- 女
- 男

- 无匹配结果。

- 性别
- 员工状态
- 对齐方式
- 验证码策略
- LOV编辑器类型
- 模板优先级
- 资源类型
- 时区
- 用户状态
- 用户状态11
- 用户状态12
- 用户状态13
- 用户状态14
- 用户状态15
- 用户状态16
- 用户状态17
- 用户状态18
- 用户状态19
- 用户状态20

- 配置文件级别

- 性别
- 员工状态
- 对齐方式
- 验证码策略
- LOV编辑器类型
- 模板优先级
- 时区
- 用户状态
- 用户状态11
- 用户状态12
- 用户状态13
- 用户状态14
- 用户状态15
- 用户状态16
- 用户状态17
- 用户状态18
- 用户状态19
- 用户状态20

- 配置文件级别
- 资源类型

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Transfer, Button, Row, Col } from 'choerodon-ui/pro';

function handleDataSetChange({ record, name, value, oldValue }) {
  console.log('[dataset newValue]', value, '[oldValue]', oldValue, `[record.get('${name}')]`, record.get(name));
}

class App extends React.Component {
  flag = false;

  ds = new DataSet({
    autoCreate: true,
    fields: [
      { name: 'sex', type: 'string', lookupCode: 'HR.EMPLOYEE_GENDER', defaultValue: 'F' },
      { name: 'sex2', type: 'string', lookupUrl: '/common/code/HR.EMPLOYEE_GENDER/' },
      { name: 'lov', type: 'string', lovCode: 'LOV_CODE', defaultValue: 'SYS.PROFILE_LEVEL_ID' },
      { name: 'lov2', type: 'string', lovCode: 'LOV_CODE', defaultValue: ['SYS.PROFILE_LEVEL_ID', 'SYS.RESOURCE_TYPE'], multiple: true },
    ],
    events: {
      update: handleDataSetChange,
    },
  });

  changeLookupCode = () => {
    this.flag = !this.flag;
    this.ds.getField('sex').set('lookupCode', this.flag ? 'SYS.USER_STATUS' : 'HR.EMPLOYEE_GENDER');
  };

  render() {
    return (
      <Row gutter={10}>
        <Col span={18}>
          <Transfer dataSet={this.ds} name="sex" placeholder="请选择" />
        </Col>
        <Col span={6}>
          <Button onClick={this.changeLookupCode}>修改lookupCode</Button>
        </Col>
        <Col span={24}>
          <Transfer dataSet={this.ds} name="sex2" placeholder="请选择" />
        </Col>
        <Col span={24}>
          <Transfer dataSet={this.ds} name="lov" placeholder="请选择" />
        </Col>
        <Col span={24}>
          <Transfer dataSet={this.ds} name="lov2" placeholder="请选择" />
        </Col>
      </Row>
    );
  }
}

ReactDOM.render(
  <App />,
  document.getElementById('container')
);
```

## 可搜索

- Jack
- Lucy

- Zhangsan

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Transfer } from 'choerodon-ui/pro';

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

const { Option } = Transfer;

const data = [
  {
    'last-name': 'zhangsan',
  },
];

class App extends React.Component {
  ds = new DataSet({
    data,
    fields: [{ name: 'last-name', type: 'string', label: '姓' }],
    events: {
      update: handleDataSetChange,
    },
  });

  render() {
    return (
      <Transfer dataSet={this.ds} name="last-name" searchable>
        <Option value="jack">Jack</Option>
```

## 单选

- Jack
- Lucy
- Wu

- 无匹配结果。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Transfer, Switch } from 'choerodon-ui/pro';

function handleChange(value, oldValue) {
  console.log('[basic new]', value, '[basic old]', oldValue);
}

const { Option } = Transfer;

ReactDOM.render(
  <Transfer multiple={false} onChange={handleChange}>
    <Option value="jack">Jack</Option>
    <Option value="lucy">Lucy</Option>
    <Option value="wu">Wu</Option>
  </Transfer>,
  document.getElementById('container')
);
```

## 单向穿梭

数据项只能单向穿梭。

- Jack
- Huazhen
- Lucy
- Niu
- Shao

- 无匹配结果。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Transfer } from 'choerodon-ui/pro';

function handleDataSetChange({ record, name, value, oldValue }) {
  console.log(
    '[dataset newValue]',
    value,
    '[oldValue]',
    oldValue,
    '[record.get(name)]',
    record.get(name),
  );
}

const optionData = [
  { text: 'Jack', value: 'jack' },
  { text: 'Huazhen', value: 'huazhen' },
  { text: 'Lucy', value: 'lucy' },
  { text: 'Niu', value: 'jiaqin' },
  { text: 'Shao', value: 'shao' },
];

class App extends React.Component {
  optionDs = new DataSet({
    data: optionData,
    selection: 'single',
  });

  ds = new DataSet({
    fields: [
      {
        name: 'first-name',
        type: 'string',
        label: '名',
        textField: 'text',
        valueField: 'value',
        options: this.optionDs,
```

## 表格穿梭框

使用 Table 组件作为自定义渲染列表。

| 编号 | 姓名 |
| --- | --- |
|  | 1 |
|  | 2 |
|  | 3 |
|  | 4 |

| 编号 | 姓名 |
| --- | --- |
|  | 5 |
|  | 6 |

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Table, Transfer } from 'choerodon-ui/pro';

const { Column } = Table;

class App extends React.Component {
  sourceDs;

  targetDs;

  dsCommon = (onItemSelect, events = {}) => ({
    primaryKey: 'userid',
    autoQuery: true,
    paging: false,
    fields: [
      {
        name: 'userid',
        type: 'string',
        label: '编号',
      },
      {
        name: 'name',
        type: 'intl',
        label: '姓名',
        required: true,
      },
    ],
    events: {
      batchSelect: ({ dataSet }) => {
        onItemSelect(dataSet.selected);
      },
      batchUnSelect: ({ dataSet }) => {
        onItemSelect(dataSet.selected);
      },
      ...events,
    },
  });

  render() {
    return (
      <Transfer style={{ height: 300, width: 500 }}>
        {({ direction, targetOption, setTargetOption, onItemSelect }) => {
          if (direction === 'right') {
            if (!this.targetDs) {
              const events = {
```

## 树形穿梭框

使用 Tree 组件作为自定义渲染列表。。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Tree, Transfer } from 'choerodon-ui/pro';

const defaultLeftTreeData = [
  {
    expand: true,
    id: 2,
    text: '组织架构',
  },
  {
    expand: false,
    id: 7,
    text: '员工管理(react)',
    parentId: 2,
  },
  {
    expand: false,
    id: 73,
    text: '组织管理',
    parentId: 2,
  },
  {
    expand: true,
    id: 12,
    text: '公司管理(react)',
    parentId: 2,
  },
  {
    expand: true,
    id: 24,
    text: '报表管理',
  },
  {
    expand: false,
    id: 25,
    text: '报表定义',
    parentId: 24,
```

## API

### Transfer

1.5.0 版本及以上新增属性。

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| titles | 标题集合，顺序从左至右 | 类型[ReactNode, ReactNode] |
| footer | 底部渲染函数 | 类型(props) => ReactNode |
| operations | 操作文案集合，顺序从下至上 | 类型string[] ReactNode[]默认值['>', '<'] |
| sortable | 是否显示排序按钮 | 类型boolean默认值false |
| sortOperations | 排序文案集合 | 类型string[] ReactNode[]默认值['∧', '∨'] |
| placeholderOperations(1.6.6) | 搜索文案集合 | 类型string[]\| string默认值Please enter your search |
| oneWay(1.5.1) | 是否单向穿梭 | 类型boolean默认值false |

更多属性请参考Select。

### Transfer.OptGroup

| 属性名 | 说明 | 类型 |
| --- | --- | --- |
| label | 选项组标题 | 类型string |

### Transfer.Option

| 属性名 | 说明 | 类型 |
| --- | --- | --- |
| value | 选项值 | 类型any |

### Render Props

1.5.3 版本新增组件。

- Transfer 支持接收 children 自定义渲染列表，并返回以下参数：

| 属性名 | 说明 | 类型 |
| --- | --- | --- |
| direction | 渲染列表的方向 | 类型left\|right |
| targetOption | 目标数据源 | 类型Record[] |
| setTargetOption(1.5.5) | 设置目标数据源 | 类型(values: any[]) => void |
| onItemSelect | 勾选条目 | 类型(Records: Record[]) |

#### 参考示例

```text
<Transfer {...props}>{({ direction, targetOption, onItemSelect}) => <YourComponent {...listProps} />}</Transfer>
```
