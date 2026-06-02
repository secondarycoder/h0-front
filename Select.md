---
source: hzero-dev-skill/references/llms.txt
file: Select.md
originalPath: doc\Select.md
---

# Select 下拉选择框

下拉选择器表单控件。

## 何时使用

- 弹出一个下拉菜单给用户选择操作，用于代替原生的选择器，或者需要一个更优雅的多选器时。
- 当选项少时（少于 5 项），建议直接将选项平铺，使用SelectBox是更好的选择。

数据源使用相关教程：Select

## 代码演示

## 基本使用

下拉选择器。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Select, Button, Row, Col } from 'choerodon-ui/pro';

function handleChange(value, oldValue) {
  console.log('[basic new]', value, '[basic old]', oldValue);
}

const { Option } = Select;

class App extends React.Component {
  state = {
    visible: true,
  };

  handleClick = () => this.setState({ visible: !this.state.visible });

  render() {
    const { visible } = this.state;
    return (
      <Row gutter={10}>
        <Col span={8}>
          <Select
            defaultActiveFirstOption={false}
            placeholder="请选择"
            onChange={handleChange}
            optionTooltip={visible ? 'overflow' : 'always'}
          >
            <Option value="jack">Jack</Option>
```

## 受控下拉选择器

受控下拉选择器。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Select } from 'choerodon-ui/pro';

const { Option } = Select;

class App extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      value: 'wu',
    };
  }

  handleChange = (value, oldValue) => {
    console.log('[constrolled]', 'value', value, 'oldValue', oldValue);
    this.setState({
      value,
    });
  }

  render() {
    return (
      <Select name="last-name" placeholder="请选择" value={this.state.value} onChange={this.handleChange}>
        <Option value="jack">Jack</Option>
        <Option value="lucy">Lucy</Option>
        <Option value="wu">Wu</Option>
      </Select>
    );
```

## 值列表代码

值列表代码。

绑定数据源，字段配置 lookupCode：

多选 tag 相关配置，支持更多展示:

- 青浦...
- 徐汇...
- +1...

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Select, Output, Button, Row, Col } from 'choerodon-ui/pro';
import { Divider } from 'choerodon-ui';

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
        name: 'lov2',
        type: 'string',
```

## 绑定数据源

下拉选择器。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Select } from 'choerodon-ui/pro';

function handleDataSetChange({ record, name, value, oldValue }) {
  console.log('[dataset newValue]', value, '[oldValue]', oldValue, `[record.get('${name}')]`, record.get(name));
}

const { Option } = Select;

const data = [{
  user: 'wu',
}];

class App extends React.Component {
  ds = new DataSet({
    data,
    fields: [
      { name: 'user', type: 'string', textField: 'text', label: '用户' },
    ],
    events: {
      update: handleDataSetChange,
    },
  });

  render() {
    return (
      <Select dataSet={this.ds} name="user">
        <Option value="jack">Jack</Option>
```

## 数据源选项

数据源选项。当有分页时，请使用 object 类型字段，并且通过接口查询出显示值绑定到该字段上， 因为选项只会加载第一页数据，导致没有匹配的显示值。

- 戴刚


```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Select, Row, Col, Button } from 'choerodon-ui/pro';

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
      read({ params: { page, pagesize } }) {
        return {
          url: `/dataset/user/page/${pagesize}/${page}`,
        };
      },
    },
    autoQuery: true,
  });

  ds = new DataSet({
    data: [{ userid: '15', name: '戴刚' }],
```

## 分组

有两种方式进行选项分组：

- 用OptGroup进行选项分组。
- 为OptionDs的Field添加group属性，属性值为从1开始的序数，用来指定分组的优先级。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Select, Row, Col } from 'choerodon-ui/pro';

const { Option, OptGroup } = Select;

const App = () => {
  const optionDs = React.useMemo(
    () =>
      new DataSet({
        queryUrl: '/common/lov/dataset/LOV_CODE',
        fields: [{ name: 'enabledFlag', type: 'string', group: true }],
        autoQuery: true,
      }),
  );
  const ds = React.useMemo(
    () =>
      new DataSet({
        fields: [
          {
            name: 'code',
            type: 'string',
            textField: 'description',
            valueField: 'code',
            label: '用户',
            options: optionDs,
          },
        ],
      }),
```

## 过滤

通过属性optionsFilter过滤选项。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Select, Button } from 'choerodon-ui/pro';

const { Option } = Select;

const data = [
  {
    'last-name': 'zhangsan',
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
    this.setState({ key: this.state.key === 'a' ? 'c' : 'a' });
  };

  optionsFilter = (record) => {
    return record.get('meaning').toLowerCase().indexOf(this.state.key) !== -1;
  };
```

## 可搜索

配置可搜索，searchMatcher 当为字符串时，作为 lookup 的参数名来重新请求值列表。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Select, Row, Col } from 'choerodon-ui/pro';
import { Divider } from 'choerodon-ui';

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

const { Option } = Select;

const data = [
  {
    'last-name': 'jack',
  },
];

function searchMatcher({ record, text }) {
  return record.get('value').indexOf(text) !== -1;
}

class App extends React.Component {
  ds = new DataSet({
    data,
    fields: [
      { name: 'last-name', type: 'string' },
      { name: 'first-name', type: 'string' },
      { name: 'sex', type: 'string', lookupCode: 'HR.EMPLOYEE_GENDER' },
    ],
    events: {
      update: handleDataSetChange,
```

## 只读

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Select, Row, Col } from 'choerodon-ui/pro';

const { Option } = Select;

const data = [
  {
    'first-name': 'zhangsan',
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
          <Select
            name="last-name"
            placeholder="请选择"
            readOnly
            defaultValue="jack"
          >
            <Option value="jack">Jack</Option>
```

## 复合下拉框

复合下拉框，支持输入新增选项。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Select, Row, Col } from 'choerodon-ui/pro';

function handleChange(value) {
  console.log('[combo]', value);
}

const { Option } = Select;

class App extends React.Component {
  state = {
    value: 'fox',
  }
  ds = new DataSet({
    autoCreate: true,
    fields: [
      { name: 'name', defaultValue: 'fox2' },
    ],
  });
  handleChange = (value) => {
    console.log('[combo]', value);
    this.setState({
      value,
    });
    this.ds.current.set('name', value);
  }
```

## 多值

通过属性multiple设置为多值。

- Wu

- Jack
- Wu
- Lucy




- Jack
- Wu


```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Select, Row, Col } from 'choerodon-ui/pro';
import { Divider } from 'choerodon-ui';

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

const { Option } = Select;

const data = [
  {
    user: ['wu'],
  },
];

class App extends React.Component {
  ds = new DataSet({
    data,
    fields: [
      {
        name: 'user',
        type: 'string',
        textField: 'text',
        label: '用户',
        multiple: true,
      },
    ],
    events: {
      update: handleDataSetChange,
```

## 选项级联

选项级联，详见级联。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Select, Row, Col } from 'choerodon-ui/pro';

function handleDataSetChange({ record, value, oldValue }) {
  console.log('[dataset]', value, '[oldValue]', oldValue, '[record.toJSONData()]', record.toJSONData());
}

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      {
        name: 'sheng',
        label: '省',
        lookupCode: 'SHENG',
        valueField: 'codeValueId',
        defaultValue: '10206',
      },
      {
        name: 'shi',
        type: 'number',
        valueField: 'codeValueId',
        label: '市',
        lookupCode: 'SHI',
        cascadeMap: { parentCodeValueId: 'sheng' },
      },
    ],
    events: {
```

## 非原始值

是否为原始值，建议以绑定的数据源 Field 的 type 来决定值类型。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Select } from 'choerodon-ui/pro';

function handleChange(value, oldValue) {
  console.log('[primitive new]', value, '[basic old]', oldValue);
}

const { Option } = Select;

ReactDOM.render(
  <Select placeholder="请选择" primitiveValue={false} onChange={handleChange}>
    <Option value="jack">Jack</Option>
    <Option value="lucy">Lucy</Option>
    <Option value="wu">Wu</Option>
  </Select>,
  document.getElementById('container')
);
```

## 自定义渲染选项

使用optionRenderer属性，自定义渲染 Option。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Select, Row, Col, Tooltip, Icon } from 'choerodon-ui/pro';
import { Divider } from 'choerodon-ui';

const App = () => {
  const optionDs = new DataSet({
    selection: 'single',
    queryUrl: '/dataset/user/queries',
    autoQuery: true,
    paging: false,
  });

  const ds = new DataSet({
    fields: [
      {
        name: 'user',
        type: 'string',
        textField: 'name',
        valueField: 'userid',
        label: '用户',
        options: optionDs,
      },
    ],
  });

  const renderer = ({ text }) => (
    <div style={{ width: '100%' }}>
      {text && <Icon type="people" />} {text}
```

## 常用项

设置常用项。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Select } from 'choerodon-ui/pro';

function handleDataSetChange({ record, name, value, oldValue }) {
  console.log('[dataset newValue]', value, '[oldValue]', oldValue, `[record.get('${name}')]`, record.get(name));
}

const { Option } = Select;

const data = [{
  user: 'wu',
}];

class App extends React.Component {
  ds = new DataSet({
    data,
    fields: [
      { name: 'user', type: 'string', textField: 'text', label: '用户' },
    ],
    events: {
      update: handleDataSetChange,
    },
  });

  render() {
    return (
      <Select maxCommonTagTextLength={5} style={{ width: 300 }} dataSet={this.ds} name="user" commonItem={['jack', 'wu', 'jack22222aaa']}>
        <Option value="jack">Jack</Option>
        <Option value="lucy">Lucy</Option>
        <Option value="jack22222aaa">Kack22222aaasss</Option>
        <Option value="wu">Wu</Option>
```

## 扩展菜单

自定义下拉扩展菜单内容。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Select, Button, TextField, Form, DataSet } from 'choerodon-ui/pro';
import { observer } from 'mobx-react-lite';

const SelectContent = ({
  children,
  dataSet,
  textField,
  valueField,
  setPopup,
}) => {
  const [value, setValue] = React.useState('');
  const handleAdd = React.useCallback(() => {
    if (value && !dataSet.find((record) => record.get(valueField) === value)) {
      dataSet.create({ [textField]: value, [valueField]: value });
    }
  }, [dataSet, textField, valueField, value]);
  const handleClose = React.useCallback(() => {
    setPopup(false);
  }, [setPopup]);
  return (
    <>
      {children}
      <div style={{ display: 'flex' }}>
        <TextField
          value={value}
          onChange={setValue}
          style={{ flex: 1 }}
          tabIndex={1}
        />
        <div>
          <Button
            onClick={handleAdd}
            tabIndex={3}
```

## API

### Select

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| combo | 复合输入值 | 类型boolean默认值false |
| searchable | 是否可搜索 | 类型boolean默认值false |
| reverse | 是否显示反选按钮 | 类型boolean默认值true版本1.0.0 |
| searchMatcher | 搜索器。当为字符串时，作为 lookup 的参数名来重新请求值列表。 | 类型string ({ record, text, textField, valueField }) => boolean默认值({ textField record.get(textField).indexOf(text) !== -1 |
| optionsFilter | 选项过滤 | 类型(record) => boolean |
| paramMatcher | 参数匹配器。当为字符串时，进行参数拼接 | 类型string默认值({ record, text, textField, valueField }) => string |
| defaultActiveFirstOption | 是否默认高亮第一个选项。 | 类型boolean默认值true版本1.5.0-beta.0 |
| checkValueOnOptionsChange | 当选项改变时，检查并清除不在选项中的值 | 类型boolean默认值true |
| dropdownMatchSelectWidth | 下拉框匹配输入框宽度 | 类型boolean默认值true |
| dropdownMenuStyle | 下拉框菜单样式名 | 类型object |
| options | 下拉框选项数据源（使用后需要自行处理参数等） | 类型DataSet |
| primitiveValue | 是否为原始值（建议以绑定的数据源 Field 的 type 来决定值类型，如 type 设为 object 相当于 primitiveValue 设为 false）true - 选项中 valueField 对应的值 false - 选项值对象 | 类型boolean |
| optionRenderer | 渲染 Option 文本的钩子 | 类型({ record, text, value }) => ReactNode |
| groupRenderer | 渲染 Group 文本的钩子 | 类型({ record, text, value }) => ReactNode版本1.6.4 |
| optionTooltip | 用tooltip显示选项内容 | 类型string默认值none always overflow版本1.4.0 |
| notFoundContent | 当下拉列表为空时显示的内容 | 类型ReactNode |
| pagingOptionContent | 渲染分页 option | 类型ReactNode |
| onOption | 设置选项属性，如 disabled |  |
| commonItem | 设置常用项 | 类型Array<string> |
| maxCommonTagPlaceholder | 设置常用项标签超出最大数量时的占位描述 | 类型ReactNode (restValues) => ReactNode |
| maxCommonTagCount | 设置常用项标签最大数量 | 类型number |
| maxCommonTagTextLength | 设置常用项标签文案最大长度 | 类型number |
| noCache | 下拉时自动重新查询，不缓存下拉数据源 | 类型boolean |
| selectAllButton | 多选模式下，是否显示全选按钮， 支持自定义按钮 | 类型boolean (ButtonProps[]) => ButtonProps[]默认值true版本1.0.0 |
| popupContent | 下拉框的自定义内容, 注意函数参数 dataSet 为下拉列表的 options | 类型ReactNode ({ dataSet, field, record, textField, valueField, content, setValue(value), setPopup(popup) }) => ReactNode版本1.4.1 |
| searchFieldInPopup | 搜索框显示在下拉框中 | 类型boolean版本1.4.4 |
| searchFieldProps | 搜索框显示在下拉框中时，可以设置输入框的属性 | 类型TextFieldProps版本1.4.4 |
| reserveParam | 多选模式下，搜索选中后是否保留参数显示 | 类型boolean默认值globalConfig.selectReserveParam版本1.5.7 |

更多属性请参考TriggerField。

### Select.OptGroup

| 属性名 | 说明 | 类型 |
| --- | --- | --- |
| label | 选项组标题 | 类型ReactNode |

### Select.Option

| 属性名 | 说明 | 类型 |
| --- | --- | --- |
| value | 选项值 | 类型any |
| disabled | 禁用 | 类型boolean |

### 多选时输入框显示过长

参考Select maxTagCount说明。
