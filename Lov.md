---
source: hzero-dev-skill/references/llms.txt
file: Lov.md
originalPath: doc\Lov.md
---

# Lov 弹出选择输入框

大数据值集取值表单控件，弹出选择输入框。

## 何时使用

当用户需要从大数据列表中取值。

需结合后端值集接口，配置对应字段属性。Lov 相关教程，优先级高于视图配置的属性开发者慎重修改，避免配置修改造成不一致。

## 代码演示

## 数据源

绑定数据源。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Lov, Row, Col } from 'choerodon-ui/pro';
import { Divider } from 'choerodon-ui';

function handleDataSetChange({ record, name, value, oldValue }) {
  console.log(
    '[dataset]',
    value,
    '[oldValue]',
    oldValue,
    `[record.get('${name}')]`,
    record.get(name),
  );
}

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      {
        name: 'code',
        textField: 'code',
        type: 'object',
        lovCode: 'LOV_CODE',
        lovPara: { code: '111' },
        required: true,
      },
      {
```

## 多值

通过属性multiple设置为多值。

- 性别
- 员工状态
- Choerodon UI

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { configure } from 'choerodon-ui';
import { DataSet, Lov, message } from 'choerodon-ui/pro';

configure({
  lovQueryCachedSelected() {
    return Promise.resolve([{ code: 'c7n', description: 'Choerodon UI' }]);
  },
});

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

class App extends React.Component {
  ds = new DataSet({
    primaryKey: 'code',
    data: [
      {
        code_code: 'HR.EMPLOYEE_GENDER, HR.EMPLOYEE_STATUS, c7n',
```

## LOV级联

LOV 级联。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Lov, Select, Row, Col } from 'choerodon-ui/pro';

function handleDataSetChange({ record, value, oldValue }) {
  console.log(
    '[dataset newValue]',
    value,
    '[oldValue]',
    oldValue,
    '[record.toJSONData()]',
    record.toJSONData(),
  );
}

class App extends React.Component {
  ds = new DataSet({
    fields: [
      {
        name: 'mySex',
        type: 'string',
        label: '性别',
        lookupCode: 'HR.EMPLOYEE_GENDER',
      },
      {
        name: 'code',
        type: 'object',
        label: 'LOV',
```

## 按钮模式

按钮模式，可单独展示数据或按钮内展示。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Lov, Output, Row, Col } from 'choerodon-ui/pro';

function handleDataSetChange({ record, name, value, oldValue }) {
  console.log(
    '[dataset]',
    value,
    '[oldValue]',
    oldValue,
    `[record.get('${name}')]`,
    record.get(name),
  );
}

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      {
        name: 'code',
        type: 'object',
        lovCode: 'LOV_CODE',
        lovPara: { code: '111' },
        required: true,
      },
      {
        name: 'code_string',
        type: 'object',
        lovCode: 'LOV_CODE',
        required: true,
      },
```

## 失焦触发搜索

搜索触发变更的动作，默认 input 触发，支持 blur。


```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Lov } from 'choerodon-ui/pro';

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

class App extends React.Component {
  ds = new DataSet({
    primaryKey: 'code',
    autoCreate: true,
    fields: [
      {
        name: 'code',
        type: 'object',
        lovCode: 'LOV_MOCK_CODE',
        multiple: true,
        required: true,
      },
    ],
    cacheSelection: true,
    selection: 'multiple',
    events: {
      update: handleDataSetChange,
```

## 树形数据

树形数据, LovConfig 配置中需要有 treeFlag、parentIdField、idField， 如果配置无法辨别是否是树形， 可以给 tableProps 加上 mode: 'tree'，以及 dataSetProps 加上 parentField 和 idField。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Form, Lov, SelectBox } from 'choerodon-ui/pro';

const { Option } = SelectBox;

class App extends React.Component {
  state = {
    showCheckedStrategy: 'SHOW_ALL',
  };

  ds = new DataSet({
    autoCreate: true,
    fields: [
      {
        name: 'code',
        type: 'object',
        lovCode: 'LOV_TREE_CODE',
      },
      { name: 'code_code', type: 'string', bind: 'code.code' },
      { name: 'code_description', type: 'string', bind: 'code.description' },
    ],
  });

  ds2 = new DataSet({
    autoCreate: true,
    fields: [
      {
        name: 'code',
        type: 'object',
        lovCode: 'LOV_TREE_CODE',
        multiple: true,
```

## Lov配置覆盖

Lov 组件内关联的内置 DataSet 配置可通过 optionsProps 进行覆盖。可实现监听值集数据源事件、阻止查询、修改配置等功能。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Lov, Row, Col } from 'choerodon-ui/pro';
import { Divider } from 'choerodon-ui';

function handleDataSetChange({ record, name, value, oldValue }) {
  console.log(
    '[dataset]',
    value,
    '[oldValue]',
    oldValue,
    `[record.get('${name}')]`,
    record.get(name),
  );
}

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      {
        name: 'code',
        type: 'object',
        lovCode: 'LOV_CODE',
        optionsProps: (dsProps) => {
          console.log(dsProps);
          return {
            ...dsProps,
            // 修改值集配置，取消分页
```

## 其他模式

其他展示模式，popup & drawer

- Choerodon UI



```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Row, Col, Lov, Tree } from 'choerodon-ui/pro';

function nodeRenderer({ record }) {
  return record.get('text');
}

const App = () => {
  const ds = React.useMemo(
    () =>
      new DataSet({
        autoCreate: true,
        fields: [
          {
            name: 'popup_code',
            textField: 'code',
            type: 'object',
            lovCode: 'LOV_CODE',
            required: true,
          },
          {
            name: 'popup_code_string',
            type: 'object',
            lovCode: 'LOV_CODE',
            multiple: true,
            defaultValue: [{ description: 'Choerodon UI', code: 'c7n' }],
          },
          {
            name: 'drawer_code',
            textField: 'code',
            type: 'object',
            lovCode: 'LOV_CODE',
            multiple: true,
            required: true,
          },
          {
```

## 查看详情

只读支持查看详情，不分页查询。需要后端支持。

- 性别
- 员工状态

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Lov, message } from 'choerodon-ui/pro';

class App extends React.Component {
  ds = new DataSet({
    primaryKey: 'code',
    data: [
      // { 'code_code': 'HR.EMPLOYEE_GENDER, HR.EMPLOYEE_STATUS, SYS.USER_STATUS11' , 'code_description': '性别,员工状态,SYS.USER_STATUS11' },
      {
        code_code: 'HR.EMPLOYEE_GENDER,HR.EMPLOYEE_STATUS',
        code_description: '性别,员工状态',
      },
    ],
    fields: [
      {
        name: 'code',
        type: 'object',
        lovCode: 'LOV_CODE',
        multiple: true,
        lovQueryAxiosConfig: (code, lovConfig, props, lovQueryUrl) => {
          console.log('lovQueryAxiosConfig', props);
          const { params, lovQueryDetail } = props || {};
          let defaultUrl = `/common/lov/dataset/${code}${
            code === 'LOV_CODE' && params
              ? `/${params.pagesize}/${params.page}`
              : ''
          }`;
          defaultUrl = lovQueryDetail
```

## API

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| modalProps | 弹窗属性，详见ModalProps，优先级高于视图配置 | 类型object |
| tableProps | 表格属性，详见TableProps，优先级高于视图配置（modal 参数仅在模态框模式下存在） | 类型object (lovTablePropsConfig, modal) => object |
| noCache | 弹窗时自动重新查询 | 类型string\| boolean默认值false |
| mode | 显示模式，可选值: default \| button | 类型string默认值default |
| searchMatcher | 搜索器。当为字符串时，作为 lookup 的参数名来重新请求值列表。 | 类型string ({ record, text, textField, valueField }) => boolean默认值({ textField record.get(textField).indexOf(text) !== -1 |
| paramMatcher | 参数匹配器。当为字符串时，进行参数拼接。 | 类型string ({ record, text, textField, valueField }) => string |
| searchAction | 搜索触发变更的动作, 可选值：blur \| input， | 类型string默认值input |
| fetchSingle | searchAction 为 blur 时生效，获取记录有重复时弹出选择窗口 | 类型boolean默认值false版本1.1.1 |
| autoSelectSingle | 点击查询仅存在一条数据时自动选中 | 类型boolean默认值false版本1.3.2 |
| showCheckedStrategy | 定义选中项回填的方式。SHOWCHILD: 只显示子节点. SHOWPARENT: 只显示父节点(当父节点下所有子节点都选中时). 默认显示所有选中节点(包括父节点). | 类型string默认值SHOW_ALL版本1.4.2 |
| onBeforeSelect | 确认勾选前回调，返回 false 弹窗不关闭。支持返回一个 Promise 对象(1.5.6)，Promise 对象 resolve(false) 或 reject 时弹窗不关闭。 | 类型(records: Record Record[]) => boolean undefined版本1.4.4 |
| onSearchMatcherChange | viewMode 为 popup 时，查询条选项值变更事件 | 类型(searchMatcher?:string) => void undefined版本1.5.0-beta.0 |
| viewRenderer | 自定义弹窗视图渲染器 | 类型({ dataSet, lovConfig, textField, valueField, multiple, modal}) => ReactNode版本1.5.0 |
| viewMode | 弹窗视图渲染模式，可选值：modal \| drawer \| popup | 类型string默认值modal |
| nodeRenderer | 树形展示节点渲染器 | 类型(record: Record) => ReactNode版本1.5.0 |
| showSelectedInView | 多选时，viewMode 为 modal 或 drawer，在对话框中显示已选记录(TableProps 的 showSelectionTips会被设置为 false) | 类型boolean版本1.5.0 |
| selectionProps | 显示已选记录时的参数，详情见selectionProps | 类型object版本1.5.1 |
| popupSearchMode | viewMode 为 popup 时，查询条件显示位置 | 类型PopupSearchMode: 'single', 'multiple'默认值multiple版本1.5.7 |
| showDetailWhenReadonly | 组件为 readOnly 或 disabled 时，可点击后缀查看选中项详情(需值集支持详情查询) | 类型boolean版本1.6.6 |

### selectionProps

1.5.1 版本新增属性。

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| nodeRenderer | 节点渲染器 | 类型(record: Record) => ReactNode |
| placeholder | 已选记录为空时的默认文案 | 类型string ReactNode |

更多属性请参考Select,TextField,Button。

## Q & A

### Lov多选时输入框显示过长

参考Select maxTagCount说明，Lov 相同。

### 如何配置一个树形 Lov

参考Lov 树形教程示例。

### Lov 搜索下拉弹出规则

参考Lov 搜索下拉菜单弹出规则。
