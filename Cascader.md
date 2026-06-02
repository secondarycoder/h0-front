---
source: hzero-dev-skill/references/llms.txt
file: Cascader.md
originalPath: doc\Cascader.md
---

# Cascader 级联选择

级联选择框。

## 何时使用

- 需要从一组相关联的数据集合进行选择，例如省市区，公司层级，事物分类等。
- 从一个较大的数据集合中进行选择时，用多级分类进行分隔，方便选择。
- 比起 Select 组件，可以在同一个浮层中完成选择，有较好的体验。

注意: 组件支持多选，单选时候返回 value 为[a,b,c,d]，多选返回值为[[a,b,c,d],[a,b,c,d]]

## 代码演示

## 基础受控

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Cascader } from 'choerodon-ui/pro';

const options = [
  {
    value: 'zhejiang',
    meaning: 'Zhejiang',
    children: [
      {
        value: 'hangzhou',
        meaning: 'Hangzhou',
        children: [
          {
            value: 'xihu',
            meaning: 'West Lake',
          },
        ],
      },
    ],
  },
  {
    value: 'jiangsu',
    meaning: 'Jiangsu',
    children: [
      {
        value: 'nanjing',
        meaning: 'Nanjing',
```

## 数据源选项

数据源选项。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Cascader } from 'choerodon-ui/pro';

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
    queryUrl: '/tree-less.mock',
    autoQuery: true,
    selection: 'mutiple',
    parentField: 'parentId',
    idField: 'id',
    fields: [
      { name: 'id', type: 'string' },
      { name: 'expand', type: 'boolean' },
      { name: 'parentId', type: 'string' },
    ],
  });
```

## 多选

- 组织架构/员工管理(react)

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Cascader } from 'choerodon-ui/pro';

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
    queryUrl: '/tree-less.mock',
    autoQuery: true,
    selection: 'mutiple',
    parentField: 'parentId',
    idField: 'id',
    fields: [
      { name: 'id', type: 'string' },
      { name: 'expand', type: 'boolean' },
      { name: 'parentId', type: 'string' },
    ],
  });
```

## 鼠标移动上去触发选择

鼠标移动上去触发选择

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Cascader } from 'choerodon-ui/pro';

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
    queryUrl: '/tree-less.mock',
    autoQuery: true,
    selection: 'mutiple',
    parentField: 'parentId',
    idField: 'id',
    fields: [
      { name: 'id', type: 'string' },
      { name: 'expand', type: 'boolean' },
      { name: 'parentId', type: 'string' },
    ],
  });
```

## 选择框禁用

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Cascader } from 'choerodon-ui/pro';

const options = [
  {
    value: 'zhejiang',
    meaning: 'Zhejiang',
    children: [
      {
        value: 'hangzhou',
        meaning: 'Hangzhou',
        children: [
          {
            value: 'xihu',
            meaning: 'West Lake',
          },
        ],
      },
    ],
  },
  {
    value: 'jiangsu',
    meaning: 'Jiangsu',
    children: [
      {
        value: 'nanjing',
        meaning: 'Nanjing',
```

## 单列表模式

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Cascader } from 'choerodon-ui/pro';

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
    queryUrl: '/tree-less.mock',
    autoQuery: true,
    selection: 'mutiple',
    parentField: 'parentId',
    idField: 'id',
    fields: [
      { name: 'id', type: 'string' },
      { name: 'expand', type: 'boolean' },
      { name: 'parentId', type: 'string' },
    ],
  });
```

## 可搜索

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Cascader } from 'choerodon-ui/pro';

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
    queryUrl: '/tree-less.mock',
    autoQuery: true,
    selection: 'mutiple',
    parentField: 'parentId',
    idField: 'id',
    fields: [
      { name: 'id', type: 'string' },
      { name: 'expand', type: 'boolean' },
      { name: 'parentId', type: 'string' },
    ],
  });
```

## 所选既所得

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Cascader } from 'choerodon-ui/pro';

class App extends React.Component {
  optionDs = new DataSet({
    queryUrl: '/tree-less.mock',
    autoQuery: true,
    selection: 'mutiple',
    parentField: 'parentId',
    idField: 'id',
    fields: [
      { name: 'id', type: 'string' },
      { name: 'expand', type: 'boolean' },
      { name: 'parentId', type: 'string' },
    ],
  });

  ds = new DataSet({
    autoCreate: true,
    fields: [
      {
        name: 'id',
        type: 'string',
        textField: 'text',
        defaultValue: ['2', '7'],
        valueField: 'id',
        label: '部门',
```

## 选项异步加载

选项异步加载。当是异步或者有分页时，请使用object类型字段，并且通过接口查询出显示值绑定到该字段上， 因为选项只会加载部分数据，导致没有匹配的显示值。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Cascader, Row, Col } from 'choerodon-ui/pro';
import axios from 'axios';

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

// 这里面可以控制node结点的判断来实现是否展示为叶结点
function nodeCover({ record }) {
  const nodeProps = {
    title: record.get('text'),
  };
  if (record.get('text') === '岗位管理') {
    nodeProps.isLeaf = true;
  } else {
    nodeProps.isLeaf = false;
  }
  return nodeProps;
}
```

## 相同业务值

相同业务值。备注: DataSet 的 valueField 相当于 id ，它的值必须不同。但可以设置其他字段存储业务 value。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Cascader, DataSet } from 'choerodon-ui/pro';

class App extends React.Component {
  data = [
    {
      value: 'zhejiang',
      eventKey: 'zhejiang',
      meaning: 'Zhejiang',
    },
    {
      value: 'hangzhou',
      eventKey: 'hangzhou',
      meaning: 'Hangzhou',
      parentValue: 'zhejiang',
    },
    {
      value: 'xihu',
      eventKey: 'xihu',
      meaning: 'West Lake',
      parentValue: 'hangzhou',
    },
    {
      value: 'jiangsu',
      eventKey: 'jiangsu',
      meaning: 'Jiangsu',
    },
```

## optionRenderer 输入属性

使用optionRenderer属性。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Cascader, Tooltip, Icon } from 'choerodon-ui/pro';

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
    queryUrl: '/tree-less.mock',
    autoQuery: true,
    selection: 'mutiple',
    parentField: 'parentId',
    idField: 'id',
    fields: [
      { name: 'id', type: 'string' },
      { name: 'expand', type: 'boolean' },
      { name: 'parentId', type: 'string' },
    ],
  });
```

## 弹出位置

可以设置弹出位置: bottomLeft | bottomRight | topLeft | topRight

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Cascader } from 'choerodon-ui/pro';

const options = [
  {
    value: 'zhejiang',
    meaning: 'Zhejiang',
    children: [
      {
        value: 'hangzhou',
        meaning: 'Hangzhou',
        children: [
          {
            value: 'xihu',
            meaning: 'West Lake',
          },
        ],
      },
    ],
  },
  {
    value: 'jiangsu',
    meaning: 'Jiangsu',
    children: [
      {
        value: 'nanjing',
        meaning: 'Nanjing',
```

## API

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| expandTrigger | 次级菜单的展开方式，可选： click \| hover | 类型string默认值click |
| dropdownMatchSelectWidth | 下拉单个 框匹配输入框宽度 | 类型boolean默认值true |
| dropdownMenuStyle | 下拉框菜单样式名 | 类型object |
| options | 下拉框选项数据源 | 类型DataSet Array:[{meaning:'',value:''}] |
| primitiveValue | 是否为原始值（建议以绑定的数据源 Field 的 type 来决定值类型，如 type 设为 object 相当于 primitiveValue 设为 false）true - 选项中 valueField 对应的值 false - 选项值对象 | 类型boolean |
| notFoundContent | 当下拉列表为空时显示的内容 | 类型ReactNode |
| pagingOptionContent | 渲染分页 option | 类型ReactNode版本1.4.4 |
| onOption | 设置选项属性，如 disabled | 类型({ dataSet, record })) => object ({ options, item |
| menuMode | 单弹框属性 | 类型single multiple |
| onChoose | 选择一个值的时候触发 | 类型(value,record) => void |
| onUnChoose | 取消选中一个值的时候触发多选时候生效 | 类型(value,record) => void |
| changeOnSelect | 所选既所得 | 类型boolean |
| searchable | 是否可搜索 | 类型boolean默认值false版本1.3.0 |
| searchMatcher | 搜索器。当为字符串时，作为 lookup 的参数名来重新请求值列表。 | 类型string ({ record, text, textField, valueField }) => boolean默认值({ textField record.get(textField) && record.get(textField).indexOf(text) !== -1版本1.3.0 |
| loadData | 用于动态加载选项，无法与 showSearch 一起使用 | 类型(selectedOptions) => void版本1.4.4 |
| async | 用于数据源异步加载选项，无法与 showSearch 一起使用 | 类型boolean版本1.4.4 |
| optionRenderer(1.5.6) | 渲染 Option 本文的钩子。isFilterSearch 代表是否搜索过滤中 | 类型({ text, value, record, dataSet, isFilterSearch }) => ReactNode |

menuMode为single，其中可以添加的配置：

| 属性名 | 说明 | 类型 |
| --- | --- | --- |
| singleMenuStyle | 由于渲染在body下可以方便按照业务配置弹出框的大小 | 类型CSSProperties |
| singleMenuItemStyle | 由于渲染在body下可以方便按照业务配置超出大小样式和最小宽度等 | 类型CSSProperties |
| singlePleaseRender | 设置需要的提示配置 | 类型({key,className,text}) => ReactElement |
| singleMenuItemRender | 头部可以渲染出想要的tab样子 | 类型(title:string) => ReactElement |

无法配置的参数expandIcon，

注意，如果需要获得中国省市区数据，可以参考china-division。

更多属性请参考TriggerField。
