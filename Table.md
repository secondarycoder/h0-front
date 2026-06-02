---
source: hzero-dev-skill/references/llms.txt
file: Table.md
originalPath: doc\Table.md
---

# Table 表格

Pro Table 表格组件，用于展示行列数据，导出和分页配置参见底部。

- 双击列拖拽柄自动调整列宽至合适内容宽度
- 支持实例 methods 控制表格滚动等
- 支持用户个性化
- 集成众多常用功能：拖拽、虚拟滚动、聚合、分组...

## 何时使用

当需要对数据进行排序、搜索、分页、自定义操作等复杂行为时。

相关教程：Table

Pro Table 功能集成多，逻辑复杂，因此需要单页展示大量数据时，在开发技术选型前一定要注意考量。

大数据量场景参考：

参考功能总和 demo，在此复杂度下单页展示 1000 条（2w+ 单元格），加载耗时超过 10s，约 12s 左右。

根据具体场景及需求建议加载耗时 10s 以上参考虚拟滚动 demo处理。

## 代码演示

## 基础

最简单的表格示例。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Table } from 'choerodon-ui/pro';

class App extends React.Component {
  userDs = new DataSet({
    primaryKey: 'userid',
    name: 'user',
    autoQuery: true,
    pageSize: 5,
    fields: [
      {
        name: 'userid',
        type: 'string',
        label: '编号',
        required: true,
      },
      {
        name: 'name',
        type: 'intl',
        label: '姓名',
      },
      {
        name: 'age',
        type: 'number',
        label: '年龄',
        max: 100,
        step: 1,
      },
      {
        name: 'sex',
        type: 'string',
        label: '性别',
        lookupCode: 'HR.EMPLOYEE_GENDER',
        required: true,
      },
      { name: 'enable', type: 'boolean', label: '是否开启' },
    ],
  });

  get columns() {
    return [
      { name: 'userid' },
      { name: 'name', editor: true },
```

## 级联

头行场景，级联列表。子表格依赖于头表格参数查询。使用 DataSet children 属性关联数据集。

| 编号 | 年龄 | 是否开启 | 姓名 | 代码描述 | 代码描述2 | 代码 | 代码描述 | 编辑Friends |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| #1 |  |  |  |  |  |  |  |  |

| 姓名 | 年龄 | 代码描述 | 性别 |
| --- | --- | --- | --- |
| 暂无数据 |  |  |  |

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import {
  DataSet,
  Table,
  TextField,
  Modal,
  ModalProvider,
  injectModal,
  Button,
  Lov,
  Tabs,
} from 'choerodon-ui/pro';

const { Column } = Table;
const { TabPane } = Tabs;

function editorRenderer(record) {
  return record.status === 'add' ? <TextField /> : null;
}

function maleFilter(record) {
  return record.get('sex') === 'M' || !record.get('sex');
}

// 过滤展示数据 结合 table filter
function femaleFilter(record) {
  return record.get('sex') === 'F';
}

@injectModal
class App extends React.Component {
  friendsDs = new DataSet({
    dataToJSON: 'normal',
    queryUrl: '/dataset/user/queries',
    cascadeParams(parent) {
      console.log('cascadeParams', parent.toData());
      // 级联查询参数 (record, primaryKey) => object
      return {
        __parent: parent.toData(),
      };
    },
    fields: [
      { name: 'name', type: 'string', label: '姓名', required: true },
      { name: 'age', type: 'number', label: '年龄', step: 1 },
      {
        name: 'sex',
        type: 'string',
        label: '性别',
        lookupCode: 'HR.EMPLOYEE_GENDER',
        required: true,
      },
    ],
    events: {
      query: ({ params, data }) =>
        console.log('friend query parameter', params, data),
    },
  });

  enemyFriendsDs = new DataSet({
```

## 显示原始值

使用 pristine 属性控制修改后仍显示原始值。

| 编号 | 年龄 | 是否开启 | 姓名 | 操作 |
| --- | --- | --- | --- | --- |
|  | 0 | 63 |  | 彭霞 |
|  | 1 | 84 |  | 孔秀兰 |
|  | 2 | 70 |  | 孟艳 |
|  | 3 | 86 |  | 邱芳 |
|  | 4 | 45 |  | 叶芳 |

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import {
  DataSet,
  Table,
  Form,
  TextField,
  NumberField,
  SelectBox,
  Modal,
  Button,
  CheckBox,
} from 'choerodon-ui/pro';

const { Column } = Table;

class EditButton extends React.Component {
  handleClick = (e) => {
    const { record, onClick } = this.props;
    onClick(record, e);
  };

  render() {
    return (
      <Button
        funcType="flat"
        icon="mode_edit"
        onClick={this.handleClick}
        size="small"
      />
    );
  }
}

class App extends React.Component {
  userDs = new DataSet({
    primaryKey: 'userid',
    name: 'user',
    autoQuery: true,
    pageSize: 5,
    fields: [
      {
        name: 'userid',
        type: 'string',
```

## 行内编辑

editMode 为 inline 的单行编辑模式。

| 编号 | 是否开启 | 年龄 | 姓名 | 代码描述 | 代码 | 性别 | 开始日期 | 是否冻结 | 操作 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  | 0 |  | 63 | 彭霞 | 员工状态 | HR.EMPLOYEE_STATUS | 女 | 2020-09-01 |  |
|  | 1 |  | 84 | 孔秀兰 | 员工状态 | HR.EMPLOYEE_STATUS | 男 |  |  |
|  | 2 |  | 70 | 孟艳 | 员工状态 | HR.EMPLOYEE_STATUS | 男 |  |  |
|  | 3 |  | 86 | 邱芳 | 员工状态 | HR.EMPLOYEE_STATUS | 男 |  |  |
|  | 4 |  | 45 | 叶芳 | 员工状态 | HR.EMPLOYEE_STATUS | 女 |  |  |

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Table, Button, TextArea } from 'choerodon-ui/pro';

const { Column } = Table;

class App extends React.Component {
  ds = new DataSet({
    primaryKey: 'userid',
    name: 'user',
    autoQuery: true,
    pageSize: 5,
    cacheSelection: true,
    fields: [
      {
        name: 'userid',
        type: 'string',
        label: '编号',
        required: true,
        unique: true,
        help: '主键，区分用户',
      },
      { name: 'name', type: 'intl', label: '姓名' },
      {
        name: 'age',
        type: 'number',
        label: '年龄',
        unique: 'uniqueGroup',
        max: 100,
        step: 1,
        help: '用户年龄，可以排序',
      },
      {
        name: 'numberMultiple',
        type: 'number',
        label: '数值多值',
        multiple: true,
        min: 10,
        max: 100,
        step: 0.5,
      },
      { name: 'code', type: 'object', label: '代码描述', lovCode: 'LOV_CODE' },
      {
        name: 'code_code',
```

## 自定义行内编辑

自定义行内编辑，可仅提交当前行数据。通过 editor 自定义控制行内编辑。

| 编号 | 姓名 | 年龄 | 性别 | 是否开启 | 操作 |
| --- | --- | --- | --- | --- | --- |
|  | 0 | 彭霞 | 63 | 女 |  |
|  | 1 | 孔秀兰 | 84 | 男 |  |
|  | 2 | 孟艳 | 70 | 男 |  |
|  | 3 | 邱芳 | 86 | 男 |  |
|  | 4 | 叶芳 | 45 | 女 |  |

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Table, Button, Switch } from 'choerodon-ui/pro';

const { Column } = Table;

class App extends React.Component {
  userDs = new DataSet({
    primaryKey: 'userid',
    transport: {
      read({ params: { page, pagesize } }) {
        return {
          url: `/dataset/user/page/${pagesize}/${page}`,
        };
      },
      create(props) {
        return {
          url: '/dataset/user/mutations',
          method: 'put',
          transformResponse: () => {
            // 新增数据提交成功后，需要返回所有数据以便对 record 回写，如果未返回数据，会重新查询数据
            // mock 接口返回新增数据信息
            const { data } = props;
            const bData = { ...data[0] };
            bData.userid = Date.now();
            return bData;
          },
        };
      },
    },
    name: 'user',
    autoQuery: true,
    pageSize: 5,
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
```

## 树形数据

树形 Table 的功能展示。 - Tree Pro 组件需求 dataSet 数据形式采用打平的结构，通过 Id 和 parentId 字段声明来帮助组件内部构成树形处理。

官网 mock 源数据https://github.com/open-hand/choerodon-ui/blob/master/site/theme/mock/tree.js

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Table, Button, Icon } from 'choerodon-ui/pro';
import { observer } from 'mobx-react';

const { Column } = Table;

function iconRenderer({ record, text }) {
  return [
    <Icon key="icon" type={record.get('icon')} />,
    <span key="text">{text}</span>,
  ];
}

function expandedRowRenderer({ record }) {
  return (
    <p>
      功能代码：{record.get('functionCode')} 入口页面：{record.get('url')}
    </p>
  );
}

@observer
class AddChildButton extends React.Component {
  render() {
    const { dataSet, ...otherProps } = this.props;
    const { current } = dataSet;
    return <Button {...otherProps} disabled={!current || !current.get('id')} />;
  }
}

class App extends React.Component {
  ds = new DataSet({
    primaryKey: 'id',
    queryUrl: '/tree.mock',
    submitUrl: '/tree.mock',
    autoQuery: true,
    parentField: 'parentId',
    idField: 'id',
    checkField: 'ischecked',
    combineSort: true,
    fields: [
      { name: 'id', type: 'number' },
      { name: 'text', type: 'string', label: '功能名称' },
      { name: 'url', type: 'string', label: '入口页面' },
      { name: 'expand', type: 'boolean', label: '是否展开' },
      { name: 'ischecked', type: 'boolean', label: '是否开启' },
      { name: 'score', type: 'number', label: '顺序', order: 'asc' },
      { name: 'parentId', type: 'number' },
    ],
    events: {
      indexchange: ({ current }) => console.log('current user', current),
      submit: ({ data }) => console.log('submit tree data', data),
    },
  });
```

## 加载树形结构数据

当接口查询的数据为树形结构时，可以使用此方案。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Table, Button } from 'choerodon-ui/pro';

const template = {
  creationDate: '2021-09-03 15:57:39',
  createdBy: 25,
  lastUpdateDate: '2021-09-03 15:57:39',
  lastUpdatedBy: 25,
  objectVersionNumber: 1,
  _token:
    'WBNovgcQn7gFNmRPkVWyZmLRG8f1OgTzE8WjA98WlgfrUKjSG3s3RLLZhwBO8UAWlQzWLwBYxJunxnQZtDZ+zFLAISGdg3N0ifurKcejVmoU2QjFc3ACLhKba+Lk8NegCuDKN+6jgKCQ+1CaHjsgcX92opAi3CgKfvJFRk323VA=',
  businessObjectRelationId: '=L8-NXHp_X9x3I6IzxjuscBXkDK-SxU15OW9FONvtouE==',
  businessObjectId: '=ByrKpV7mRrCOXs_A34jIAg7-NJT3OEKaTPvdD8nKgJw==',
  relateBusinessObjectCode: 'heto_contract_trading',
  parentBusinessObjectFieldCode: 'partner',
  relateType: 'LINK',
  orderSeq: '1',
  tenantId: 0,
  relateBusinessObjectFieldCode: null,
  relBusinessObjectName: '交易方',
  relBusinessObjectFieldName: '交易方',
  businessObjectRelationFieldList: [],
  businessObjectRelationList: null,
  relBusinessObjectFieldId: null,
  componentType: null,
};
const fieldTemplate = {
  creationDate: null,
  createdBy: null,
  lastUpdateDate: null,
  lastUpdatedBy: null,
  objectVersionNumber: 1,
  _token:
    'WBNovgcQn7gFNmRPkVWyZmLRG8f1OgTzE8WjA98WlgfrUKjSG3s3RLLZhwBO8UAWlQzWLwBYxJunxnQZtDZ+zPyI8LzB6FeaLBT8GKF09Qpf5LAY3mdvVkgS+bHL2/zvS0NbAkXENtbm6U3k8ClBzhpCDIrrHvoldyLfhaYcx1GZkwCE36qMrTka9tXVb5xt',
  businessObjectRelationFieldId:
    '=BrMInoE3beHbz4Td5n2MFtpAYfAAmRhArZ9toMUEd2g==',
  businessObjectRelationId: '=L8-NXHp_X9x3I6IzxjuscBXkDK-SxU15OW9FONvtouE==',
  businessObjectCode: 'heto_contract_trading',
  businessObjectFieldCode: 'createdBy',
  aliasName: '创建人2',
  displayName: null,
  tenantId: 0,
  businessObjectFieldName: '创建人',
  componentType: 'NUMBER_FIELD',
  businessObjectFieldId: 221555985198661630,
  businessObjectName: '交易方',
};

const App = () => {
  const [editable, setEditable] = React.useState(false);
  const data = React.useMemo(() => {
    // 创建模型
    const list = [];
    for (let i = 0; i < 3; i++) {
```

## 树形数据异步懒加载

点击展开图标时异步加载子数据。

| 功能名称 | 是否开启 | 是否展开 |
| --- | --- | --- |
|  | 组织架构 |  |
|  | 报表管理 |  |
|  | 报表定义 |  |
|  | 报表设计 |  |
|  | 附件管理 |  |
|  | 计划任务 |  |
|  | 工作流 |  |
|  | 流程管理 |  |
|  | 接口管理 |  |
|  | 服务管理 |  |
|  | 任务管理 |  |
|  | 系统管理 |  |

| 功能名称 | 是否开启 | 是否展开 |
| --- | --- | --- |
|  | 组织架构 |  |
|  | 报表管理 |  |
|  | 报表定义 |  |
|  | 报表设计 |  |
|  | 附件管理 |  |
|  | 计划任务 |  |
|  | 工作流 |  |
|  | 流程管理 |  |
|  | 接口管理 |  |
|  | 服务管理 |  |
|  | 任务管理 |  |
|  | 系统管理 |  |

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Table, Icon, Row, Col } from 'choerodon-ui/pro';
import axios from 'axios';

const { Column } = Table;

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

function iconRenderer({ record, text }) {
  return [
    <Icon key="icon" type={record.get('icon')} />,
    <span key="text">{text}</span>,
  ];
}

class App extends React.Component {
  ds = new DataSet({
    primaryKey: 'id',
    transport: {
      read({ data: { parentId } }) {
        return {
          url: `/tree-async${parentId ? `-${parentId}` : ''}.mock`,
        };
      },
    },
    submitUrl: '/tree-async.mock',
    autoQuery: true,
    parentField: 'parentId',
    idField: 'id',
    // 配置 expandField 后，展开依据于字段对应值，defaultExpanded 无效
    // expandField: 'expand',
    checkField: 'ischecked',
    cacheSelection: true,
    cacheModified: true,
    fields: [
      { name: 'id', type: 'number' },
```

## 树形数据异步分页

异步加载数据并对父亲节点进行分页处理，树形分页需要根节点 parentId 为 null。

| 功能名称 | 入口页面 | 是否开启 | 是否展开 | 权限设置 |
| --- | --- | --- | --- | --- |
|  | 组织架构 |  |  |  |
|  | 员工管理(react) | hap-core/hr/employee |  |  |
|  | 组织管理 | hr/org_unit.html |  |  |
|  | 公司管理(react) | hap-core/hr/company |  |  |
|  | 组织管理(react) | hap-core/hr/orgunit |  |  |
|  | 岗位管理(react) | hap-core/hr/position |  |  |
|  | 岗位管理 | hr/position.html |  |  |
|  | 员工管理 | hr/employee.html |  |  |
|  | 公司管理 | fnd/company.html |  |  |
|  | 报表管理 |  |  |  |
|  | 附件管理 |  |  |  |
|  | 计划任务 |  |  |  |
|  | 工作流 |  |  |  |

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Table, Icon } from 'choerodon-ui/pro';

const { Column } = Table;

function iconRenderer({ record, text }) {
  return [
    <Icon key="icon" type={record.get('icon')} />,
    <span key="text">{text}</span>,
  ];
}

class App extends React.Component {
  ds = new DataSet({
    primaryKey: 'id',
    transport: {
      read({ data: { parentId }, params: { page, pagesize } }) {
        return parentId
          ? {
              url: `/tree-async-${parentId}.mock`,
            }
          : {
              url: `/tree-async/${pagesize}/${page}.mock`,
            };
      },
    },
    submitUrl: '/tree-async.mock',
    autoQuery: true,
    paging: 'server',
    pageSize: 5,
    parentField: 'parentId',
    idField: 'id',
    expandField: 'expand',
    checkField: 'ischecked',
    fields: [
      { name: 'id', type: 'number' },
      { name: 'text', type: 'string', label: '功能名称' },
      { name: 'url', type: 'string', label: '入口页面' },
      { name: 'expand', type: 'boolean', label: '是否展开' },
      { name: 'ischecked', type: 'boolean', label: '是否开启' },
      { name: 'score', type: 'number', order: 'asc' },
      { name: 'parentId', type: 'number', parentFieldName: 'id' },
    ],
    events: {
      indexchange: ({ current }) => console.log('current user', current),
```

## 组合列

组合表头展示列信息。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Table, CheckBox } from 'choerodon-ui/pro';

const { Column } = Table;

class App extends React.Component {
  ds = new DataSet({
    primaryKey: 'userid',
    transport: {
      read({ params: { page, pagesize } }) {
        return {
          url: `/dataset/user/page/${pagesize}/${page}`,
        };
      },
    },
    autoQuery: true,
    pageSize: 5,
    queryFields: [
      { name: 'name', type: 'string', label: '姓名' },
      { name: 'age', type: 'number', label: '年龄' },
      { name: 'code', type: 'object', label: '代码描述', lovCode: 'LOV_CODE' },
      {
        name: 'sex',
        type: 'string',
        label: '性别',
        lookupCode: 'HR.EMPLOYEE_GENDER',
      },
      { name: 'date.startDate', type: 'date', label: '开始日期' },
      {
        name: 'sexMultiple',
        type: 'string',
        label: '性别（多值）',
        lookupCode: 'HR.EMPLOYEE_GENDER',
        multiple: true,
      },
    ],
    fields: [
      { name: 'userid', type: 'string', label: '编号', required: true },
      { name: 'name', type: 'string', label: '姓名' },
      { name: 'age', type: 'number', label: '年龄', max: 100, step: 1 },
      {
        name: 'sex',
        type: 'string',
        label: '性别',
        lookupCode: 'HR.EMPLOYEE_GENDER',
      },
      {
```

## 动态筛选条

Table queryBar 设为 filterBar，查询条件可动态配置筛选条，可单独纯前端使用，也可结合后端标准接口可实现筛选列表保存，参考 demo 代码注释。

更多详细功能教程：https://open.hand-china.com/choerodon-ui/zh/tutorials/dynamic-filter-bar-doc


| 姓名 | 年龄 |
| --- | --- |
| 暂无数据 |  |

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Table, Button } from 'choerodon-ui/pro';
import { observer } from 'mobx-react';

const menuData = [
  {
    creationDate: '2021-12-07 14:37:23',
    createdBy: 1,
    lastUpdateDate: '2021-12-08 09:25:56',
    lastUpdatedBy: 1,
    objectVersionNumber: 8,
    searchId: '25',
    searchCode: 'HMSG.NOTICE',
    searchName: '公司查询',
    defaultFlag: 0,
    saveFilterValue: 0,
    remark: null,
    userId: '=f0-78Q-PQKkE_PPHh51mxg===',
    tenantId: 0,
    isTenant: 1,
    conditionList: [
      {
        fieldName: 'name',
        comparator: 'EQUAL',
        type: 'string',
        label: '姓名',
      },
      {
        fieldName: 'age',
        comparator: 'EQUAL',
        type: 'number',
        label: '年龄',
        usedFlag: 1,
      },
      {
        fieldName: 'code',
        comparator: 'EQUAL',
        type: 'object',
        label: '代码描述',
        lovCode: 'LOV_CODE',
      },
      {
        fieldName: 'email',
        type: 'email',
        comparator: 'EQUAL',
        label: '邮箱',
      },
      {
        fieldName: 'test',
```

## 自定义搜索条

queryBar 采用钩子类型自定义搜索条，预置搜索条组件可导出配合使用。


| 姓名 | 年龄 |
| --- | --- |
|  | 彭霞 |
|  | 孔秀兰 |
|  | 孟艳 |
|  | 邱芳 |
|  | 叶芳 |
|  | 雷秀兰 |
|  | 唐静 |
|  | 赵秀英 |
|  | 杨军 |
|  | 谢秀兰 |

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Table, Button, Form } from 'choerodon-ui/pro';

const { FilterBar } = Table;

const optionData = [
  { text: '男', value: 'M' },
  { text: '女', value: 'F' },
];

const QueryBar = (props) => {
  const {
    queryFields,
    queryDataSet,
    queryFieldsLimit,
    dataSet,
    buttons,
    defaultShowMore = true,
  } = props;
  const [showMore, setShowMore] = React.useState(defaultShowMore);
  const toggleShowMore = React.useCallback(() => setShowMore(!showMore), [
    showMore,
  ]);
  const handleQuery = React.useCallback(() => queryDataSet.query(), [
    queryDataSet,
  ]);
  const handleReset = React.useCallback(() => queryDataSet.reset(), [
    queryDataSet,
  ]);
  if (queryDataSet) {
    return (
      <>
        <Form columns={queryFieldsLimit} dataSet={queryDataSet}>
          {showMore ? queryFields : queryFields.slice(0, queryFieldsLimit)}
          <div newLine>
            <Button dataSet={null} onClick={handleQuery}>
              查询
            </Button>
            <Button onClick={handleReset}>重置</Button>
            <Button onClick={toggleShowMore}>显示更多</Button>
            {buttons}
          </div>
        </Form>
        <FilterBar
          {...props}
          // 官网 demo 需要,正常项目内使用无需传 prefixCls
          prefixCls="c7n-pro-table"
          buttons={[]}
        />
      </>
    );
```

## 自定义查询 DataSet

自定义列表头部查询 DataSet，更灵活处理查询数据源逻辑。

| 姓名 | 年龄 | 性别 | 开始日期 | 性别（多值） |
| --- | --- | --- | --- | --- |
|  | 彭霞 | 63 | 女 | 2020-09-01 |
|  | 孔秀兰 | 84 | 男 |  |
|  | 孟艳 | 70 | 男 |  |
|  | 邱芳 | 86 | 男 |  |
|  | 叶芳 | 45 | 女 |  |

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Table } from 'choerodon-ui/pro';

const { Column } = Table;

class App extends React.Component {
  qds = new DataSet({
    autoQuery: true,
    name: 'user',
    pageSize: 1,
    fields: [
      { name: 'name', type: 'string', label: '姓名' },
      { name: 'age', type: 'number', label: '年龄' },
      {
        name: 'code',
        type: 'object',
        label: '代码描述',
        lovCode: 'LOV_CODE',
      },
      {
        name: 'code_code',
        type: 'string',
        label: '代码',
        maxLength: 20,
        bind: 'code.code',
        ignore: 'always',
      },
      {
        name: 'code_description',
        type: 'string',
        label: '代码描述',
        bind: 'code.description',
        ignore: 'always',
      },
    ],
  });

  ds = new DataSet({
    primaryKey: 'userid',
    name: 'user',
    autoQuery: true,
    pageSize: 5,
    queryDataSet: this.qds,
    selection: 'single',
    fields: [
```

## Spin 受控

Table Spin 受控与自定义渲染展示。

| 编号 | 年龄 | 姓名 |
| --- | --- | --- |
|  | 0 | 63 |
|  | 1 | 84 |
|  | 2 | 70 |
|  | 3 | 86 |
|  | 4 | 45 |

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Table, Button, message } from 'choerodon-ui/pro';

const { Column } = Table;

class App extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      spinProps: {},
    };
  }

  ds = new DataSet({
    primaryKey: 'userid',
    name: 'user',
    autoQuery: true,
    pageSize: 5,
    fields: [
      {
        name: 'userid',
        type: 'string',
        label: '编号',
        required: true,
        unique: true,
        help: '主键，区分用户',
      },
      { name: 'name', type: 'intl', label: '姓名' },
      {
        name: 'age',
        type: 'number',
        label: '年龄',
        unique: 'uniqueGroup',
        max: 100,
        step: 1,
        help: '用户年龄，可以排序',
      },
    ],
  });

  handleUp = () => {
    this.setState({
      spinProps: { indicator: this.c7nIcon, size: 'large', spinning: true },
    });
    message.success('启用自定义Spin');
```

## 按钮受控

结合 mobx 处理一些按钮状态控制，避免在事件中使用 state 导致性能问题。

| 编号 | 姓名 | 年龄 | 性别 | 是否开启 |
| --- | --- | --- | --- | --- |
|  | 0 | 彭霞 | 63 | 女 |
|  | 1 | 孔秀兰 | 84 | 男 |
|  | 2 | 孟艳 | 70 | 男 |
|  | 3 | 邱芳 | 86 | 男 |
|  | 4 | 叶芳 | 45 | 女 |

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { observer } from 'mobx-react-lite';
import {
  DataSet,
  Table,
  Button,
} from 'choerodon-ui/pro';

const HeaderButtons = observer(props => {
  const isDisabled = props.dataSet.selected.length === 0;

  return (
    <Button icon="delete" disabled={isDisabled}>
      删除
    </Button>
  );
});

const App = observer(() => {
  const userDs = new DataSet({
    primaryKey: 'userid',
    name: 'user',
    autoQuery: true,
    pageSize: 5,
    fields: [
      {
        name: 'userid',
        type: 'string',
        label: '编号',
        required: true,
      },
      {
        name: 'name',
        type: 'intl',
        label: '姓名',
      },
      {
        name: 'age',
        type: 'number',
        label: '年龄',
        max: 100,
        step: 1,
      },
      {
        name: 'sex',
```

## 动态配置字段编辑器

动态切换字段编辑器，根据字段基础的值来改变字段性别编辑器为 lov 或 select。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Table, Switch, Select } from 'choerodon-ui/pro';

const { Column } = Table;

class App extends React.Component {
  optionDs = new DataSet({
    selection: 'single',
    queryUrl: '/common/code/HR.EMPLOYEE_GENDER/',
    autoQuery: true,
  });

  userDs = new DataSet({
    autoCreate: true,
    primaryKey: 'userid',
    transport: {
      read({ params: { page, pagesize } }) {
        return {
          url: `/dataset/user/page/${pagesize}/${page}`,
        };
      },
    },
    pageSize: 5,
    fields: [
      {
        name: 'base',
        type: 'string',
        label: '基础',
      },
      {
        name: 'sex',
        label: '性别',
        computedProps: {
          type: ({ record }) => {
            return record && record.get('base') === 'Lov' ? 'object' : 'string';
          },
          lovCode: ({ record }) => {
            return record && record.get('base') === 'Lov' ? 'LOV_CODE' : null;
          },
          options: ({ record }) => {
            return record && record.get('base') === 'Lov'
              ? null
              : this.optionDs;
          },
        },
        required: true,
      },
      {
        name: 'userid',
        type: 'string',
```

## 自适应高度

通过 autoHeight 使得表格可以自适应容器高度，内容超出表内滚动，并且保持表头固定。(需要父级元素非仅由 Table 撑开；若存在筛选条，需要将筛选条的高度预留在内)。

autoHeight 属性:

| 类型 | 默认值 / 自定义 |
| --- | --- |
| boolean | false |
| boolean | true = { type: 'minHeight', diff: 80 } |
| object | { type: 'minHeight' \| 'maxHeight', diff: number(Table 自适应底部预留调整参数;单位默认 px) } |

| 编号 | 年龄 | 是否开启 | 姓名 |
| --- | --- | --- | --- |
|  | 0 | 63 |  |
|  | 1 | 84 |  |
|  | 2 | 70 |  |
|  | 3 | 86 |  |
|  | 4 | 45 |  |

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Table } from 'choerodon-ui/pro';

const { Column } = Table;

class App extends React.Component {
  userDs = new DataSet({
    primaryKey: 'userid',
    name: 'user',
    autoQuery: true,
    pageSize: 5,
    fields: [
      {
        name: 'userid',
        type: 'string',
        label: '编号',
        required: true,
      },
      {
        name: 'name',
        type: 'intl',
        label: '姓名',
      },
      {
        name: 'age',
        type: 'number',
        label: '年龄',
        max: 100,
        step: 1,
      },
      {
        name: 'sex',
        type: 'string',
        label: '性别',
        lookupCode: 'HR.EMPLOYEE_GENDER',
        required: true,
      },
      { name: 'enable', type: 'boolean', label: '是否开启' },
    ],
  });

  demoDs = new DataSet({
    autoCreate: true,
    fields: [{ name: 'autoHeight', defaultValue: true }],
  });

  render() {
    return (
      <div style={{ height: '500px' }}>
        <div style={{ height: '100%' }}>
          <Table
            autoHeight={{ type: 'maxHeight', diff: 20 }}
```

## 虚拟滚动

虚拟滚动，virtual

在大数据量并同时对性能需求很高的情况下建议开启。

详细使用指南：https://open.hand-china.com/choerodon-ui/zh/tutorials/table-virtual

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Table } from 'choerodon-ui/pro';

class App extends React.Component {
  userDs = new DataSet({
    primaryKey: 'userid',
    name: 'large-user',
    autoQuery: true,
    pageSize: 10,
    fields: [
      {
        name: 'userid',
        type: 'string',
        label: '编号',
        required: true,
        unique: true, // 唯一索引或联合唯一索引组名 设置可编辑只有新增才能编辑,确保该字段或字段组唯一性
        help: '主键，区分用户',
      },
      {
        name: 'name',
        type: 'intl',
        label: '姓名',
      },
      {
        name: 'age',
        type: 'number',
        label: '年龄',
        unique: 'uniqueGroup',
        max: 100,
        step: 1,
        help: '用户年龄，可以排序',
      },
      {
        name: 'numberMultiple',
        type: 'number',
        label: '数值多值',
        multiple: true,
        min: 10,
        max: 100,
        step: 0.5,
      },
      {
        name: 'code',
        type: 'object',
        label: '代码描述',
```

## 鼠标批量选择

在 rowbox 列上鼠标保持按下拖拉,对两个 rowbox 之间的行进行批量勾选。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Table } from 'choerodon-ui/pro';

const { Column } = Table;

const nameDynamicProps = {
  // 当Sex为M(男)的时候 该属性为必须输入字段 即为 field 中 require = true
  required({ record }) {
    return record && record.get('sex') === 'M';
  },
};

class App extends React.Component {
  options = new DataSet({
    fields: [
      {
        name: 'value',
        type: 'string',
      },
      {
        name: 'meaning',
        type: 'string',
      },
    ],
  });

  userDs = new DataSet({
    primaryKey: 'userid',
    name: 'user',
    autoQuery: true,
    pageSize: 10,
    transport: {
      read: {
        url: '/dataset/user/queries',
      },
      create: {
        url: '/dataset/user/mutations',
        method: 'put',
      },
    },
    fields: [
      {
        name: 'userid',
        type: 'string',
        label: '编号',
        required: true,
        unique: true, // 唯一索引或联合唯一索引组名 设置可编辑只有新增才能编辑,确保该字段或字段组唯一性
        help: '主键，区分用户',
      },
      {
        name: 'name',
        type: 'intl',
        label: '姓名',
        computedProps: nameDynamicProps,
```

## 拖拽集成

拖拽集成，点击对应按钮查看不同类型拖拽示例。

| 编号 | 年龄 | 是否开启 | 姓名 | 操作 |
| --- | --- | --- | --- | --- |
|  | 0 | 63 |  | 彭霞 |
|  | 1 | 84 |  | 孔秀兰 |
|  | 2 | 70 |  | 孟艳 |
|  | 3 | 86 |  | 邱芳 |
|  | 4 | 45 |  | 叶芳 |

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import {
  DataSet,
  Table,
  Form,
  TextField,
  NumberField,
  SelectBox,
  Modal,
  Button,
} from 'choerodon-ui/pro';

const { Column } = Table;

class EditButton extends React.Component {
  handleClick = (e) => {
    const { record, onClick } = this.props;
    onClick(record, e);
  };

  render() {
    return (
      <Button
        funcType="flat"
        icon="mode_edit"
        onClick={this.handleClick}
        size="small"
      />
    );
  }
}

class App extends React.Component {
  userDs = new DataSet({
    primaryKey: 'userid',
    name: 'user',
    autoQuery: true,
    pageSize: 5,
    fields: [
      {
        name: 'userid',
        type: 'string',
        label: '编号',
        required: true,
      },
      {
        name: 'name',
```

## 用户个性化

支持对列的各项属性进行配置并个性化存储。全局配置 customizedSave | customizedLoad 个性化处理钩子，结合后端 API 进行存储或钩子内配置前端缓存。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import {
  DataSet,
  Table,
  Form,
  TextField,
  NumberField,
  SelectBox,
  Modal,
  Button,
  Icon,
} from 'choerodon-ui/pro';

const { Column } = Table;

const EditButton = (props) => {
  const handleClick = (e) => {
    const { record, onClick } = props;
    onClick(record, e);
  };

  return (
    <Button
      funcType="flat"
      icon="mode_edit"
      onClick={handleClick}
      size="small"
    />
  );
};

class App extends React.Component {
  state = { customizedCode: 'customized', heightChangeable: true };

  style = { height: 'calc(100vh - 100px)' };

  userDs = new DataSet({
    primaryKey: 'userid',
    transport: {
      read({ params: { page, pagesize } }) {
        return {
          url: `/dataset/user/page/${pagesize}/${page}`,
        };
      },
    },
    autoQuery: true,
    pageSize: 5,
```

## 拖拽渲染示例

可以通过 rowDragRender 里面方法进行对于整体的拖拽控制，如 droppableProps，draggableProps 控制是否可以放入和拖动等。更多查看 react-beautiful-dnd。在 1.5.7 版本扩展 draggableProps.isDragDisabled 属性支持回调函数：(record?: Record) => boolean，可以更灵活地对每一行进行拖拽控制。

| 编号 | 年龄 | 是否开启 | 姓名 | 操作 |
| --- | --- | --- | --- | --- |
|  |  | 0 | 63 |  |
|  |  | 1 | 84 |  |
|  |  | 2 | 70 |  |
|  |  | 3 | 86 |  |
|  |  | 4 | 45 |  |

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import {
  DataSet,
  Table,
  Form,
  TextField,
  NumberField,
  SelectBox,
  Modal,
  Button,
} from 'choerodon-ui/pro';

const { Column } = Table;

const { TableRow } = Table;

class EditButton extends React.Component {
  handleClick = (e) => {
    const { record, onClick } = this.props;
    onClick(record, e);
  };

  render() {
    return (
      <Button
        funcType="flat"
        icon="mode_edit"
        onClick={this.handleClick}
        size="small"
      />
    );
  }
}

class App extends React.Component {
  userDs = new DataSet({
    primaryKey: 'userid',
    name: 'user',
    autoQuery: true,
    pageSize: 5,
    fields: [
      {
        name: 'userid',
        type: 'string',
        label: '编号',
```

## 头部汇总条

对字段进行头部汇总展示，buttonsLimit 默认为 3。

| 姓名 | 年龄 |
| --- | --- |
|  | 彭霞 |
|  | 孔秀兰 |
|  | 孟艳 |
|  | 邱芳 |
|  | 叶芳 |

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Table } from 'choerodon-ui/pro';

const optionData = [
  { text: '男', value: 'M' },
  { text: '女', value: 'F' },
];

class App extends React.Component {
  optionDs = new DataSet({
    data: optionData,
    selection: 'single',
  });

  ds = new DataSet({
    primaryKey: 'userid',
    name: 'user',
    autoQuery: true,
    pageSize: 5,
    queryFields: [
      { name: 'name', type: 'string', label: '姓名' },
      { name: 'age', type: 'number', label: '年龄' },
      {
        name: 'sex.text',
        type: 'string',
        label: '性别',
        textField: 'text',
        valueField: 'value',
        options: this.optionDs, // 下拉框组件的菜单数据集
        defaultValue: 'F',
      },
      { name: 'date.startDate', type: 'date', label: '开始日期' },
      {
        name: 'sexMultiple',
        type: 'string',
        label: '性别（多值）',
        lookupCode: 'HR.EMPLOYEE_GENDER',
        multiple: true,
      },
    ],
    fields: [
      { name: 'userid', type: 'string', label: '编号', required: true },
      { name: 'name', type: 'string', label: '姓名' },
```

## 聚合视图

单元格内多字段聚合展示视图。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import isNaN from 'lodash/isNaN';
import moment from 'moment';
import {
  DataSet,
  Button,
  Table,
  NumberField,
  TextArea,
  DateTimePicker,
  SelectBox,
  AutoComplete,
  Row,
  Col,
} from 'choerodon-ui/pro';

const { Column } = Table;

function sexIdRenderer({ record }) {
  // 获取性别codeValueId
  return record.getField('sex').getLookupData().codeValueId;
}

function aggregationRendereer({ text, record }) {
  return (
    <Row>
      <Col span={6}>{record.get('email')}</Col>
      <Col span={18}>{text}</Col>
    </Row>
  );
}

function handleUserDSLoad({ dataSet }) {
  const first = dataSet.get(0);
  if (first) {
    first.selectable = false;
  }
}

function renderColumnFooter(dataset, name) {
  const max = Math.max(
    0,
    ...dataset.data
      .map((record) => record.get(name))
      .filter((value) => !isNaN(value)),
  );
  return `最大年龄：${NumberField.format(max)}`;
}

function renderColumnHeader(dataset, name) {
  const field = dataset.getField(name);
  return (
    <span>
      <i>-=</i>
      {field ? field.get('label') : ''}
      <i>=-</i>
    </span>
  );
}
```

## 数据分组

```javascript
import React from 'react';
import ReactDOM from 'react-dom';

import { useDataSet, Table, Form, SelectBox, Switch } from 'choerodon-ui/pro';

const { Option } = SelectBox;

const App = () => {
  const userDs = useDataSet(
    () => ({
      strictPageSize: false,
      data: [
        { id: 1, name: '张三', code: 'a', company: '汉得', dept: '人事' },
        { id: 2, name: '李四', code: 'b', company: '汉得', dept: '人事' },
        {
          id: 3,
          name: '王五',
          code: 'c',
          company: '汉得',
          dept: '研发',
          parentDept: '人事',
        },
        {
          id: 4,
          name: '赵六',
          code: 'd',
          company: '汉得',
          dept: '研发',
          parentDept: '人事',
        },
        {
          id: 5,
          name: '孙七',
          code: 'e',
          company: '甄云',
          dept: '人事',
          parentCompany: '汉得',
        },
        {
          id: 6,
          name: '周八',
          code: 'f',
          company: '甄云',
          dept: '人事',
```

## 进阶数据分组

更为复杂的数据分组场景。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { action } from 'mobx';
import {
  useDataSet,
  Table,
  CheckBox,
  Row,
  Col,
  Button,
} from 'choerodon-ui/pro';

const App = () => {
  const [bodyExpanded, setBodyExpanded] = React.useState(false);
  // 物料
  const itemDs = useDataSet(
    () => ({
      paging: false,
      data: [
        {
          id: 1,
          company: '厦门XX食品有限公司',
          itemCode: 'A',
          itemName: '188836-笔记本电脑',
          itemSize: '15.9英寸',
          unitPrice: 9000,
          quantity: 10,
          amount: 90000,
          tax: 0.1,
          totalAmount: 1965310000,
          totalAmountNoTax: 1965000000,
          taxAmount: 310000,
        },
        {
          id: 2,
          company: '厦门XX食品有限公司',
          itemCode: 'B',
          itemName: '2984-汽车',
          itemSize: null,
          unitPrice: 80000,
          quantity: 20,
          amount: 1600000,
          tax: 0.1,
          totalAmount: 1965310000,
          totalAmountNoTax: 1965000000,
          taxAmount: 310000,
        },
        {
          id: 3,
          company: '厦门XX食品有限公司',
          itemCode: 'C',
          itemName: '12294-打印机',
          itemSize: null,
          unitPrice: 85000,
          quantity: 20,
```

## 异步计数

查询时通知后端是否自动统计总数。当 autoCount 设为 false 时， 查询的参数默认会带上count=N的参数（通过 configure 设置默认 autoCount 属性时，参数为defaultCount=N，用于区分全局设置和自定义设置），参数名和值可以通过全局配置 generatePageQuery 设置当查询结果中 countKey 对应的值是 Y 时，会发起计数查询的请求，请求地址同 read 的地址， 请求参数会带上 onlyCount=Y 的参数，参数名和值可以通过全局配置 generatePageQuery 设置

| 编号 | 年龄 | 是否开启 | 姓名 |
| --- | --- | --- | --- |
|  | 0 | 63 |  |
|  | 1 | 84 |  |
|  | 2 | 70 |  |
|  | 3 | 86 |  |
|  | 4 | 45 |  |

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Table } from 'choerodon-ui/pro';

const { Column } = Table;

class App extends React.Component {
  userDs = new DataSet({
    primaryKey: 'userid',
    transport: {
      read({ params: { page, pagesize, count, onlyCount } }) {
        if (onlyCount === 'Y') {
          return {
            url: '/dataset/user/count',
          };
        }
        if (count === 'N') {
          return {
            url: `/dataset/user/page/asynccount/${pagesize}/${page}`,
          };
        }
        return {
          url: `/dataset/user/page/${pagesize}/${page}`,
        };
      },
    },
    autoQuery: true,
    autoCount: false,
    pageSize: 5,
    fields: [
      {
        name: 'userid',
        type: 'string',
        label: '编号',
        required: true,
      },
      {
        name: 'name',
        type: 'intl',
        label: '姓名',
      },
      {
        name: 'age',
        type: 'number',
```

## 组合排序

DataSet 的 combineSort 属性值设置为 true 开启组合排序模式。给 Table 的列设置属性 sortable 来开启具体要排序的列。开启组合排序后，传到后端的排序参数字段 sort 为数组形式，数组值顺序为排序的优先级，例如：sort: ['age,desc', 'name,asc']

| 编号 | 姓名 | 年龄 | 性别 | 性别（多值） |
| --- | --- | --- | --- | --- |
|  | 0 | 彭霞 | 63 | 女 |
|  | 1 | 孔秀兰 | 84 | 男 |
|  | 2 | 孟艳 | 70 | 男 |
|  | 3 | 邱芳 | 86 | 男 |
|  | 4 | 叶芳 | 45 | 女 |

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Table } from 'choerodon-ui/pro';
import { observer } from 'mobx-react';

const optionData = [
  { text: '男', value: 'M' },
  { text: '女', value: 'F' },
];

@observer
class App extends React.Component {
  optionDs = new DataSet({
    data: optionData,
    selection: 'single',
  });

  ds = new DataSet({
    primaryKey: 'userid',
    name: 'user',
    pageSize: 5,
    autoQuery: true,
    // 配置开启组合排序
    combineSort: true,
    queryFields: [
      { name: 'name', type: 'string', label: '姓名' },
      { name: 'age', type: 'number', label: '年龄' },
      { name: 'code', type: 'object', label: '代码描述', lovCode: 'LOV_CODE' },
      { name: 'email', type: 'email', label: '邮箱' },
    ],
    fields: [
      { name: 'userid', type: 'string', label: '编号', required: true },
      { name: 'name', type: 'string', label: '姓名' },
      { name: 'age', type: 'number', label: '年龄', max: 100, step: 1 },
      {
        name: 'sex',
        type: 'string',
        label: '性别',
        lookupCode: 'HR.EMPLOYEE_GENDER',
      },
      {
        name: 'date.startDate',
        type: 'date',
        label: '开始日期',
```

## 数据复制&粘贴

实现 Table 与 Excel 表格之间的数据复制、粘贴功能。可编辑区域需要按下 shift 进行鼠标框选。

| 姓名 | 部门 | 员工状态 | 年龄 | 性别 | 邮箱 | 是否开启 | 操作 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 暂无数据 |  |  |  |  |  |  |  |

```javascript
import React, { useMemo } from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Table, Button } from 'choerodon-ui/pro';
import { Tag } from 'choerodon-ui';

const App = () => {
  const ds = useMemo(
    () =>
      new DataSet({
        primaryKey: 'userid',
        queryUrl: 'https://hzero-test.open.hand-china.com/mock/sortUser',
        pageSize: 10,
        dataKey: 'rows',
        autoQuery: true,
        // 配置开启组合排序
        combineSort: true,
        queryFields: [
          { name: 'name', type: 'string', label: '姓名' },
          { name: 'age', type: 'number', label: '年龄' },
          { name: 'email', type: 'email', label: '邮箱' },
        ],
        fields: [
          { name: 'userid', type: 'string', label: '编号', required: true },
          { name: 'name', type: 'string', label: '姓名' },
          { name: 'dept', type: 'string', label: '部门' },
          { name: 'age', type: 'number', label: '年龄', max: 100, step: 1 },
          { name: 'email', type: 'email', label: '邮箱' },
          { name: 'userStatus', type: 'boolean', label: '员工状态' },
          {
            name: 'sex',
            type: 'string',
            label: '性别',
            lookupCode: 'HR.EMPLOYEE_GENDER',
          },
          {
            name: 'date.startDate',
            type: 'date',
            label: '开始日期',
            defaultValue: new Date(),
          },
          { name: 'enable', type: 'boolean', label: '是否开启' },
        ],
        events: {
          query: ({ params, data }) => {
            // 组合排序模式下，排序参数以数组形式传递到后端
            console.log('advanced bar query parameter', params, data);
            return true;
          },
        },
      }),
    [],
  );

  const command = [
    <Button key="edit" funcType="link">
      禁用
    </Button>,
    <Button key="opera" funcType="link">
      启用
    </Button>,
  ];
```

## 多表拖拽

使用 react-beautiful-dnd 扩展多表之间的行拖拽能力。开启 rowDraggable 和 customDragDropContenxt 属性，同时使用 id 属性区分 Table 拖拽标识. 批量拖拽参考：https://github.com/atlassian/react-beautiful-dnd/blob/master/docs/patterns/multi-drag.md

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
import { DataSet, Table } from 'choerodon-ui/pro';
import { DragDropContext } from 'react-beautiful-dnd';

const { Column } = Table;

const RenderLeftTable = ({ dataSet }) => {
  return (
    <Table
      name="table"
      id="source"
      dataSet={dataSet}
      rowDraggable
      customDragDropContenxt
    >
      <Column name="userid" />
      <Column name="name" />
    </Table>
  );
};

const RenderRightTable = ({ dataSet }) => {
  return (
    <Table
      name="table"
      id="target"
      dataSet={dataSet}
      rowDraggable
      customDragDropContenxt
    >
      <Column name="userid" />
      <Column name="name" />
    </Table>
  );
};

class App extends React.Component {
  sourceDs = new DataSet({
    primaryKey: 'userid',
    data: [
```

## 排序和筛选

列配置 sortable 即开启排序，配置为函数类型则为前端排序，DataSet 配置 combineSort 开启组合排序，可进一步配置 Table 的 combineSortConfig 属性配置前端或后端排序。列配置 filter 开启列筛选，可进一步配置为函数自定义筛选逻辑。

| 编号 | 年龄 | 是否开启 | 姓名 | 性别 | 代码描述（多值） | 性别（多值） | 开始日期 | 操作 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  | 0 | 63 |  | 彭霞 | 女 | HR.EMPLOYEE_GENDER | 女男 | 2020-09-01 |
|  | 1 | 84 |  | 孔秀兰 | 男 | HR.EMPLOYEE_GENDER | 女 |  |
|  | 2 | 70 |  | 孟艳 | 男 | HR.EMPLOYEE_GENDER | 女 |  |
|  | 3 | 86 |  | 邱芳 | 男 | HR.EMPLOYEE_GENDER | 女 |  |
|  | 4 | 45 |  | 叶芳 | 女 | HR.EMPLOYEE_GENDER | 女 |  |
|  | 5 | 49 |  | 雷秀兰 | 男 | HR.EMPLOYEE_GENDER | 女 |  |
|  | 6 | 51 |  | 唐静 | 男 | HR.EMPLOYEE_GENDER | 男 |  |
|  | 7 | 36 |  | 赵秀英 | 女 | HR.EMPLOYEE_GENDER | 男 |  |
|  | 8 | 64 |  | 杨军 | 男 | HR.EMPLOYEE_GENDER | 男男 |  |
|  | 9 | 57 |  | 谢秀兰 | 男 | HR.EMPLOYEE_GENDER | 女女 |  |

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import {
  DataSet,
  Table,
  Form,
  TextField,
  NumberField,
  CheckBox,
  SelectBox,
  Modal,
  Button,
} from 'choerodon-ui/pro';
import { runInAction } from 'mobx';

const { Column } = Table;

const EditButton = (props) => {
  const handleClick = (e) => {
    const { record, onClick } = props;
    onClick(record, e);
  };

  return (
    <Button
      funcType="flat"
      icon="mode_edit"
      onClick={handleClick}
      size="small"
    />
  );
};

class App extends React.Component {
  oriRecords;

  userDs = new DataSet({
    primaryKey: 'userid',
    transport: {
      read({ params: { page, pagesize } }) {
        return {
          url: `/dataset/user/page/10/1`,
        };
      },
```

## 功能总和

极其复杂的案例，通过操作了解更多 Table 功能。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import moment from 'moment';
import { action } from 'mobx';
import isNaN from 'lodash/isNaN';
import {
  DataSet,
  Table,
  TextField,
  NumberField,
  TextArea,
  DateTimePicker,
  Select,
  SelectBox,
  Modal,
  Button,
  AutoComplete,
} from 'choerodon-ui/pro';
import { configure } from 'choerodon-ui';

const { Column } = Table;
const { Option } = Select;

// 前端导出配置
configure({
  xlsx: () => import('xlsx'),
});

function sexIdRenderer({ dataSet, record }) {
  // 获取性别codeValueId
  const value = record.get('sex') || [];
  const field = dataSet.getField('sex');
  return value.map((v) => field.getLookupData(v, record).codeValueId).join(',');
}

function renderPhoneEditor(record) {
  const region = (
    <Select record={record} name="phone-region">
      <Option value="+81">+81</Option>
      <Option value="+00">+00</Option>
    </Select>
  );
  return (
    <TextField
      addonBefore={region}
      addonBeforeStyle={{
        border: 'none',
        padding: 0,
        maxWidth: '60px',
        width: '35%',
      }}
    />
  );
}
```

## API

### Table

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| columns | 列组， 优先级和性能高于children | 类型ColumnProps[] |
| groups | 分组 | 类型TableGroup[]版本1.5.1 |
| header | 表头 | 类型ReactNode (records) => ReactNode |
| footer | 表脚 | 类型ReactNode (records) => ReactNode |
| border | 是否显示边框 | 类型boolean默认值globalConfig.tableBorder |
| columnEditorBorder | 是否显示编辑器边框 | 类型boolean默认值globalConfig.tableBorder版本1.4.0 |
| selectionMode | 选择记录的模式, 可选值: rowbox \| treebox \| click \| dblclick \| mousedown \| none | 类型string默认值rowbox |
| selectionBoxRenderer | 勾选框渲染器 | 类型({ record, element }) => ReactNode版本1.5.4 |
| alwaysShowRowBox | 是否一直显示 rowbox, 开启后在其他模式下也会显示 rowbox。selectionMode 为 rowbox 和 dblclick 时，勾选框常显 | 类型boolean默认值false |
| onRow | 设置行属性 | 类型({ dataSet, record, index, expandedRow }) => object |
| buttons | 功能按钮，内置按钮可添加 afterClick 钩子，用于执行除了默认行为外的动作，可选值：add \| delete \| remove \| save \| query \| reset \| expandAll \| collapseAll \| export 或 数组 或 自定义按钮，数组为可选值字符串+按钮配置属性对象 | 类型string [string, object] ReactNode object |
| buttonsLimit | 头部显示功能按钮的数量，超出限制放入更多下拉（表格按钮过多的场景） | 类型number版本1.4.5 |
| queryFields | 自定义查询字段组件或默认组件属性（支持替换或扩展查询组件属性的场景），默认会根据 queryDataSet 中定义的 field 类型自动匹配组件 | 类型ReactNode[] object |
| queryFieldsLimit | 头部显示的查询字段的数量，超出限制的查询字段放入弹出窗口 | 类型number |
| queryBar | 查询条, 可选值为钩子或者内置类型：filterBar \| professionalBar \| advancedBar \| normal \| bar \| comboBar \| none | 类型string ({ dataSet, queryDataSet, buttons, pagination, queryFields, queryFieldsLimit }) => ReactNode默认值globalConfig.queryBar |
| queryBarProps | 查询条参数，不同查询条参数配置应对应。当查询条是全局配置的自定义查询条，需要传递自定义参数时可以用此属性。 | 类型object版本1.4.1 |
| summaryBar | 汇总条, 可选值为钩子或者字段 name | 类型string ({ dataSet, summaryFieldsLimit }) => ReactNode |
| summaryBarFieldWidth | 汇总条单字段宽度 | 类型number默认值170 |
| summaryFieldsLimit | 头部显示的汇总字段的数量，超出限制的查询字段收起 | 类型number |
| useMouseBatchChoose | 是否使用鼠标批量选择,开启后在 rowbox 的情况下可以进行鼠标拖动批量选择,在起始的 rowbox 处按下,在结束位置松开 | 类型boolean默认值globalConfig.tableUseMouseBatchChoose |
| rowHeight | 行高，设置为 auto 时，若单元格中内容超长则会换行显示 | 类型number auto ({ size }) => number auto默认值globalConfig.tableRowHeight版本1.5.2(支持钩子) |
| headerRowHeight | 头行高 | 类型number auto ({ size }) => number auto默认值rowHeight版本1.5.1 |
| footerRowHeight | 脚行高 | 类型number auto ({ size }) => number auto默认值rowHeight版本1.5.1 |
| defaultRowExpanded | 默认行是否展开，当 dataSet 没有设置 expandField 时才有效 | 类型boolean默认值false |
| expandRowByClick | 通过点击行来展开子行 | 类型boolean默认值false |
| expandedRowRenderer | 展开行渲染器 | 类型({ dataSet, record }) => ReactNode |
| expandIcon | 自定义展开图标 | 类型({ prefixCls, expanded, expandable, needIndentSpaced, record, onExpand }) => ReactNode |
| expandIconColumnIndex | 展开图标所在列索引 | 类型number |
| expandIconAsCell | 展开图标是否单独单元格展示 | 类型boolean默认值true false(tree mode) |
| indentSize | 展示树形数据时，每层缩进的宽度 | 类型number默认值15 |
| filter | 数据过滤， 返回值 true - 显示 false - 不显示 | 类型(record) => boolean |
| treeFilter | 树形数据过滤, 优先级高于 filter, 返回值 true - 显示 false - 不显示 | 类型(record) => boolean版本1.5.4 |
| mode | 表格展示的模式，tree 需要配合 dataSet 的 idField 和 parentField 来展示，可选值: list \| tree | 类型string默认值list |
| editMode | 表格编辑的模式，可选值: cell \| inline | 类型string默认值cell |
| filterBarFieldName | queryBar为bar时，直接输入的过滤条件的字段名 | 类型string默认值params |
| filterBarPlaceholder | queryBar为bar时输入框的占位符 | 类型string |
| pagination | 分页器，参考配置项或pagination，设为 false 时不展示表格分页 | 类型object false |
| highLightRow | 当前行高亮, 可选值: boolean \| focus \| click, true - 始终显示高亮行, 'click' - 点击行后始终显示高亮行， 'focus' - 表格获焦时显示高亮行 | 类型boolean string默认值globalConfig.tableHighLightRow |
| selectedHighLightRow | 勾选行高亮 | 类型boolean默认值globalConfig.tableSelectedHighLightRow |
| columnResizable | 可调整列宽, 可以传入 xZoom 矫正横向缩放引起的计算误差 | 类型boolean xZoom: number }默认值globalConfig.tableColumnResizable |
| columnHideable | 可调整列显示, customizable 为 true 才起作用 | 类型boolean默认值globalConfig.tableColumnHideable版本1.2.0 |
| columnTitleEditable | 可编辑列标题, customizable 为 true 才起作用 | 类型boolean默认值globalConfig.tableColumnTitleEditable版本1.2.0 |
| columnDraggable | 列拖拽, customizable 为 true 才起作用 | 类型boolean默认值globalConfig.tableColumnDraggable版本1.2.0 |
| rowDraggable | 行拖拽，实现行的拖拽；multiDrag 支持多行拖拽选中记录(树形不支持多拖) | 类型boolean 'multiDrag'默认值globalConfig.tableRowDraggable版本1.2.0 |
| multiDragSelectMode | 多行拖拽时，多选记录的方式: keyboard: ctrl + 点击; checkbox: 使用表格勾选框勾选 | 类型'keyboard' 'checkbox'默认值'keyboard'版本1.6.6 |
| dragColumnAlign | 增加一个可拖拽列，实现行拖拽 | 类型left\|right |
| pristine | 显示原始值（DS 修改内容后，保持表格显示值不变） | 类型boolean默认值false |
| onExpand | 点击展开图标时触发 | 类型(expanded, record) => void |
| virtual | 是否开启虚拟滚动，当设置表格高度时有效 | 类型boolean默认值globalConfig.tableVirtual |
| virtualCell | 虚拟单元格 | 类型boolean默认值globalConfig.tableVirtualCell版本1.3.0 |
| columnBuffer | 列的缓冲区。开启虚拟滚动后，在可见区域之前/之后要呈现的额外列数。且 columnBuffer 的值大于或等于 columnThreshold 的值 | 类型number默认值globalConfig.tableVirtualBuffer版本1.6.2 |
| columnThreshold | 列的阈值。开启虚拟滚动后，在呈现新列之前可见的列数。且 columnThreshold 的值小于或等于 columnBuffer 的值 | 类型number默认值globalConfig.tableVirtualBuffer版本1.6.2 |
| virtualSpin | 是否开启虚拟滚动 Spin | 类型boolean默认值false |
| autoWidth | 是否开启宽度自适应， 功能同 width: 'min-content' | 类型boolean默认值false版本1.4.5 |
| autoHeight | 是否开启高度自适应 | 类型boolean type: 'minHeight' 'maxHeight', diff: number(80) }默认值false |
| autoFootHeight | 是否开启是否单独处理 column footer | 类型boolean默认值false |
| autoFocus | 是否新增行自动获焦至第一个可编辑字段 | 类型boolean默认值false |
| editorNextKeyEnterDown | 是否开启回车跳转下一行编辑 | 类型boolean默认值true |
| onDragEnd | 完成拖拽后的触发事件 | 类型(dataSet, columns, resultDrag, provided) => void |
| columnsDragRender | 控制列的拖拽渲染 | 类型请查看DragRender配置项 |
| rowDragRender | 控制行的拖拽渲染 | 类型请查看DragRender配置项 |
| onDragEndBefore | 完成拖拽后,切换位置之前的触发事件，可以通过 resultDrag.destination.droppableId === 'table' or ‘tableHeader’ 来判断是行拖拽还是列拖拽,返回false阻止拖拽换位置。树形拖拽可通过 recordIndexFromTo 获取到正确的记录索引: [sourceRecordIndex, destinationRecordIndex] | 类型(dataSet, columns, resultDrag, provided, recordIndexFromTo: [number?, number?]) => false void \|resultDrag |
| keyboard | 开启关闭新增的快捷按钮事件 | 类型boolean默认值globalConfig.tableKeyboard |
| treeLoadData | 树形异步加载数据 | 类型({ record, dataSet }) => Promise版本1.1.0 |
| treeAsync | 树形异步加载，需要后端接口配合，对应的数据源会自动调用查询接口，接口参数中会带有 parentField 对应的参数名和 idField 对应的参数值，接口返回的数据会附加到已有的数据之中 | 类型((props: {record?: Record null;dataSet?: DataSet null;}) => TreeNodeRendererProps )默认值() {}版本1.1.0 |
| parityRow | 奇偶行 | 类型boolean默认值globalConfig.tableParityRow版本1.1.0 |
| rowNumber | 显示行号 | 类型boolean ({ record, dataSet, text, pathNumbers }) => ReactNode版本1.1.0 |
| clientExportQuantity | 导出一次轮询数量 | 类型number默认值100版本1.3.0 |
| showSelectionTips | 是否显示选中记录提示 | 类型boolean默认值globalConfig.tableShowSelectionTips版本1.3.0 |
| showCachedTips | 是否显示缓存记录提示， 优先级高于 showSelectionTips | 类型boolean默认值globalConfig.tableShowCachedTipsTips版本1.5.6 |
| showCachedSelection | 是否显示缓存选中记录 | 类型boolean版本1.4.4 |
| onShowCachedSelectionChange | 缓存选中记录显示回调 | 类型(boolean) => void版本1.4.4 |
| showSelectionCachedButton | 是否显示缓存选中记录按钮 | 类型boolean默认值true版本1.4.1 |
| showAllPageSelectionButton | 是否显示切换跨页全选按钮 | 类型boolean版本1.4.0 |
| customizable | 是否显示个性化设置入口按钮 | 类型boolean默认值globalConfig.customizable版本1.3.0 |
| customizedCode | 个性化编码，设置后默认将会存储列拖拽等个性化设置更改到 localStorage，如果要存储到后端, 请重写全局配置中的表格个性化钩子： customizedSave \| customizedLoad | 类型string版本1.2.0 |
| onCustomizedLoad | 表格个性化接口请求回调函数 | 类型(TableCustomized) => Promise版本1.6.3 |
| treeQueryExpanded | 树形结构下queryBar触发查询,自动展开树形结构 | 类型boolean版本1.3.1 |
| aggregation | 是否是聚合视图， 若有个性化则以个性化配置为主 | 类型boolean版本1.4.0 |
| onAggregationChange | 聚合视图变更钩子， 在个性化配置变更时触发 | 类型(aggregation) => void版本1.4.0 |
| cellHighlightRenderer | 单元格高亮渲染器 | 类型({ title, content, dataSet, record, name, className, style }, element) => ReactNode版本1.4.0 |
| showHeader | 是否显示表头 | 类型boolean默认值true版本1.4.2 |
| showRemovedRow | 是否显示临时移除的行，默认置灰显示 | 类型boolean默认值true版本1.4.4 |
| onColumnResize | 列宽改变的回调事件 | 类型({ column, width, index }) => void版本1.4.4 |
| searchCode | 动态筛选条后端接口唯一编码 | 类型string版本1.4.5 |
| rowBoxPlacement | 行选择框位置 | 类型可选值: start, end number默认值start版本1.4.5 |
| dragDropContextProps | react-beautiful-dnd DragDropContextProps | 类型DragDropContextProps版本1.5.1 |
| heightChangeable | 高度设置, customizable 为 true 才起作用 | 类型boolean默认值globalConfig.tableHeightChangeable版本1.5.1 |
| bodyExpandable | 表格体是否可展开 | 类型boolean版本1.5.1 |
| defaultBodyExpanded | 默认表格体是否展开 | 类型boolean默认值true版本1.5.1 |
| bodyExpanded | 表格体是否展开 | 类型boolean默认值true版本1.5.1 |
| onBodyExpand | 点击表格体展开图标时触发 | 类型(expanded) => void版本1.5.1 |
| onScrollTop | 纵向滚动事件(getScrollInfo - 1.5.6) | 类型(scrollTop, getScrollInfo) => void版本1.5.1 |
| onScrollLeft | 横向滚动事件(getScrollInfo - 1.5.6) | 类型(scrollLeft, getScrollInfo) => void版本1.5.1 |
| renderEmpty | 自定义渲染数据为空的状态 | 类型() => ReactNode版本1.5.2 |
| autoValidationLocate | 校验失败自动定位。如果多个组件的定位有冲突， 可以关闭自动定位， 通过手动调用 focus 方法来定位 | 类型boolean默认值true版本1.5.3 |
| boxSizing | 样式高度影响的范围，默认 content， 如果指定为 wrapper, 样式的高度会包括表格前后内容的高度， 且该高度发生变化会自动调整表格高度 | 类型'content' 'wrapper'默认值'content'版本1.5.6 |
| fullColumnWidth | 所有列都设置列宽且没有超出表格宽度时最后一列宽度是否自动填满表格 | 类型boolean默认值true版本1.5.6 |
| clipboard | 配置 Table 是否可复制粘贴，仅支持普通列表下使用，数据分组、虚拟滚动等特殊场景暂不支持。参考配置项 | 类型Clipboard默认值{ copy: false, paste: false }版本1.6.4 |
| customDragDropContenxt | 是否开启自定义 DragDropContenxt, 一般用于自定义 react-beautiful-dnd 的 DragDropContenxt 实现多表拖拽 | 类型boolean默认值false版本1.6.4 |
| selectionColumnProps | 行选择列属性扩展 | 类型ColumnProps版本1.6.4 |
| rowNumberColumnProps | 行号列属性 | 类型ColumnProps ((defaultProps: ColumnProps) => ColumnProps)版本1.6.5 |
| tableFilterBarButtonIcon | Table 动态筛选条按钮是否展示icon。true 展示默认icon，false不展示，对象类型可以分别设置具体icon | 类型boolean saveIconType?: string boolean; saveAsIconType?: resetIconType?: }版本1.6.6 |
| combineColumnFilter | 是否开启前端组合过滤 | 类型boolean默认值true版本1.6.6 |
| combineSortConfig | 组合排序配置, 默认开启前端、后端排序, 显示排序选项; 内置了前端组合排序函数, 如有复杂字段排序请自行实现排序函数。currentDataSort: 当前页排序(前端排序); allDataSort: 所有页排序(后端排序); showSortOption: 是否显示排序选项 | 类型{ currentDataSort?: boolean ((props: dataSet: DataSet, sortInfo: Map<string, SortOrder> }) => void); allDataSort?: boolean; showSortOption?: SortRangeOption; }版本1.6.6 |

更多属性请参考DataSetComponent。

### Table.Column

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| children | 子列组， JSX模式下请对应 ReactElement[] | 类型ColumnProps[] ReactElement[]版本1.5.1 |
| name | 列对照的字段名 | 类型string |
| width | 列宽，不推荐给所有列设置宽度，而是给某一列不设置宽度达到自动宽度的效果 | 类型number |
| defaultWidth | 列的默认宽度 | 类型number默认值globalConfig.tableColumnDefaultWidth\|globalConfig.tableAggregationColumnDefaultWidth版本1.5.1 |
| minWidth | 最小列宽 | 类型number默认值globalConfig.tableColumnDefaultMinWidth\|globalConfig.tableAggregationColumnDefaultMinWidth |
| title | 列头文字，优先级高于 header， 便于列头文字通过 header 钩子渲染的情况下可编辑 | 类型string |
| header | 列头 | 类型ReactNode ({ dataSet, name, title, aggregation, group:Group, aggregationTree: ReactElement[] }) => ReactNode |
| footer | 列脚 | 类型ReactNode ({ dataSet, name, aggregationTree: ReactElement[] }) => ReactNode |
| renderer | 单元格渲染回调 | 类型({ value, text, name, record, dataSet, rowGroup:Group, headerGroup:Group, aggregationTree: ReactElement[] }) => ReactNode |
| tagRenderer | 多值 Tag 渲染器 | 类型({ value, text, key, readOnly, invalid, disabled, onClose, className }: TagRendererProps) => ReactNode版本1.6.2 |
| editor | 编辑器, 设为 true 时会根据 field 的 type 自动匹配编辑器。不可编辑请使用 false 值，而不是在控件上加 disabled。如果有对输入框组件二次封装的需求，需要使用 React.forwardRef 转发 ref。 | 类型FormField ((record, name) => FormField boolean) boolean |
| lock | 是否锁定列（固定列）， 可选值 false \| true \| 'left' \| 'right' | 类型boolean\| string默认值false |
| align | 文字对齐方式，可选值： left \| center \| right | 类型string默认值globalConfig.tableColumnAlign |
| resizable | 是否可调整列宽度 | 类型boolean默认值globalConfig.tableColumnResizable |
| sortable | 是否可排序，前端排序(1.6.0)请定义CompareFn: (v1, v2, order) => number | 类型boolean CompareFn默认值false |
| filter | 是否可前端过滤 | 类型boolean ((props: record: Record, filterText?: string }) => boolean)默认值false版本1.6.0 |
| filterPopover | 前端过滤自定义筛选，此函数只负责渲染图层，需要自行编写各种交互 | 类型ReactNode ((props: FilterPopoverProps) => ReactNode)版本1.6.0 |
| hideable | 是否可隐藏 | 类型boolean默认值globalConfig.tableColumnHideable |
| titleEditable | 是否可编辑标题 | 类型boolean默认值globalConfig.tableColumnTitleEditable版本1.2.0 |
| style | 列单元格内链样式 | 类型object |
| className | 列单元格样式名 | 类型string |
| headerStyle | 列头内链样式 | 类型object |
| headerClassName | 列头样式名 | 类型string |
| footerStyle | 列脚内链样式 | 类型object |
| footerClassName | 列脚样式名 | 类型string |
| help | 额外信息，常用于提示 | 类型ReactNode |
| showHelp | 展示提示信息的方式。可选值 tooltip \| newLine \| none | 类型string默认值tooltip |
| onCell | 设置单元格属性 | 类型({ dataSet, record, column }) => object默认值globalConfig.tableColumnOnCell |
| command | 行操作按钮集（操作列），该值为数组 或 返回数组的钩子，内置按钮可添加 afterClick 钩子，用于执行除了默认行为外的动作，数组可选值：edit \| delete 或 [edit\| delete , 按钮配置属性对象] 或 自定义按钮 | 类型(string [string, object] ReactNode)[] ({ dataSet, record, aggregation }) => (string ReactNode object )[] |
| hidden | 隐藏列 | 类型boolean |
| tooltip | 用 Tooltip 显示单元格内容。可选值 none \| always \| overflow | 类型string默认值globalConfig.tooltip |
| tooltipProps | 用于配置 Tooltip 相关参数 | 类型TooltipProps版本1.5.6 |
| aggregation | 是否是聚合列， 平铺视图下不显示 | 类型boolean |
| aggregationLimit | 聚合显示条目数量上限，超过限制的条目可通过展开按钮来显示 | 类型number默认值4 |
| aggregationDefaultExpandedKeys | 默认展开指定的聚合列下的树节点 | 类型(string number)[] |
| aggregationDefaultExpandAll | 默认展开所有聚合列下的树节点 | 类型boolean |
| aggregationTreeIndex | 聚合单元格中的列索引 | 类型number默认值0版本1.5.2 |
| hiddenInAggregation | 在聚合列下是否隐藏 | 类型boolean (record) => boolean |
| highlightRenderer | 单元格高亮渲染器 | 类型({ title, content, dataSet, record, name, className, style }, element) => ReactNode |
| aggregationLimitDefaultExpanded | 聚合超过限制的条目默认是否展开显示 | 类型boolean (record) => boolean版本1.5.1 |
| sortableCallback | 排序结束的回调函数 | 类型(props: dataSet: DataSet, field: Field, order?: string }) => void版本1.6.6 |

### TableGroup

1.5.1 版本新增方法。

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| type | 分组类型， 可选值 column \| row \| header \| none | 类型string默认值none |
| name | 分组对照的字段名 | 类型string |
| parentField | 树形分组对照的父字段名 | 类型string |
| hidden | 隐藏组, 只适用于类型为 header 的分组 | 类型boolean |
| columnProps | 列属性 | 类型ColumnProps |

### Table.FilterBar

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| paramName | 输入的过滤条件的字段名 | 类型string默认值params |
| placeholder | 输入框的占位符 | 类型string默认值过滤表 |
| queryBarProps.editorProps(1.6.4) | 扩展弹出编辑器属性 | 类型(props: name: string, record?: Record, editor: ReactElement}) => object; |

更多属性请参考TablequeryBar属性的钩子参数。

### Table.AdvancedQueryBar

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| queryFieldsLimit | 头部显示的查询字段的数量，超出限制的查询字段放入弹出窗口 | 类型number默认值1 |

更多属性请参考TablequeryBar属性的钩子参数。

### Table.ToolBar

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| queryFieldsLimit | 头部显示的查询字段的数量，超出限制的查询字段放入弹出窗口 | 类型number默认值1 |
| pagination | 分页器，参考pagination | 类型PaginationComponent |

更多属性请参考TablequeryBar属性的钩子参数。

### Table.DynamicFilterBar

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| queryFieldsLimit | 头部显示的查询字段的数量，超出限制的查询字段放入弹出窗口 | 类型number默认值3 |
| autoQueryAfterReset | 重置后自动查询 | 类型boolean默认值true版本1.4.4 |
| dynamicFilterBar | 筛选条属性配置 | 类型DynamicFilterBarConfig版本1.4.5 |
| fuzzyQuery | 是否开启模糊查询 | 类型boolean默认值true版本1.4.5 |
| fuzzyQueryOnly | 是否仅使用模糊查询 | 类型boolean默认值false版本1.5.1 |
| fuzzyQueryPlaceholder | 模糊查询 placeholder | 类型string版本1.4.5 |
| fuzzyQueryProps | 模糊查询输入框属性 | 类型TextFieldProps版本1.6.6 |
| filterQueryCallback | 筛选接口查询回调 | 类型({ dataSet })=> void版本1.6.6 |
| autoQuery | 条件变更是否自动查询 | 类型boolean默认值true版本1.4.5 |
| refreshBtn | 刷新按钮 | 类型boolean默认值true版本1.5.1 |
| onQuery | 查询回调 | 类型() => void版本1.4.5 |
| onReset | 重置回调 | 类型() => void版本1.4.5 |
| onRefresh | 刷新按钮回调，返回false \| Promise.resolve(false)或Promise.reject()不会刷新查询， 其他自动查询 | 类型() => Promise<boolean>版本1.5.7 |
| onFieldEnterDown | 字段回车回调 | 类型() => void版本1.6.4 |
| showSingleLine | 筛选条是否单行显示 | 类型boolean版本1.6.5 |
| tableFilterBarButtonIcon | Table 动态筛选条按钮是否展示icon。true 展示默认icon，false不展示，对象类型可以分别设置具体icon | 类型boolean saveIconType?: string boolean; saveAsIconType?: resetIconType?: }版本1.6.6 |

#### DynamicFilterBarConfig

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| searchText | 模糊查询参数名，参数值可通过 dataSet.getState('__SEARCHTEXT__') 获取 | 类型string默认值params |
| suffixes | 过滤条后缀渲染区 | 类型React.ReactElement[]，数组元素支持 'filter' |
| prefixes | 过滤条前缀渲染区 | 类型React.ReactElement[]，数组元素支持 'filter' |
| tableFilterAdapter | 过滤条请求适配器 | 类型TransportProps |

更多属性请参考TablequeryBar属性的钩子参数。

### Table.ProfessionalBar

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| queryFieldsLimit | 头部显示的查询字段的数量，超出限制的查询字段放入弹出窗口 | 类型number默认值3 |
| autoQueryAfterReset | 重置后自动查询 | 类型boolean默认值true版本1.4.4 |
| defaultExpanded | 默认展开 | 类型boolean默认值false版本1.3.1 |
| formProps | 查询条表单属性 | 类型FormProps默认值{ labelTooltip: 'overflow', labelWidth: 80 }版本1.4.4 |
| onQuery | 查询回调 | 类型() => void |
| onReset | 重置回调 | 类型() => void |

更多属性请参考TablequeryBar属性的钩子参数。

### pagination

分页的配置项。

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| position | 指定分页显示的位置 | 类型top bottom both默认值bottom |

### dragRender

可以满足自定义更多的渲染需求，注意会覆盖默认值，建议阅读中文地址react-beautiful-dnd以及当前代码示例。
控制 renderClone 拖拽起来的时候会在 body 下面新增加一个 table 会在这个 table 注入元素比如下面的示例可以实现在类名为 c7n-pro-table-drag-container 的 table 里面渲染对应的元素，这里你可以增加样式覆盖完成你想要的拖拽样式，由于拖拽使用的 Fixed 定位所以会导致 table 长度变化，可以根据业务修改合适的 columns 的宽度来让表现更加自然。renderIcon 来渲染拖拽的自定义 Icon。
在 1.5.7 版本扩展 draggableProps.isDragDisabled 属性支持回调函数：(record?: Record) => boolean，可以更灵活地对每一行进行拖拽控制。

可以注意一下设置
新增拖拽例的key值 DRAG_KEY = 'drag-column';
防止拖拽在dom结构外报错的table 类名 c7n-pro-table-drag-container

| 属性名 | 说明 | 类型 |
| --- | --- | --- |
| droppableProps | droppableProps 参考文档 | 类型object |
| draggableProps | DraggableProps 参考文档 | 类型object |
| renderClone | 拖拽起来的时候会在 body 下面新增加一个 table 会在这个 table 注入元素 | 类型(DragTableRowProps DragTableHeaderCellProps) => ReactElement |
| renderIcon | 可以自定义图标 | 类型当为 row 时候（{record}）=> ReactElement为column 时候 （{column，dataSet, snapshot}）=> ReactElement |

### spin

spin 的配置项。

| 属性名 | 说明 | 类型 |
| --- | --- | --- |
| indicator | 加载指示符 | 类型ReactElement |
| spinning | 是否旋转 | 类型boolean |

更多案列和属性请参考Spin。

### instance methods

| 名称 | 说明 | 属性名/返回值类型/版本 |
| --- | --- | --- |
| setScrollLeft(scrollLeft) | 设置横向滚动值。 | 属性名scrollLeft- 横向滚动值版本1.5.1 |
| setScrollTop(scrollTop) | 设置纵向滚动值。 | 属性名scrollTop- 纵向滚动值版本1.5.1 |
| setColumnWidth(width, indexOrKeyOrName, saveToCustomization) | 设置列宽。 | 属性名width- 宽度indexOrKeyOrName- 索引或key或namesaveToCustomization(1.5.6) 是否保存到个性化，默认true版本1.5.2 |
| getHeaderGroups() | 获取所有头分组 | 返回值类型Group[]版本1.5.6 |
| getGroups() | 获取所有列分组 | 返回值类型Group[]版本1.5.6 |

### 分页配置

分页功能配置可以按照如下配置进行全局配置

```js
import { configure } from 'choerodon-ui';

configure({
  pagination: { pageSizeOptions: ['10', '20', '50', '100', '1000'] },
});
```

全局配置操作，建议在初始化的时候进行。更多的配置参考pagination;

### clipboard

剪贴板配置项

| 名称 | 说明 | 参数/返回值类型/版本 |
| --- | --- | --- |
| copy | 是否开启表格复制 | 参数boolean返回值类型false版本- |
| paste | 是否开启表格粘贴，开启后只有可编辑的单元格才能被粘贴数据。 | 参数boolean返回值类型false版本- |
| description | 开启表格复制或粘贴，自定义修改描述信息 | 参数string ReactNode返回值类型- |
| arrangeCalc | 开启范围计数 | 参数boolean ReactNode返回值类型false版本1.6.5 |
| hiddenTip | 关闭提示 | 参数boolean返回值类型false版本1.6.5 |

### 导出配置

可以根据需求进行全局配置，和局部配置

```js
import { configure } from 'choerodon-ui';
import { DataSet } from 'choerodon-ui/pro';

// 全局配置

const basicUrl = ``;

configure({
  transport: {
    exports: ({ dataSet, name: fieldName }) => {
      const _token = dataSet.current.get('_token');
      return {
        url: `${basicUrl}/v1/export`,
        method: 'POST',
        params: { _token, fieldName },
        transformResponse: (res) => {
          try {
            const aLink = document.createElement('a');
            const blob = new Blob([res.data], {
              type: 'application/vnd.ms-excel',
            });
            aLink.href = URL.createObjectURL(blob);
            aLink.download = fieldName;
            aLink.click();
            document.body.appendChild(aLink);
          } catch (e) {
            // do nothing, use default error deal
          }
        },
      };
    },
  },
});

// 局部使用
// eslint-disable-next-line no-unused-vars
const tableDs = new DataSet({
  primaryKey: 'userid',
  name: 'user',
  autoQuery: true,
  pageSize: 5,
  cacheSelection: true,
  transport: {
    exports: ({ dataSet }) => {
      const fileId = dataSet.name;
      return {
        url: `/_api/table/${fileId}`,
        method: 'get',
      };
    },
  },
});
```

### 新增快捷键

keyboard 控制是否开启

- Alt + n，焦点在 table 单元格内（非 querybar 区）时，新增行（代码可配置是首行还是末行新建）
- Ctrl + s，焦点在table单元格，则保存当前 table
- Ctrl + d（或 Command + d）：
- 焦点在 table 单元格，则复制上一行的单元格内容
- 焦点在 table 某行， 则复制上一行的所有单元格内容
- Delete，当前焦点元素内时，删除 1 个字符
- Alt + delete，焦点在 table 单元格内，删除当前行，弹出二次提示框
- Shift + 方向键，焦点在 table 某行，当前 table 可多选的情况，可选择多行

局部的使用 demo 方法参见Table;
