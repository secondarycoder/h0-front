---
source: hzero-dev-skill/references/llms.txt
file: List.md
originalPath: doc\List.md
---

# List 列表

## 何时使用

最基础的列表展示，可承载文字、列表、图片、段落，常用于后台数据展示页面。

## 代码演示

## 简单列表

列表拥有大、中、小三种尺寸。

通过设置size为largesmall分别把按钮设为大、小尺寸。若不设置size，则尺寸为中。

可通过设置header和footer，来自定义列表头部和尾部。

### Default Size

### Small Size

### Large Size

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { List } from 'choerodon-ui';

const data = [
  'Racing car sprays burning fuel into crowd.',
  'Japanese princess to wed commoner.',
  'Australian walks 100km after outback crash.',
  'Man charged over missing wedding girl.',
  'Los Angeles battles huge wildfires.',
];

ReactDOM.render(
  <div>
    <h3 style={{ marginBottom: 16 }}>Default Size</h3>
    <List
      header={<div>Header</div>}
      footer={<div>Footer</div>}
      bordered
      dataSource={data}
      renderItem={item => <List.Item>{item}</List.Item>}
    />
    <h3 style={{ margin: '16px 0' }}>Small Size</h3>
    <List
      size="small"
      header={<div>Header</div>}
      footer={<div>Footer</div>}
      bordered
      dataSource={data}
      renderItem={item => <List.Item>{item}</List.Item>}
    />
    <h3 style={{ margin: '16px 0' }}>Large Size</h3>
    <List
      size="large"
      header={<div>Header</div>}
      footer={<div>Footer</div>}
      bordered
      dataSource={data}
      renderItem={item => <List.Item>{item}</List.Item>}
    />
  </div>,
  document.getElementById('container'),
);
```

## 基础列表

#### Choerodon UI Title 1

#### Choerodon UI Title 2

#### Choerodon UI Title 3

#### Choerodon UI Title 4

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { List, Avatar } from 'choerodon-ui';

const data = [
  {
    title: 'Choerodon UI Title 1',
  },
  {
    title: 'Choerodon UI Title 2',
  },
  {
    title: 'Choerodon UI Title 3',
  },
  {
    title: 'Choerodon UI Title 4',
  },
];

ReactDOM.render(
  <List
    itemLayout="horizontal"
    dataSource={data}
    renderItem={(item) => (
      <List.Item>
        <List.Item.Meta
          avatar={<Avatar>Choerodon</Avatar>}
          title={
            <a href="https://open-hand.github.io/choerodon-ui/">{item.title}</a>
          }
          description="Choerodon"
        />
      </List.Item>
    )}
  />,
  document.getElementById('container'),
);
```

## 加载更多

可通过loadMore属性实现加载更多功能。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { List, Avatar, Button, Spin } from 'choerodon-ui';

import reqwest from 'reqwest';

const fakeDataUrl =
  'https://randomuser.me/api/?results=5&inc=name,gender,email,nat&noinfo';

class LoadMoreList extends React.Component {
  state = {
    loading: true,
    loadingMore: false,
    showLoadingMore: true,
    data: [],
  };

  componentDidMount() {
    this.getData((res) => {
      this.setState({
        loading: false,
        data: res.results,
      });
    });
  }

  getData = (callback) => {
    reqwest({
      url: fakeDataUrl,
      type: 'json',
      method: 'get',
      contentType: 'application/json',
      success: (res) => {
        callback(res);
      },
    });
  };

  onLoadMore = () => {
    this.setState({
      loadingMore: true,
    });
    this.getData((res) => {
      const data = this.state.data.concat(res.results);
      this.setState(
        {
```

## 竖排列表样式

通过设置itemLayout属性为vertical可实现竖排列表样式。

#### choerodon ui part 0

- 156
- 156
- 2

#### choerodon ui part 1

- 156
- 156
- 2

#### choerodon ui part 2

- 156
- 156
- 2

#### choerodon ui part 3

- 156
- 156
- 2

#### choerodon ui part 4

- 156
- 156
- 2

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { List, Avatar, Icon } from 'choerodon-ui';

const listData = [];
for (let i = 0; i < 5; i += 1) {
  listData.push({
    href: 'https://open-hand.github.io/choerodon-ui/',
    title: `choerodon ui part ${i}`,
    avatar: 'https://zos.alipayobjects.com/rmsportal/ODTLcjxAfvqbxHnVXCYX.png',
    description:
      'Choerodon UI, An enterprise-class UI design language and React-based implementation.',
    content:
      'We supply a series of design principles, practical patterns and high quality design resources (Sketch and Axure), to help people create their product prototypes beautifully and efficiently.',
  });
}

const pagination = {
  pageSize: 10,
  current: 1,
  total: listData.length,
  onChange: () => {},
};

const IconText = ({ type, text }) => (
  <span>
    <Icon type={type} style={{ marginRight: 8 }} />
    {text}
  </span>
);

ReactDOM.render(
  <List
    itemLayout="vertical"
    size="large"
    pagination={pagination}
    dataSource={listData}
    renderItem={(item) => (
      <List.Item
        key={item.title}
        actions={[
          <IconText key="star-o" type="star-o" text="156" />,
          <IconText key="like-o" type="like-o" text="156" />,
          <IconText key="message" type="message" text="2" />,
        ]}
        extra={
          <img
            width={272}
            alt="logo"
            src="https://gw.alipayobjects.com/zos/rmsportal/mqaQswcyDLcXyDKnZfES.png"
          />
        }
      >
        <List.Item.Meta
          avatar={<Avatar src={item.avatar} />}
          title={<a href={item.href}>{item.title}</a>}
          description={item.description}
        />
        {item.content}
      </List.Item>
    )}
  />,
  document.getElementById('container'),
);
```

## 栅格列表

可以通过设置List的grid属性来实现栅格列表，column可设置期望显示的列数。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { List, Card } from 'choerodon-ui';

const data = [
  {
    title: 'Title 1',
  },
  {
    title: 'Title 2',
  },
  {
    title: 'Title 3',
  },
  {
    title: 'Title 4',
  },
];

ReactDOM.render(
  <List
    grid={{ gutter: 16, column: 4 }}
    dataSource={data}
    renderItem={item => (
      <List.Item>
        <Card title={item.title}>Card content</Card>
      </List.Item>
    )}
  />,
  document.getElementById('container'));
```

## 响应式的栅格列表

响应式的栅格列表。尺寸与Layout Grid保持一致。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { List, Card } from 'choerodon-ui';

const data = [
  {
    title: 'Title 1',
  },
  {
    title: 'Title 2',
  },
  {
    title: 'Title 3',
  },
  {
    title: 'Title 4',
  },
  {
    title: 'Title 5',
  },
  {
    title: 'Title 6',
  },
];

ReactDOM.render(
  <List
    grid={{ gutter: 16, xs: 1, sm: 2, md: 4, lg: 4, xl: 6, xxl: 3 }}
    dataSource={data}
    renderItem={item => (
      <List.Item>
        <Card title={item.title}>Card content</Card>
      </List.Item>
    )}
  />,
  document.getElementById('container'));
```

## 绑定数据源

通过绑定数据源实现列表。开启勾选项 DataSet 必须指定 primaryKey 来确定勾选项的值。

#### 彭霞

#### 孔秀兰

#### 孟艳

#### 邱芳

#### 叶芳

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { List, Avatar } from 'choerodon-ui';
import { DataSet } from 'choerodon-ui/pro';

class App extends React.Component {
  ds = new DataSet({
    autoQuery: true,
    name: 'user',
    primaryKey: 'name',
    pageSize: 5,
    events: {
      select: ({ dataSet, record, previous }) => {
        console.log('select', { dataSet, record, previous });
      },
      unSelect: ({ dataSet, record, previous }) => {
        console.log('unSelect', { dataSet, record, previous });
      },
    },
  });

  render() {
    return (
      <List
        dataSet={this.ds}
        rowKey="name"
        renderItem={({ record }) => (
          <List.Item>
            <List.Item.Meta
              avatar={<Avatar>Choerodon</Avatar>}
              title={
                <a href="https://choerodon.github.io/choerodon-ui/">
                  {record.get('name')}
                </a>
              }
              description="Choerodon"
            />
          </List.Item>
        )}
      />
    );
```

## 可勾选列表

通过配置 rowSelection 实现可勾选列表。

#### Choerodon UI Title 1

#### Choerodon UI Title 2

#### Choerodon UI Title 3

#### Choerodon UI Title 4

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { List, Avatar } from 'choerodon-ui';

const data = [
  {
    id: 1,
    title: 'Choerodon UI Title 1',
  },
  {
    id: 2,
    title: 'Choerodon UI Title 2',
  },
  {
    id: 3,
    title: 'Choerodon UI Title 3',
  },
  {
    id: 4,
    title: 'Choerodon UI Title 4',
  },
];

ReactDOM.render(
  <List
    itemLayout="horizontal"
    dataSource={data}
    rowSelection
    renderItem={(item) => (
      <List.Item value={item.id}>
        <List.Item.Meta
          avatar={<Avatar>Choerodon</Avatar>}
          title={
            <a href="https://choerodon.github.io/choerodon-ui/">{item.title}</a>
          }
          description="Choerodon"
        />
```

## API

### List

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| bordered | 是否展示边框 | 类型boolean默认值false |
| footer | 列表底部 | 类型string\|ReactNode默认值- |
| empty | 当数据源为空时显示的内容 | 类型string\|ReactNode默认值- |
| grid | 列表栅格配置 | 类型object默认值- |
| header | 列表头部 | 类型string\|ReactNode默认值- |
| itemLayout | 设置List.Item布局, 设置成vertical则竖直样式显示, 默认横排 | 类型string默认值- |
| loading | 当卡片内容还在加载中时，可以用loading展示一个占位 | 类型boolean\|object默认值false |
| loadMore | 加载更多 | 类型string\|ReactNode默认值- |
| pagination | 对应的pagination配置, 设置false不显示 | 类型boolean\|object默认值false |
| size | list 的尺寸 | 类型default\|large\|small默认值default |
| split | 是否展示分割线 | 类型boolean默认值true |

### List grid props

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| column | 列数 | 类型number默认值- |
| gutter | 栅格间隔 | 类型number默认值0 |
| xs | <576px展示的列数 | 类型number默认值- |
| sm | ≥576px展示的列数 | 类型number默认值- |
| md | ≥768px展示的列数 | 类型number默认值- |
| lg | ≥992px展示的列数 | 类型number默认值- |
| xl | ≥1200px展示的列数 | 类型number默认值- |
| xxl | ≥1600px展示的列数 | 类型number默认值- |

### List.Item

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| actions | 列表操作组，根据itemLayout的不同, 位置在卡片底部或者最右侧 | 类型Array<ReactNode>默认值- |
| extra | 额外内容, 通常用在itemLayout为vertical的情况下, 展示右侧内容;horizontal展示在列表元素最右侧 | 类型string\|ReactNode默认值- |

### List.Item.Meta

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| avatar | 列表元素的图标 | 类型ReactNode默认值- |
| description | 列表元素的描述内容 | 类型string\|ReactNode默认值- |
| title | 列表元素的标题 | 类型string\|ReactNode默认值- |

### Pagination

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| current | 当前页数 | 类型number默认值- |
| defaultCurrent | 默认的当前页数 | 类型number默认值1 |
| defaultPageSize | 默认的每页条数 | 类型number默认值10 |
| hideOnSinglePage | 只有一页时是否隐藏分页器 | 类型boolean默认值false |
| itemRender | 用于自定义页码的结构，可用于优化 SEO | 类型(page, type: 'page' 'prev' 'next', originalElement) => React.ReactNode默认值- |
| pageSize | 每页条数 | 类型number默认值- |
| pageSizeOptions | 指定每页可以显示多少条 | 类型string[]默认值['10', '20', '30', '40'] |
| showQuickJumper | 是否可以快速跳转至某页 | 类型boolean默认值false |
| showSizeChanger | 是否可以改变 pageSize | 类型boolean默认值false |
| showTotal | 用于显示数据总量和当前数据顺序 | 类型Function(total, range)默认值- |
| simple | 当添加该属性时，显示为简单分页 | 类型boolean默认值- |
| tiny | 当添加该属性时，显示为简单分页 | 类型boolean默认值true |
| size | 当为「small」时，是小尺寸分页 | 类型string默认值"" |
| total | 数据总数 | 类型number默认值0 |
| onChange | 页码改变的回调，参数是改变后的页码及每页条数 | 类型Function(page, pageSize)默认值noop |
| onShowSizeChange | pageSize 变化的回调 | 类型Function(current, size)默认值noop |

### rowSelection

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| selectedRowKeys | 指定选中项的 key 数组，需要和 onChange 进行配合 | 类型string[] number[]默认值- |
| defaultSelectedRowKeys | 默认选中项的 key 数组 | 类型string[] number[] |
| onChange | 选中项发生变化时的回调 | 类型function(selectedRowKeys)默认值- |
