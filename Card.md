---
source: hzero-dev-skill/references/llms.txt
file: Card.md
originalPath: doc\Card.md
---

# Card 卡片

通用卡片容器。

## 何时使用

最基础的卡片容器，可承载文字、列表、图片、段落，常用于后台概览页面。

## 代码演示

## 典型卡片

包含标题、内容、操作区域。

Card content

Card content

Card content

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Card } from 'choerodon-ui';

ReactDOM.render(
  <Card title="Card title" extra={<a href="#">More</a>} style={{ width: 300 }}>
    <p>Card content</p>
    <p>Card content</p>
    <p>Card content</p>
  </Card>,
  document.getElementById('container'));
```

## 无边框

在灰色背景上使用无边框的卡片。

Card content

Card content

Card content

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Card } from 'choerodon-ui';

ReactDOM.render(
  <div style={{ background: '#ECECEC', padding: '30px' }}>
    <Card title="Card title" bordered={false} style={{ width: 300 }}>
      <p>Card content</p>
      <p>Card content</p>
      <p>Card content</p>
    </Card>
  </div>,
  document.getElementById('container'));
```

## 简洁卡片

只包含内容区域。

Card content

Card content

Card content

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Card } from 'choerodon-ui';

ReactDOM.render(
  <Card style={{ width: 300 }}>
    <p>Card content</p>
    <p>Card content</p>
    <p>Card content</p>
  </Card>,
  document.getElementById('container'));
```

## 更灵活的内容展示

可以利用Card.Meta支持更灵活的内容。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Card } from 'choerodon-ui';

const { Meta } = Card;

ReactDOM.render(
  <Card
    hoverable
    style={{ width: 240 }}
    cover={<img alt="example" src="https://os.alipayobjects.com/rmsportal/QBnOOoLaAfKPirc.png" />}
  >
    <Meta title="Europe Street beat" description="www.instagram.com" />
  </Card>,
  document.getElementById('container'),
);
```

## 栅格卡片

在系统概览页面常常和栅格进行配合。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Card, Col, Row } from 'choerodon-ui';

ReactDOM.render(
  <div style={{ background: '#ECECEC', padding: '30px' }}>
    <Row gutter={16}>
      <Col span={8}>
        <Card title="Card title" bordered={false}>Card content</Card>
      </Col>
      <Col span={8}>
        <Card title="Card title" bordered={false}>Card content</Card>
      </Col>
      <Col span={8}>
        <Card title="Card title" bordered={false}>Card content</Card>
      </Col>
    </Row>
  </div>,
  document.getElementById('container'));
```

## 加载中的卡片

数据读入前会有文本块样式。如需其他加载过渡，使用 Spin 包裹内容区即可，注意布局及样式，避免居中问题。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Card } from 'choerodon-ui';

ReactDOM.render(
  <Card loading title="Card title" style={{ width: '34%' }}>
    Whatever content
  </Card>,
  document.getElementById('container'));
```

## 网格型内嵌卡片

一种常见的卡片内容区隔模式。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Card } from 'choerodon-ui';

const gridStyle = {
  width: '25%',
  textAlign: 'center',
};

ReactDOM.render(
  <Card title="Card Title">
    <Card.Grid style={gridStyle}>Content</Card.Grid>
    <Card.Grid style={gridStyle}>Content</Card.Grid>
    <Card.Grid style={gridStyle}>Content</Card.Grid>
    <Card.Grid style={gridStyle}>Content</Card.Grid>
    <Card.Grid style={gridStyle}>Content</Card.Grid>
    <Card.Grid style={gridStyle}>Content</Card.Grid>
    <Card.Grid style={gridStyle}>Content</Card.Grid>
  </Card>,
  document.getElementById('container'));
```

## 内部卡片

可以放在普通卡片内部，展示多层级结构的信息。

Group title

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Card } from 'choerodon-ui';

ReactDOM.render(
  <Card title="Card title">
    <p
      style={{
        fontSize: 14,
        color: 'rgba(0, 0, 0, 0.85)',
        marginBottom: 16,
        fontWeight: 500,
      }}
    >
      Group title
    </p>
    <Card
      type="inner"
      title="Inner Card title"
      extra={<a href="#">More</a>}
    >
      Inner Card content
    </Card>
    <Card
      style={{ marginTop: 16 }}
      type="inner"
      title="Inner Card title"
      extra={<a href="#">More</a>}
    >
      Inner Card content
    </Card>
  </Card>,
  document.getElementById('container'));
```

## 带页签的卡片

可承载更多内容。

content1

app content

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Card } from 'choerodon-ui';

const tabList = [
  {
    key: 'tab1',
    tab: 'tab1',
  },
  {
    key: 'tab2',
    tab: 'tab2',
  },
];

const contentList = {
  tab1: <p>content1</p>,
  tab2: <p>content2</p>,
};

const tabListNoTitle = [
  {
    key: 'article',
    tab: 'article',
  },
  {
    key: 'app',
    tab: 'app',
  },
  {
    key: 'project',
    tab: 'project',
  },
];

const contentListNoTitle = {
  article: <p>article content</p>,
  app: <p>app content</p>,
  project: <p>project content</p>,
};

class TabsCard extends React.Component {
```

## 支持更多内容配置

一种支持封面、头像、标题和描述信息的卡片。


```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Card, Icon, Avatar } from 'choerodon-ui';

const { Meta } = Card;

ReactDOM.render(
  <Card
    style={{ width: 300 }}
    cover={
      <img
        alt="example"
        src="https://gw.alipayobjects.com/zos/rmsportal/JiqGstEfoWAOHiTxclqi.png"
      />
    }
    actions={[
      <Icon key="setting" type="settings-o" />,
      <Icon key="edit" type="mode_edit" />,
      <Icon key="ellipsis" type="more_horiz" />,
    ]}
  >
    <Meta
      avatar={
        <Avatar src="https://zos.alipayobjects.com/rmsportal/ODTLcjxAfvqbxHnVXCYX.png" />
      }
      title="Card title"
      description="This is the description"
    />
  </Card>,
  document.getElementById('container'),
);
```

## 可选中卡片

点击 Card 内容区域可以选中卡片。

Card content

Card content

Card content

Card content

Card content

Card content

small card

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Card } from 'choerodon-ui';

class App extends React.Component {
  state = {
    selected: true,
  };

  handleSelect = (val) => {
    this.setState({
      selected: val,
    });
  };

  render() {
    const { selected } = this.state;
    return (
      <div style={{ display: 'flex', justifyContent: 'space-around' }}>
        <Card
          title="Title"
          style={{ width: 300 }}
          selected={selected}
          onSelectChange={this.handleSelect}
        >
          <p>Card content</p>
          <p>Card content</p>
          <p>Card content</p>
        </Card>
        <Card
          title="Title"
          style={{ width: 300, marginLeft: 10 }}
          selected={selected}
          onSelectChange={this.handleSelect}
          cornerPlacement="topRight"
        >
          <p>Card content</p>
          <p>Card content</p>
          <p>Card content</p>
```

## API

```html
<Card title="卡片标题">卡片内容</Card>
```

### Card

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| actions | 卡片操作组，位置在卡片底部 | 类型Array默认值- |
| bodyStyle | 内容区域自定义样式 | 类型object默认值- |
| bordered | 是否有边框 | 类型boolean默认值true |
| cover | 卡片封面 | 类型ReactNode默认值- |
| extra | 卡片右上角的操作区域 | 类型string\|ReactNode默认值- |
| hoverable | 鼠标移过时可浮起 | 类型boolean默认值false |
| loading | 当卡片内容还在加载中时，可以用 loading 展示一个占位 | 类型boolean默认值false |
| tabList | 页签标题列表 | 类型Array<{key: string, tab: ReactNode}>默认值- |
| activeTabKey | 当前激活页签的 key | 类型string默认值- |
| defaultActiveTabKey | 初始化选中页签的 key，如果没有设置 activeTabKey | 类型string默认值第一个页签 |
| title | 卡片标题 | 类型string\|ReactNode默认值- |
| type | 卡片类型，可设置为inner或 不设置 | 类型string默认值- |
| selected | 是否选中 | 类型boolean默认值false |
| cornerPlacement | 选中角标位置 | 类型bottomRight\|bottomLeft\|topLeft\|topRight默认值bottomRight |
| onSelectChange | 选中事件的回调，点击卡片内容区域触发 | 类型(selected) => void默认值- |
| onTabChange | 页签切换的回调 | 类型(key) => void默认值- |
| onHeadClick | 卡片头部的点击事件 | 类型React.MouseEventHandler默认值- |

### Card.Grid

| 属性 | 说明 | 类型/默认值 |
| --- | --- | --- |
| className | 网格容器类名 | 类型string默认值- |
| style | 定义网格容器类名的样式 | 类型object默认值- |
| selected | 是否选中 | 类型boolean默认值false |
| cornerPlacement | 选中角标位置 | 类型bottomRight\|bottomLeft\|topLeft\|topRight默认值bottomRight |
| onSelectChange | 选中事件的回调 | 类型(selected) => void默认值- |

### Card.Meta

| 属性 | 说明 | 类型/默认值 |
| --- | --- | --- |
| avatar | 头像/图标 | 类型ReactNode默认值- |
| className | 容器类名 | 类型string默认值- |
| description | 描述内容 | 类型ReactNode默认值- |
| style | 定义容器类名的样式 | 类型object默认值- |
| title | 标题内容 | 类型ReactNode默认值- |
