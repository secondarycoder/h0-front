---
source: hzero-dev-skill/references/llms.txt
file: Skeleton.md
originalPath: doc\Skeleton.md
---

# Skeleton 骨架屏

在需要等待加载内容的位置提供一个占位图形组合。

## 何时使用

- 网络较慢，需要长时间等待加载处理的情况下。
- 图文信息内容较多的列表/卡片中。
- 只在第一次加载数据的时候使用。
- 可以被 Spin 完全代替，但是在可用的场景下可以比 Spin 提供更好的视觉效果和用户体验。

## 代码演示

## 基本使用

最简单的占位效果。


```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Skeleton } from 'choerodon-ui/pro';

ReactDOM.render(<Skeleton />, document.getElementById('container'));
```

## 复杂的组合

更复杂的组合。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { TextArea, Button, DataSet, Skeleton } from 'choerodon-ui/pro';
import { Avatar } from 'choerodon-ui';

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
  ds = new DataSet({
    autoQuery: true,
    queryUrl: '/tree.mock',
    fields: [
      {
        name: 'text',
        type: 'string',
        defaultValue: 'textarea',
      },
    ],
    events: {
      update: handleDataSetChange,
    },

  });
```

## 动画效果

显示动画效果。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Tree, Skeleton, Button } from 'choerodon-ui/pro';

function nodeRenderer({ record }) {
  return record.get('text');
}

class App extends React.Component {
  ds = new DataSet({
    primaryKey: 'id',
    queryUrl: '/tree.mock',
    autoQuery: true,
    parentField: 'parentId',
    expandField: 'expand',
    idField: 'id',
    fields: [
      { name: 'id', type: 'number' },
      { name: 'expand', type: 'boolean' },
      { name: 'parentId', type: 'number' },
    ],
    events: {
      select: ({ record, dataSet }) => console.log('select', record, dataSet),
      unSelect: ({ record, dataSet }) =>
        console.log('unSelect', record, dataSet),
    },
  });

  render() {
    return (
      <>
        <Skeleton
          height={200}
          paragraph={{
            rows: 10,
            style: { width: '5rem' },
          }}
          active
          dataSet={this.ds}
          skeletonTitle={false}
        >
          <Tree dataSet={this.ds} checkable renderer={nodeRenderer} />
        </Skeleton>
```

## 骨架按钮、头像和输入框

骨架按钮、头像和输入框。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Skeleton, SelectBox, Form, Switch } from 'choerodon-ui/pro';

const { Option } = SelectBox;

class App extends React.Component {
  state = {
    active: false,
    size: 'default',
    buttonShape: 'default',
    avatarShape: 'square',
  };

  sizeList = ['default', 'small', 'large'];

  buttonShapeList = ['default', 'circle', 'round'];

  avatarShapeList = ['circle', 'square'];

  handleChangeActive = (active) => {
    this.setState({ active });
  };

  handleChangeSize = (size) => {
    this.setState({ size });
  };

  handleChangeBtnShape = (buttonShape) => {
    this.setState({ buttonShape });
  };

  handleChangeAvatarShape = (avatarShape) => {
    this.setState({ avatarShape });
  };

  render() {
    const { active, size, buttonShape, avatarShape } = this.state;
    return (
      <>
        <Form>
          <Switch
            label="active"
            checked={active}
            onChange={this.handleChangeActive}
          />
          <SelectBox
            mode="button"
```

## 包含子组件

加载占位图包含子组件。

#### Choerodon UI of React

Following the Ant Design specification, we developed a React UI library Choerodon UI that contains a set of high quality components and demos for building rich, interactive user interfaces.

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Button, Skeleton } from 'choerodon-ui/pro';

class App extends React.Component {
  state = {
    loading: false,
  };

  showSkeleton = () => {
    this.setState({ loading: true });
    setTimeout(() => {
      this.setState({ loading: false });
    }, 3000);
  };

  render() {
    const { loading } = this.state;
    return (
      <>
        <Skeleton loading={loading}>
          <div>
            <h4>Choerodon UI of React</h4>
            <p>
              Following the Ant Design specification, we developed a React UI
              library Choerodon UI that contains a set of high quality
              components and demos for building rich, interactive user
              interfaces.
            </p>
          </div>
        </Skeleton>
        <Button onClick={this.showSkeleton} disabled={loading}>
          Show Skeleton
        </Button>
      </>
    );
  }
```

## 栅格

栅格占位效果。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Skeleton } from 'choerodon-ui/pro';

ReactDOM.render(
  <Skeleton
    grid={{ rows: 4, column: 3, gutter: 16 }}
    paragraph={false}
    active
  />,
  document.getElementById('container'),
);
```

## API

### Skeleton

| 属性 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| active | 是否展示动画效果 | 类型boolean默认值false |
| avatar | 是否显示头像占位图 | 类型boolean \|SkeletonAvatarProps默认值false |
| loading | 为true时，显示占位图。反之则直接展示子组件 | 类型boolean |
| paragraph | 是否显示段落占位图 | 类型boolean \|SkeletonParagraphProps默认值true |
| title | 是否显示标题占位图 | 类型boolean \|SkeletonTitleProps默认值true |
| grid | 栅格占位配置 | 类型SkeletonGridProps版本1.4.4 |
| skeletonTitle | 是否显示标题占位图,等同于 title 属性 | 类型boolean默认值true |

### SkeletonAvatarProps

| 属性 | 说明 | 类型/默认值 |
| --- | --- | --- |
| active | 是否展示动画效果，仅在单独使用头像骨架时生效 | 类型boolean默认值false |
| size | 设置头像占位图的大小 | 类型number \|large\|small\|default默认值- |
| shape | 指定头像的形状 | 类型circle\|square默认值- |

### SkeletonTitleProps

| 属性 | 说明 | 类型/默认值 |
| --- | --- | --- |
| width | 设置标题占位图的宽度 | 类型number string默认值- |

### SkeletonParagraphProps

| 属性 | 说明 | 类型/默认值 |
| --- | --- | --- |
| rows | 设置段落占位图的行数 | 类型number默认值- |
| width | 设置段落占位图的宽度，若为数组时则为对应的每行宽度，反之则是最后一行的宽度 | 类型number string Array<number string>默认值- |

### SkeletonButtonProps

| 属性 | 说明 | 类型/默认值 |
| --- | --- | --- |
| active | 是否展示动画效果 | 类型boolean默认值false |
| size | 设置按钮的大小 | 类型large\|small\|default默认值- |
| shape | 指定按钮的形状 | 类型circle\|round\|default默认值- |

### SkeletonInputProps

| 属性 | 说明 | 类型/默认值 |
| --- | --- | --- |
| active | 是否展示动画效果 | 类型boolean默认值false |
| size | 设置按钮的大小 | 类型large\|small\|default默认值- |

### SkeletonGridProps

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| rows | 行数 | 类型number默认值- |
| column | 列数 | 类型number默认值- |
| gutter | 栅格间隔 | 类型number默认值0 |
| xs | <576px展示的列数 | 类型number默认值- |
| sm | ≥576px展示的列数 | 类型number默认值- |
| md | ≥768px展示的列数 | 类型number默认值- |
| lg | ≥992px展示的列数 | 类型number默认值- |
| xl | ≥1200px展示的列数 | 类型number默认值- |
| xxl | ≥1600px展示的列数 | 类型number默认值- |
