---
source: hzero-dev-skill/references/llms.txt
file: Grid.md
originalPath: doc\Grid.md
---

# Grid 栅格

24 栅格系统。

## 设计理念

在多数业务情况下，Choerodon UI 需要在设计区域内解决大量信息收纳的问题，因此在 12 栅格系统的基础上，我们将整个设计建议区域按照 24 等分的原则进行划分。

划分之后的信息区块我们称之为『盒子』。建议横向排列的盒子数量最多四个，最少一个。『盒子』在整个屏幕上占比见上图。设计部分基于盒子的单位定制盒子内部的排版规则，以保证视觉层面的舒适感。

## 概述

布局的栅格化系统，我们是基于行（row）和列（col）来定义信息区块的外部框架，以保证页面的每个区域能够稳健地排布起来。下面简单介绍一下它的工作原理：

- 通过row在水平方向建立一组column（简写 col）
- 你的内容应当放置于col内，并且，只有col可以作为row的直接元素
- 栅格系统中的列是指 1 到 24 的值来表示其跨越的范围。例如，三个等宽的列可以使用.col-8来创建
- 如果一个row中的col总和超过 24，那么多余的col会作为一个整体另起一行排列

## Flex 布局

我们的栅格化系统支持 Flex 布局，允许子元素在父节点内的水平对齐方式 - 居左、居中、居右、等宽排列、分散排列。子元素与子元素之间，支持顶部对齐、垂直居中对齐、底部对齐的方式。同时，支持使用 order 来定义元素的排列顺序。

Flex 布局是基于 24 栅格来定义每一个『盒子』的宽度，但排版则不拘泥于栅格。

## 代码演示

## 基础栅格

从堆叠到水平排列。

使用单一的一组Row和Col栅格组件，就可以创建一个基本的栅格系统，所有列（Col）必须放在Row内。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Row, Col } from 'choerodon-ui';

ReactDOM.render(
  <div>
    <Row>
      <Col span={12}>col-12</Col>
      <Col span={12}>col-12</Col>
    </Row>
    <Row>
      <Col span={8}>col-8</Col>
      <Col span={8}>col-8</Col>
      <Col span={8}>col-8</Col>
    </Row>
    <Row>
      <Col span={6}>col-6</Col>
      <Col span={6}>col-6</Col>
      <Col span={6}>col-6</Col>
      <Col span={6}>col-6</Col>
    </Row>
  </div>,
  document.getElementById('container'),
);
```

## 区块间隔

栅格常常需要和间隔进行配合，你可以使用Row的gutter属性，我们推荐使用(16+8n)px作为栅格间隔。(n 是自然数)

如果要支持响应式，可以写成{ xs: 8, sm: 16, md: 24, lg: 32 }。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Row, Col } from 'choerodon-ui';

ReactDOM.render(
  <div className="gutter-example">
    <Row gutter={16}>
      <Col className="gutter-row" span={6}>
        <div className="gutter-box">col-6</div>
      </Col>
      <Col className="gutter-row" span={6}>
        <div className="gutter-box">col-6</div>
      </Col>
      <Col className="gutter-row" span={6}>
        <div className="gutter-box">col-6</div>
      </Col>
      <Col className="gutter-row" span={6}>
        <div className="gutter-box">col-6</div>
      </Col>
    </Row>
  </div>,
  document.getElementById('container'));
```

## 左右偏移

使用offset可以将列向右侧偏。例如，offset={4}将元素向右侧偏移了 4 个列（column）的宽度。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Row, Col } from 'choerodon-ui';

ReactDOM.render(
  <div>
    <Row>
      <Col span={8}>col-8</Col>
      <Col span={8} offset={8}>
        col-8
      </Col>
    </Row>
    <Row>
      <Col span={6} offset={6}>
        col-6 col-offset-6
      </Col>
      <Col span={6} offset={6}>
        col-6 col-offset-6
      </Col>
    </Row>
    <Row>
      <Col span={12} offset={6}>
        col-12 col-offset-6
      </Col>
    </Row>
  </div>,
  document.getElementById('container'),
);
```

## 栅格排序

通过使用push和pull类就可以很容易的改变列（column）的顺序。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Row, Col } from 'choerodon-ui';

ReactDOM.render(
  <div>
    <Row>
      <Col span={18} push={6}>
        col-18 col-push-6
      </Col>
      <Col span={6} pull={18}>
        col-6 col-pull-18
      </Col>
    </Row>
  </div>,
  document.getElementById('container'),
);
```

## Flex 布局

Flex 布局基础。

使用row-flex定义flex布局，其子元素根据不同的值start,center,end,space-between,space-around，分别定义其在父节点里面的排版方式。

sub-element align left

sub-element align center

sub-element align right

sub-element monospaced arrangement

sub-element align full

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Row, Col } from 'choerodon-ui';

ReactDOM.render(
  <div>
    <p>sub-element align left</p>
    <Row type="flex" justify="start">
      <Col span={4}>col-4</Col>
      <Col span={4}>col-4</Col>
      <Col span={4}>col-4</Col>
      <Col span={4}>col-4</Col>
    </Row>

    <p>sub-element align center</p>
    <Row type="flex" justify="center">
      <Col span={4}>col-4</Col>
      <Col span={4}>col-4</Col>
      <Col span={4}>col-4</Col>
      <Col span={4}>col-4</Col>
    </Row>

    <p>sub-element align right</p>
    <Row type="flex" justify="end">
      <Col span={4}>col-4</Col>
      <Col span={4}>col-4</Col>
      <Col span={4}>col-4</Col>
      <Col span={4}>col-4</Col>
    </Row>

    <p>sub-element monospaced arrangement</p>
    <Row type="flex" justify="space-between">
      <Col span={4}>col-4</Col>
      <Col span={4}>col-4</Col>
      <Col span={4}>col-4</Col>
      <Col span={4}>col-4</Col>
    </Row>

    <p>sub-element align full</p>
    <Row type="flex" justify="space-around">
      <Col span={4}>col-4</Col>
      <Col span={4}>col-4</Col>
      <Col span={4}>col-4</Col>
      <Col span={4}>col-4</Col>
    </Row>
  </div>,
  document.getElementById('container'),
```

## Flex 对齐

Flex 子元素垂直对齐。

Align Top

Align Center

Align Bottom

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Row, Col } from 'choerodon-ui';

const DemoBox = props => <p className={`height-${props.value}`}>{props.children}</p>;

ReactDOM.render(
  <div>
    <p>Align Top</p>
    <Row type="flex" justify="center" align="top">
      <Col span={4}>
        <DemoBox value={100}>col-4</DemoBox>
      </Col>
      <Col span={4}>
        <DemoBox value={50}>col-4</DemoBox>
      </Col>
      <Col span={4}>
        <DemoBox value={120}>col-4</DemoBox>
      </Col>
      <Col span={4}>
        <DemoBox value={80}>col-4</DemoBox>
      </Col>
    </Row>

    <p>Align Center</p>
    <Row type="flex" justify="space-around" align="middle">
      <Col span={4}>
        <DemoBox value={100}>col-4</DemoBox>
      </Col>
      <Col span={4}>
        <DemoBox value={50}>col-4</DemoBox>
      </Col>
      <Col span={4}>
        <DemoBox value={120}>col-4</DemoBox>
      </Col>
      <Col span={4}>
        <DemoBox value={80}>col-4</DemoBox>
      </Col>
    </Row>

    <p>Align Bottom</p>
    <Row type="flex" justify="space-between" align="bottom">
      <Col span={4}>
        <DemoBox value={100}>col-4</DemoBox>
      </Col>
      <Col span={4}>
        <DemoBox value={50}>col-4</DemoBox>
      </Col>
      <Col span={4}>
        <DemoBox value={120}>col-4</DemoBox>
      </Col>
      <Col span={4}>
        <DemoBox value={80}>col-4</DemoBox>
      </Col>
```

## Flex 排序

通过 Flex 布局的 Order 来改变元素的排序。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Row, Col } from 'choerodon-ui';

ReactDOM.render(
  <div>
    <Row type="flex">
      <Col span={6} order={4}>
        1 col-order-4
      </Col>
      <Col span={6} order={3}>
        2 col-order-3
      </Col>
      <Col span={6} order={2}>
        3 col-order-2
      </Col>
      <Col span={6} order={1}>
        4 col-order-1
      </Col>
    </Row>
  </div>,
  document.getElementById('container'),
);
```

## 响应式布局

参照 Bootstrap 的响应式设计，预设五个响应尺寸：xssmmdlgxlxxl。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Row, Col } from 'choerodon-ui';

ReactDOM.render(
  <Row>
    <Col xs={2} sm={4} md={6} lg={8} xl={10}>Col</Col>
    <Col xs={20} sm={16} md={12} lg={8} xl={4}>Col</Col>
    <Col xs={2} sm={4} md={6} lg={8} xl={10}>Col</Col>
  </Row>,
  document.getElementById('container'));
```

## 其他属性的响应式

spanpullpushoffsetorder属性可以通过内嵌到xssmmdlgxlxxl属性中来使用。

其中xs={6}相当于xs={{ span: 6 }}。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Row, Col } from 'choerodon-ui';

ReactDOM.render(
  <Row>
    <Col xs={{ span: 5, offset: 1 }} lg={{ span: 6, offset: 2 }}>Col</Col>
    <Col xs={{ span: 11, offset: 1 }} lg={{ span: 6, offset: 2 }}>Col</Col>
    <Col xs={{ span: 5, offset: 1 }} lg={{ span: 6, offset: 2 }}>Col</Col>
  </Row>,
  document.getElementById('container'));
```

## 栅格配置器

可以简单配置几种等分栅格和间距。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Row, Col, Slider } from 'choerodon-ui';

class App extends React.Component {
  gutters = {};

  colCounts = {};

  constructor() {
    super();
    this.state = {
      gutterKey: 1,
      colCountKey: 2,
    };
    [8, 16, 24, 32, 40, 48].forEach((value, i) => {
      this.gutters[i] = value;
    });
    [2, 3, 4, 6, 8, 12].forEach((value, i) => {
      this.colCounts[i] = value;
    });
  }

  onGutterChange = gutterKey => {
    this.setState({ gutterKey });
  };

  onColCountChange = colCountKey => {
    this.setState({ colCountKey });
  };

  render() {
    const { gutterKey, colCountKey } = this.state;
    const cols = [];
    const colCount = this.colCounts[colCountKey];
    let colCode = '';
    for (let i = 0; i < colCount; i++) {
      cols.push(
        <Col key={i.toString()} span={24 / colCount}>
          <div>Column</div>
        </Col>,
      );
      colCode += `  <Col span={${24 / colCount}} />\n`;
    }
    return (
      <div>
        <div style={{ marginBottom: 16 }}>
          <span style={{ marginRight: 6 }}>Gutter (px): </span>
```

## API

Choerodon UI 的布局组件若不能满足你的需求，你也可以直接使用社区的优秀布局组件：

- react-flexbox-grid
- react-blocks

### Row

| 属性 | 说明 | 类型/默认值 |
| --- | --- | --- |
| align | flex 布局下的垂直对齐方式：topmiddlebottom | 类型string默认值top |
| gutter | 栅格间隔，可以写成像素值或支持响应式的对象写法{ xs: 8, sm: 16, md: 24} | 类型number/object默认值0 |
| justify | flex 布局下的水平排列方式：startendcenterspace-aroundspace-between | 类型string默认值start |
| type | 布局模式，可选flex，现代浏览器下有效 | 类型string |

### Col

| 属性 | 说明 | 类型/默认值 |
| --- | --- | --- |
| offset | 栅格左侧的间隔格数，间隔内不可以有栅格 | 类型number默认值0 |
| order | 栅格顺序，flex布局模式下有效 | 类型number默认值0 |
| pull | 栅格向左移动格数 | 类型number默认值0 |
| push | 栅格向右移动格数 | 类型number默认值0 |
| span | 栅格占位格数，为 0 时相当于display: none | 类型number默认值- |
| xs | <576px响应式栅格，可为栅格数或一个包含其他属性的对象 | 类型number\|object默认值- |
| sm | ≥576px响应式栅格，可为栅格数或一个包含其他属性的对象 | 类型number\|object默认值- |
| md | ≥768px响应式栅格，可为栅格数或一个包含其他属性的对象 | 类型number\|object默认值- |
| lg | ≥992px响应式栅格，可为栅格数或一个包含其他属性的对象 | 类型number\|object默认值- |
| xl | ≥1200px响应式栅格，可为栅格数或一个包含其他属性的对象 | 类型number\|object默认值- |
| xxl | ≥1600px响应式栅格，可为栅格数或一个包含其他属性的对象 | 类型number\|object默认值- |

响应式栅格的断点扩展自BootStrap 4 的规则（不包含链接里occasionally的部分)。
