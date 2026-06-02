---
source: hzero-dev-skill/references/llms.txt
file: Tag.md
originalPath: doc\Tag.md
---

# Tag 标签

进行标记和分类的小标签。

## 何时使用

- 用于标记事物的属性和维度。
- 进行分类。

## 代码演示

## 基本

基本标签的用法，可以通过添加closable变为可关闭标签。可关闭标签具有onCloseafterClose两个事件。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Tag } from 'choerodon-ui';

function log(e) {
  console.log(e);
}

function preventDefault(e) {
  e.preventDefault();
  console.log('Clicked! But prevent default.');
}

ReactDOM.render(
  <div>
    <Tag>Tag 1</Tag>
    <Tag>
      <a href="https://github.com/choerodon/choerodon-ui">Link</a>
    </Tag>
    <Tag closable onClose={log}>
      Tag 2
    </Tag>
    <Tag closable onClose={preventDefault}>
      Prevent Default
    </Tag>
  </div>,
  document.getElementById('container'),
);
```

## 多彩标签

我们添加了多种预设色彩的标签样式，用作不同场景使用。如果预设值不能满足你的需求，可以设置为具体的色值。

#### Presets:

#### Presets inverse:

#### Custom:

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Tag } from 'choerodon-ui';

ReactDOM.render(
  <div>
    <h4 style={{ marginBottom: 16 }}>Presets:</h4>
    <div>
      <Tag color="pink">pink</Tag>
      <Tag color="magenta">magenta</Tag>
      <Tag color="red">red</Tag>
      <Tag color="volcano">volcano</Tag>
      <Tag color="orange">orange</Tag>
      <Tag color="yellow">yellow</Tag>
      <Tag color="gold">gold</Tag>
      <Tag color="cyan">cyan</Tag>
      <Tag color="lime">lime</Tag>
      <Tag color="green">green</Tag>
      <Tag color="blue">blue</Tag>
      <Tag color="geekblue">geekblue</Tag>
      <Tag color="purple">purple</Tag>
      <Tag color="dark">dark</Tag>
      <Tag color="gray">gray</Tag>
    </div>
    <h4 style={{ marginBottom: 16 }}>Presets inverse:</h4>
    <div>
      <Tag color="pink-inverse">pink-inverse</Tag>
      <Tag color="magenta-inverse">magenta-inverse</Tag>
      <Tag color="red-inverse">red-inverse</Tag>
      <Tag color="volcano-inverse">volcano-inverse</Tag>
      <Tag color="orange-inverse">orange-inverse</Tag>
      <Tag color="yellow-inverse">yellow-inverse</Tag>
      <Tag color="gold-inverse">gold-inverse</Tag>
      <Tag color="cyan-inverse">cyan-inverse</Tag>
      <Tag color="lime-inverse">lime-inverse</Tag>
```

## 动态添加和删除

用数组生成一组标签，可以动态添加和删除，通过监听删除动画结束的事件afterClose实现。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Tag, Input, Tooltip, Icon } from 'choerodon-ui';

class EditableTagGroup extends React.Component {
  state = {
    tags: ['Unremovable', 'Tag 2', 'Tag 3'],
    inputVisible: false,
    inputValue: '',
  };

  handleClose = (removedTag) => {
    const tags = this.state.tags.filter(tag => tag !== removedTag);
    console.log(tags);
    this.setState({ tags });
  }

  showInput = () => {
    this.setState({ inputVisible: true }, () => this.input.focus());
  }

  handleInputChange = (e) => {
    this.setState({ inputValue: e.target.value });
  }

  handleInputConfirm = () => {
    const state = this.state;
    const inputValue = state.inputValue;
```

## 可选择

可通过CheckableTag实现类似 Checkbox 的效果，点击切换选中效果。

该组件为完全受控组件，不支持非受控用法。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Tag } from 'choerodon-ui';

const { CheckableTag } = Tag;

class MyTag extends React.Component {
  state = { checked: true };

  handleChange = checked => {
    this.setState({ checked });
  };

  render() {
    return (
      <CheckableTag {...this.props} checked={this.state.checked} onChange={this.handleChange} />
    );
  }
}

ReactDOM.render(
  <div>
    <MyTag>Tag1</MyTag>
    <MyTag>Tag2</MyTag>
    <MyTag>Tag3</MyTag>
  </div>,
  document.getElementById('container'),
);
```

## 热门标签

选择你感兴趣的话题。

###### Categories:

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Tag } from 'choerodon-ui';

const CheckableTag = Tag.CheckableTag;

const tagsFromServer = ['Movies', 'Books', 'Music', 'Sports'];

class HotTags extends React.Component {
  state = {
    selectedTags: [],
  };

  handleChange(tag, checked) {
    const { selectedTags } = this.state;
    const nextSelectedTags = checked ? [...selectedTags, tag] : selectedTags.filter(t => t !== tag);
    console.log('You are interested in: ', nextSelectedTags);
    this.setState({ selectedTags: nextSelectedTags });
  }

  render() {
    const { selectedTags } = this.state;
    return (
      <div>
        <h6 style={{ marginRight: 8, display: 'inline' }}>Categories:</h6>
        {tagsFromServer.map(tag => (
          <CheckableTag
            key={tag}
```

## API

### Tag

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| afterClose | 关闭动画完成后的回调 | 类型() => void默认值- |
| closable | 标签是否可以关闭 | 类型boolean默认值false |
| color | 标签色 | 类型string默认值- |
| onClose | 关闭时的回调 | 类型(e) => void默认值- |

### Tag.CheckableTag

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| checked | 设置标签的选中状态 | 类型boolean默认值false |
| onChange | 点击标签时触发的回调 | 类型(checked) => void默认值- |
