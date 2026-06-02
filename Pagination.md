---
source: hzero-dev-skill/references/llms.txt
file: Pagination.md
originalPath: doc\Pagination.md
---

# Pagination 分页

采用分页的形式分隔长列表，每次只加载一个页面。

## 何时使用

- 当加载/渲染所有数据将花费很多时间时；
- 可切换页码浏览数据。

## 代码演示

## 基本使用

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import {
  Form,
  Switch,
  DataSet,
  Pagination,
  NumberField,
} from 'choerodon-ui/pro';
import { observer } from 'mobx-react';

function handleChange(page, pageSize) {
  console.log('[pagination]', page, pageSize);
}

@observer
class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      {
        name: 'showSizeChanger',
        type: 'boolean',
        label: 'showSizeChanger',
        defaultValue: true,
      },
      {
        name: 'showTotal',
        type: 'boolean',
        label: 'showTotal',
        defaultValue: true,
      },
      {
```

## 总数

通过设置 showTotal 展示总共有多少数据

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Form, Switch, DataSet, Pagination, NumberField, Button } from 'choerodon-ui/pro';
import { observer } from 'mobx-react';

function handleChange(page, pageSize) {
  console.log('[pagination]', page, pageSize);
}

class App extends React.Component {

  render() {
    return (
      <div>
        <Pagination
          showTotal={(total, range) => `${range[0]}-${range[1]} of ${total} 页`}
          total={90}
          onChange={handleChange}
        />
        <br />
        <Pagination
          total={95}
          showTotal={(total, range) => `${range[0]}-${range[1]} of ${total} items`}
        />
      </div>
    );
  }
}

ReactDOM.render(<App />, document.getElementById('container'));
```

## 受控

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Pagination } from 'choerodon-ui/pro';

class App extends React.Component {
  state = {
    page: 2,
    pageSize: 20,
    total: 100,
  };

  handleChange = (page, pageSize) => {
    const { total } = this.state;
    if (page * pageSize > total) {
      page = 1;
    }
    console.log('[page]', page, '[pageSize]', pageSize);
    this.setState({
      page,
      pageSize,
    });
  };

  render() {
    const { page, pageSize, total } = this.state;
    return (
      <Pagination
        total={total}
```

## 跳转

快速跳转到某一页。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Pagination, Form, Switch } from 'choerodon-ui/pro';
import { observer } from 'mobx-react-lite';

function handleChange(page, pageSize) {
  console.log('[pagination]', page, pageSize);
}

const App = observer(() => {
  const ds = React.useMemo(
    () =>
      new DataSet({
        autoCreate: true,
        fields: [
          {
            name: 'goButton',
            type: 'boolean',
            label: 'goButton',
            defaultValue: false,
          },
        ],
      }),
    [],
  );
  return (
    <div>
      <Form columns={4} dataSet={ds} labelWidth={150}>
```

## 数据源

绑定数据源。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Pagination } from 'choerodon-ui/pro';

class App extends React.Component {
  ds = new DataSet({
    autoQuery: true,
    name: 'user',
    pageSize: 20,
  });

  render() {
    return <Pagination dataSet={this.ds} />;
  }
}

ReactDOM.render(
  <App />,
  document.getElementById('container')
);
```

## Hzero定制

Hzero 定制。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Form, Switch, DataSet, Pagination, Icon } from 'choerodon-ui/pro';

function pagerRenderer(page, type) {
  switch (type) {
    case 'first':
      return <Icon type="fast_rewind" />;
    case 'last':
      return <Icon type="fast_forward" />;
    case 'prev':
      return <Icon type="navigate_before" />;
    case 'next':
      return <Icon type="navigate_next" />;
    case 'jump-prev':
    case 'jump-next':
      return '•••';
    default:
      return page;
  }
}

function sizeChangerRenderer({ text }) {
  return `${text} 条/页`;
}

ReactDOM.render(
  <Pagination
```

## API

### Pagination

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| total | 总数 | 类型number |
| page | 当前页 | 类型number |
| pageSize | 分页数 | 类型number |
| maxPageSize | 最大可输入分页数 | 类型number默认值100版本1.3.1 |
| pageSizeEditable | 可输入分页数 | 类型boolean默认值false版本1.3.1 |
| onChange | 页码改变的回调，参数是改变后的页码及每页条数 | 类型(page, pageSize) => void |
| pageSizeOptions | 指定每页可以显示多少条 | 类型string[]默认值['10', '20', '50', '100'] |
| showQuickJumper | 是否显示快速跳转至某页 | 类型boolean goButton: ReactNode }默认值false |
| quickJumperPosition | 快速跳转至某页的位置，可选值: left \| right | 类型string默认值right版本1.4.5 |
| hideOnSinglePage | 只有一页时是否隐藏分页器 | 类型boolean默认值false |
| showSizeChanger | 是否显示分页大小选择器 | 类型boolean默认值true |
| showSizeChangerLabel | 是否显示分页大小选择器的标签 | 类型boolean默认值true |
| showTotal | 显示总数，当传入 function 时可自定义显示数据总量和当前数据顺序 | 类型boolean Function(total, range, counting, page, pageSize)默认值true |
| showPager | 显示数字按钮。设置为 input 时，显示为输入框 | 类型boolean 'input'默认值false |
| itemRender | 按钮渲染。type - 按钮类型，可选值：first \| last \| prev \| next \| jump-prev \| jump-next | 类型(page, type) => ReactNode |
| sizeChangerPosition | 分页大小选择器的位置，可选值: left \| right | 类型string默认值left |
| sizeChangerOptionRenderer | 分页大小选择器的选项渲染器 | 类型({ dataSet, record, text, value}) => ReactNode默认值({ text }) |

更多属性请参考ViewComponent。
