---
source: hzero-dev-skill/references/llms.txt
file: DatePicker.md
originalPath: doc\DatePicker.md
---

# DatePicker 日期选择框

输入或选择日期的控件。

## 何时使用

当用户需要输入一个日期，可以点击标准输入框，弹出日期面板进行选择。

## 代码演示

## 基本使用

日期选择器。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import {
  DatePicker,
  MonthPicker,
  DateTimePicker,
  YearPicker,
  TimePicker,
  WeekPicker,
  Row,
  Col,
} from 'choerodon-ui/pro';

function handleChange(value, oldValue) {
  console.log(
    '[datepicker]',
    value && value.format(),
    '[oldValue]',
    oldValue && oldValue.format(),
  );
}

ReactDOM.render(
  <Row gutter={10}>
    <Col style={{ marginBottom: 10 }} span={12}>
      <DatePicker placeholder="Select date" onChange={handleChange} />
    </Col>
    <Col style={{ marginBottom: 10 }} span={12}>
      <MonthPicker placeholder="Select month" onChange={handleChange} />
    </Col>
    <Col style={{ marginBottom: 10 }} span={12}>
      <YearPicker placeholder="Select year" onChange={handleChange} />
    </Col>
    <Col style={{ marginBottom: 10 }} span={12}>
```

## 受控日期控件

最简单的用法。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DatePicker } from 'choerodon-ui/pro';

class App extends React.Component {
  state = {};

  handleChange = moment => {
    console.log('[controlled]', moment && moment.format());
    this.setState({
      moment,
    });
  };

  render() {
    return (
      <DatePicker value={this.state.moment} placeholder="controlled" onChange={this.handleChange} />
    );
  }
}

ReactDOM.render(<App />, document.getElementById('container'));
```

## 数据源

绑定数据源。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, DatePicker, DateTimePicker, Row, Col } from 'choerodon-ui/pro';

function handleDataSetChange({ value, oldValue }) {
  console.log(
    '[dataset newValue]',
    value && value.format(),
    '[oldValue]',
    oldValue && oldValue.format(),
  );
}

const data = [
  {
    birth: '1984-11-22',
    creationTime: '2017-12-22 15:00:00',
  },
];

class App extends React.Component {
  ds = new DataSet({
    data,
    fields: [{ name: 'birth', type: 'date' }, { name: 'creationTime', type: 'dateTime' }],
    events: {
      update: handleDataSetChange,
    },
  });
```

## 最大最小值

指定最大最小值。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Divider } from 'choerodon-ui';
import {
  DataSet,
  DatePicker,
  MonthPicker,
  YearPicker,
  DateTimePicker,
  Row,
  Col,
} from 'choerodon-ui/pro';
import moment from 'moment';

function filterDate(currentDate, selected, mode) {
  // currentDate 配合 mode，限制只能选择每周二
  // 选择面板的mode会变化，需要根据mode变化设置是否过滤
  // currentDate 为日期时间面板中的每个时间，会循环执行 filter，selected 为选中或者当前 hover 的时间。
  if (mode !== 'date') {
    // 设置日期之外的层级都可以点击，如月、年
    return true;
  }
  const dayInWeek = currentDate.get('d');
  return dayInWeek === 2;
}

function filterTime(currentDate, selected, mode) {
  if (mode === 'time') {
    // currentDate 配合 mode
    // 限制只能选择每天的8点以后
    return currentDate.get('hour') >= 8;
  }
  return true;
}

function filterRangeDate(currentDate, selected, mode, rangeTarget, rangeValue) {
  // range模式过滤
  // 限制：开始日期小于等于结束日期，结束日期大于等于开始日期
  if (!currentDate) return true;
  const [startValue, endValue] = Array.isArray(rangeValue) ? rangeValue : [];
  if (rangeTarget === 0 && endValue) {
```

## 单元格渲染器

单元格渲染器，可以自定义单元格的内容和样式。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DatePicker } from 'choerodon-ui/pro';

function dayRenderer(props, text, currentDate) {
  const dayInWeek = currentDate.get('d');
  if (dayInWeek === 0 || dayInWeek === 1) {
    props.style = { color: 'red' };
  }
  return <td {...props} />;
}

function cellRenderer(view) {
  if (view === 'date') {
    return dayRenderer;
  }
}

ReactDOM.render(
  <DatePicker placeholder="Select date" cellRenderer={cellRenderer} />,
  document.getElementById('container')
);
```

## 多值

通过属性multiple设置为多值。

- 1984-11-22
- 2019-08-09

- 2025-07-25

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, DatePicker, Row, Col } from 'choerodon-ui/pro';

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

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      {
        name: 'date',
        type: 'date',
        defaultValue: '1984-11-22,2019-08-09',
        required: true,
        multiple: ',',
```

## 范围


```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import {
  DataSet,
  DatePicker,
  DateTimePicker,
  TimePicker,
  Row,
  Col,
} from 'choerodon-ui/pro';
import { Divider } from 'choerodon-ui';
import moment from 'moment';

function handleDataSetChange({ value, oldValue }) {
  console.log('[range dataset newValue]', value, '[oldValue]', oldValue);
}

function handleChange(value, oldValue) {
  console.log('[range newValue]', value, '[oldValue]', oldValue);
}

function rangeValidator(value, name) {
  console.log(`[validation ${name} value]`, value);
  return true;
}

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      {
        name: 'date',
        type: 'date',
        range: ['start', 'end'],
        defaultValue: { start: '1984-11-22', end: new Date() },
        required: true,
        validator: rangeValidator,
      },
      {
        name: 'date2',
        type: 'date',
        range: true,
        required: true,
        validator: rangeValidator,
      },
      {
```

## 时间格式

时间格式，使用 format 配置显示格式。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, TimePicker, Row, Col } from 'choerodon-ui/pro';

function handleDataSetChange({ value, oldValue }) {
  console.log('[range dataset newValue]', value, '[oldValue]', oldValue);
}

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      {
        name: 'time',
        type: 'time',
        format: 'hh:mm:ss A',
      },
      {
        name: 'time2',
        type: 'time',
        format: 'HH:mm',
      },
    ],
    events: {
      update: handleDataSetChange,
    },
  });

  render() {
```

## 时间步距

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, TimePicker } from 'choerodon-ui/pro';

function handleDataSetChange({ value, oldValue }) {
  console.log('[range dataset newValue]', value, '[oldValue]', oldValue);
}

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      {
        name: 'time',
        type: 'time',
        step: {
          minute: 15,
          second: 10,
        },
      },
    ],
    events: {
      update: handleDataSetChange,
    },
  });

  render() {
    return (
      <TimePicker
```

## 显示时区

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { configure } from 'choerodon-ui';
import { Form, TimePicker, DateTimePicker, SelectBox } from 'choerodon-ui/pro';
import moment from 'moment';

const { Option } = SelectBox;
const App = () => {
  const [value, setValue] = React.useState(() => moment());
  const [isGMT, setIsGMT] = React.useState(true);
  // const timeZone = React.useMemo(() => {}, [isGMT]);

  React.useEffect(() => {
    configure({
      formatter: {
        timeZone: isGMT
          ? ' ([GTM]+8)'
          : (moment) => (
              <span key="timeZone" style={{ color: 'gray' }}>
                {' '}
                {moment.format('Z')}
              </span>
            ),
      },
    });
  }, [isGMT]);
  return (
    <Form>
      <SelectBox value={isGMT} onChange={setIsGMT}>
        <Option value>GMT</Option>
        <Option value={false}>UTC</Option>
      </SelectBox>
      <DateTimePicker value={value} onChange={setValue} />
      <TimePicker value={value} onChange={setValue} timeZone="ZZ" />
    </Form>
  );
};
```

## 确定按钮

配置日期时间组件确定按钮。

#### 默认无确定按钮：

#### 配置确定按钮：

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { ConfigProvider, configure } from 'choerodon-ui';
import { DataSet, DatePicker, Row, Col } from 'choerodon-ui/pro';

// 使用 configure 全局配置或者 ConfigProvider 局部配置开启日期时间组件的确定按钮
// configure({
//   dateTimePickerOkButton: true,
// });

function handleDataSetChange({ value, oldValue }) {
  console.log(
    '[dataset newValue]',
    value && value.format(),
    '[oldValue]',
    oldValue && oldValue.format(),
  );
}

class App extends React.Component {
  ds = new DataSet({
    fields: [
      { name: 'birth', type: 'dateTime' },
      { name: 'creationTime', type: 'dateTime' },
    ],
    events: {
      update: handleDataSetChange,
    },
  });
```

## API

### DatePicker

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| mode | 显示模式,可选值: date \| dateTime \| time \| year \| month \| week | 类型string默认值date |
| min | 最小日期 | 类型MomentInput |
| max | 最大日期 | 类型MomentInput |
| format | 日期格式，如 YYYY-MM-DD HH:mm:ss | 类型string |
| timeZone | 时区显示 | 类型string (moment) => string版本1.4.2 |
| step | 时间步距 | 类型{ hour: number, minute: second: number |
| filter | 日期过滤, 选择面板的 mode 会变化, 需要根据 mode 变化设置是否过滤。currentDate 为日期时间面板中的每个时间，会循环执行 filter，selected 为选中或者当前 hover 的时间。当在 range 模式中时（1.6.3 支持），rangeTarget 为 0 代表在 start，1 代表在 end，rangeValue 为值数组 | 类型(currentDate, selected, mode, rangeTarget, rangeValue) => boolean |
| cellRenderer | 单元格渲染, view 可选值：date \| dateTime \| time \| week \| month \| year \| decade | 类型(view) => (props, text, currentDate, selected) ReactNode |
| renderExtraFooter | 在面板中添加额外的页脚 | 类型() => React.ReactNode |
| extraFooterPlacement | 额外的页脚的位置 可选值: top bottom | 类型string默认值bottom |
| editorInPopup | 编辑器在下拉框中 | 类型boolean版本1.4.5 |
| defaultTime | 设置用户选择日期时默认的时分秒，仅应用于 dateTime mode，DateTimePicker 组件 | 类型moment [moment, moment]版本1.4.5 |
| useInvalidDate | 允许使用非法日期, 但校验依旧无法通过 | 类型boolean默认值true版本1.5.4 |
| comboRangeMode | 设置在range模式时，选择弹窗是否组合显示（time和dateTime模式不支持） | 类型boolean版本1.6.5 |
| inputReadOnly | 设置输入框为只读（避免在移动设备上打开虚拟键盘） | 类型boolean默认值false版本1.6.6 |

更多属性请参考TriggerField。
