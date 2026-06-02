---
source: hzero-dev-skill/references/llms.txt
file: Calendar.md
originalPath: doc\Calendar.md
---

# Calendar 日历

按照日历形式展示数据的容器。

## 何时使用

当数据是日期或按照日期划分时，例如日程、课表、价格日历等，农历等。目前支持年/月切换。

## 代码演示

## 基本

一个通用的日历面板，支持年/月切换。

| 一 | 二 | 三 | 四 | 五 | 六 | 日 |
| --- | --- | --- | --- | --- | --- | --- |
| 30 | 01 | 02 | 03 | 04 | 05 | 06 |
| 07 | 08 | 09 | 10 | 11 | 12 | 13 |
| 14 | 15 | 16 | 17 | 18 | 19 | 20 |
| 21 | 22 | 23 | 24 | 25 | 26 | 27 |
| 28 | 29 | 30 | 31 | 01 | 02 | 03 |
| 04 | 05 | 06 | 07 | 08 | 09 | 10 |

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Calendar } from 'choerodon-ui';

function onPanelChange(value, mode) {
  console.log(value, mode);
}

ReactDOM.render(
  <Calendar onPanelChange={onPanelChange} />,
  document.getElementById('container'));
```

## 通知事项日历

一个复杂的应用示例，用dateCellRender和monthCellRender函数来自定义需要渲染的数据。

| 一 | 二 | 三 | 四 | 五 | 六 | 日 |
| --- | --- | --- | --- | --- | --- | --- |
| 30 | 01 | 02 | 03 | 04 | 05 | 06 |
| 07 | This is warning event. | 09 | This is warning event. | 11 | 12 | 13 |
| 14 | This is very long usual event。。.... | 16 | 17 | 18 | 19 | 20 |
| 21 | 22 | 23 | 24 | 25 | 26 | 27 |
| 28 | 29 | 30 | 31 | 01 | 02 | 03 |
| 04 | 05 | 06 | 07 | This is warning event. | 09 | This is warning event. |

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Calendar, Badge } from 'choerodon-ui';

function getListData(value) {
  let listData;
  switch (value.date()) {
    case 8:
      listData = [
        { type: 'warning', content: 'This is warning event.' },
        { type: 'success', content: 'This is usual event.' },
      ];
      break;
    case 10:
      listData = [
        { type: 'warning', content: 'This is warning event.' },
        { type: 'success', content: 'This is usual event.' },
        { type: 'error', content: 'This is error event.' },
      ];
      break;
    case 15:
      listData = [
        { type: 'warning', content: 'This is warning event' },
        { type: 'success', content: 'This is very long usual event。。....' },
        { type: 'error', content: 'This is error event 1.' },
        { type: 'error', content: 'This is error event 2.' },
        { type: 'error', content: 'This is error event 3.' },
        { type: 'error', content: 'This is error event 4.' },
      ];
      break;
    default:
  }
  return listData || [];
}

function dateCellRender(value) {
  const listData = getListData(value);
  return (
    <ul style={{ margin: 0, padding: 0 }}>
      {listData.map((item) => (
        <li key={item.content}>
          <Badge status={item.type} text={item.content} />
        </li>
      ))}
    </ul>
  );
}

function getMonthData(value) {
  if (value.month() === 8) {
    return 1394;
  }
}

function monthCellRender(value) {
  const num = getMonthData(value);
  return num ? (
    <div className="notes-month">
      <section>{num}</section>
      <span>Backlog number</span>
    </div>
  ) : null;
}

ReactDOM.render(
```

## 卡片模式

用于嵌套在空间有限的容器中。

| 一 | 二 | 三 | 四 | 五 | 六 | 日 |
| --- | --- | --- | --- | --- | --- | --- |
| 30 | 01 | 02 | 03 | 04 | 05 | 06 |
| 07 | 08 | 09 | 10 | 11 | 12 | 13 |
| 14 | 15 | 16 | 17 | 18 | 19 | 20 |
| 21 | 22 | 23 | 24 | 25 | 26 | 27 |
| 28 | 29 | 30 | 31 | 01 | 02 | 03 |
| 04 | 05 | 06 | 07 | 08 | 09 | 10 |

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Calendar } from 'choerodon-ui';

function onPanelChange(value, mode) {
  console.log(value, mode);
}

ReactDOM.render(
  <div style={{ width: 300, border: '1px solid #d9d9d9', borderRadius: 4 }}>
    <Calendar fullscreen={false} onPanelChange={onPanelChange} />
  </div>,
  document.getElementById('container'));
```

## 选择功能

一个通用的日历面板，支持年/月切换。

| 一 | 二 | 三 | 四 | 五 | 六 | 日 |
| --- | --- | --- | --- | --- | --- | --- |
| 26 | 27 | 28 | 29 | 30 | 31 | 01 |
| 02 | 03 | 04 | 05 | 06 | 07 | 08 |
| 09 | 10 | 11 | 12 | 13 | 14 | 15 |
| 16 | 17 | 18 | 19 | 20 | 21 | 22 |
| 23 | 24 | 25 | 26 | 27 | 28 | 29 |
| 30 | 31 | 01 | 02 | 03 | 04 | 05 |

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Calendar, Alert } from 'choerodon-ui';
import moment from 'moment';

class App extends React.Component {
  state = {
    value: moment('2017-01-25'),
    selectedValue: moment('2017-01-25'),
  }

  onSelect = (value) => {
    this.setState({
      value,
      selectedValue: value,
    });
  }

  onPanelChange = (value) => {
    this.setState({ value });
  }

  render() {
    const { value, selectedValue } = this.state;
    return (
      <div>
        <Alert message={`You selected date: ${selectedValue && selectedValue.format('YYYY-MM-DD')}`} />
        <Calendar value={value} onSelect={this.onSelect} onPanelChange={this.onPanelChange} />
      </div>
    );
  }
}

ReactDOM.render(<App />, document.getElementById('container'));
```

## 自定义头部

可自定义日历头部组件。

## Custom header

| 一 | 二 | 三 | 四 | 五 | 六 | 日 |
| --- | --- | --- | --- | --- | --- | --- |
| 30 | 01 | 02 | 03 | 04 | 05 | 06 |
| 07 | 08 | 09 | 10 | 11 | 12 | 13 |
| 14 | 15 | 16 | 17 | 18 | 19 | 20 |
| 21 | 22 | 23 | 24 | 25 | 26 | 27 |
| 28 | 29 | 30 | 31 | 01 | 02 | 03 |
| 04 | 05 | 06 | 07 | 08 | 09 | 10 |

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Calendar, Col, Radio, Row, Select } from 'choerodon-ui';

class App extends React.Component {
  onPanelChange = (value, mode) => {
    console.log(value.format('YYYY-MM-DD'), mode);
  };

  render() {
    return (
      <div style={{ width: 300, border: '1px solid #f0f0f0', borderRadius: 2 }}>
        <Calendar
          fullscreen={false}
          headerRender={({ value, type, onChange, onTypeChange }) => {
            const start = 0;
            const end = 12;
            const monthOptions = [];

            let current = value.clone();
            const localeData = value.localeData();
            const months = [];
            for (let i = 0; i < 12; i += 1) {
              current = current.month(i);
              months.push(localeData.monthsShort(current));
            }

            for (let i = start; i < end; i += 1) {
              monthOptions.push(
                <Select.Option key={i} value={i} className="month-item">
                  {months[i]}
                </Select.Option>,
              );
            }

            const year = value.year();
            const month = value.month();
            const options = [];
            for (let i = year - 10; i < year + 10; i += 1) {
              options.push(
                <Select.Option key={i} value={i} className="year-item">
                  {i}
```

## API

注意：Calendar 部分 locale 是从 value 中读取，所以请先正确设置 moment 的 locale。

```jsx
// 默认语言为 en-US，所以如果需要使用其他语言，推荐在入口文件全局设置 locale
// import moment from 'moment';
// import 'moment/locale/zh-cn';
// moment.locale('zh-cn');

<Calendar
  dateCellRender={dateCellRender}
  monthCellRender={monthCellRender}
  onPanelChange={onPanelChange}
  onSelect={onSelect}
/>
```

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| dateCellRender | 自定义渲染日期单元格，返回内容会被追加到单元格 | 类型function(date: moment): ReactNode默认值无 |
| dateFullCellRender | 自定义渲染日期单元格，返回内容覆盖单元格 | 类型function(date: moment): ReactNode默认值无 |
| defaultValue | 默认展示的日期 | 类型moment默认值默认日期 |
| disabledDate | 不可选择的日期 | 类型(currentDate: moment) => boolean默认值无 |
| fullscreen | 是否全屏显示 | 类型boolean默认值true |
| locale | 国际化配置 | 类型object默认值默认配置 |
| mode | 初始模式，month/year | 类型string默认值month |
| monthCellRender | 自定义渲染月单元格，返回内容会被追加到单元格 | 类型function(date: moment): ReactNode默认值无 |
| monthFullCellRender | 自定义渲染月单元格，返回内容覆盖单元格 | 类型function(date: moment): ReactNode默认值无 |
| validRange | 设置可以显示的日期 | 类型[moment,moment]默认值无 |
| value | 展示日期 | 类型moment默认值当前日期 |
| headerRender | 自定义头部内容 | 类型function(object:{value: moment, type: string, onChange: f(), onTypeChange: f()})默认值无版本1.6.0 |
| onPanelChange | 日期面板变化回调 | 类型function(date: moment, mode: string)默认值无 |
| onSelect | 点击选择日期回调 | 类型function(date: moment）默认值无 |
