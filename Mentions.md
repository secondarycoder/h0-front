---
source: hzero-dev-skill/references/llms.txt
file: Mentions.md
originalPath: doc\Mentions.md
---

# Mentions 提及

## 何时使用

用于在输入中提及某人或某事，常用于发布、聊天或评论功能。

1.5.2 版本新增组件。

## 代码演示

## 基本使用

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Mentions } from 'choerodon-ui/pro';

const { Option, getMentions } = Mentions;

function onChange(value) {
  console.log('Change:', value);

  console.log('getMentions: ', value && getMentions(value));
}

function onSelect(option, mentionsKey) {
  console.log('select:', option, 'mentionsKey:', mentionsKey);
}

ReactDOM.render(
  <Mentions
    style={{ width: '100%' }}
    onChange={onChange}
    onSelect={onSelect}
    defaultValue="@mike"
  >
    <Option value="mike">mike</Option>
    <Option value="jason">jason</Option>
    <Option value="Kevin">Kevin</Option>
  </Mentions>,
  document.getElementById('container'),
```

## 异步加载

匹配内容列表为异步返回时。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Mentions } from 'choerodon-ui/pro';
import { debounce } from 'lodash';

const { Option } = Mentions;

class AsyncMention extends React.Component {
  constructor() {
    super();

    this.loadGithubUsers = debounce(this.loadGithubUsers, 800);
  }

  state = {
    search: '',
    loading: false,
    users: [],
  };

  onSearch = (search) => {
    this.setState({ search, loading: !!search, users: [] });
    console.log('Search:', search);
    this.loadGithubUsers(search);
  };

  loadGithubUsers(key) {
    if (!key) {
```

## 自定义触发字符

通过mentionsKey属性自定义触发字符。默认为@, 可以定义为数组。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Mentions } from 'choerodon-ui/pro';

const { Option } = Mentions;

const MOCK_DATA = {
  '@': ['mike', 'jason', 'Kevin'],
  '#': ['1.0', '2.0', '3.0'],
};

class App extends React.Component {
  state = {
    mentionsKey: '@',
  };

  onSearch = (_, mentionsKey) => {
    this.setState({ mentionsKey });
  };

  render() {
    const { mentionsKey } = this.state;

    return (
      <Mentions
        style={{ width: '100%' }}
        placeholder="input @ to mention people, # to mention tag"
        mentionsKey={['@', '#']}
```

## 无效或只读

通过disabled属性设置是否生效。通过readOnly属性设置是否只读。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Mentions } from 'choerodon-ui/pro';

const { Option } = Mentions;

function getOptions() {
  return ['mike', 'jason', 'Kevin'].map((value) => (
    <Option key={value} value={value}>
      {value}
    </Option>
  ));
}

function App() {
  return (
    <>
      <div style={{ marginBottom: 10 }}>
        <Mentions
          style={{ width: '100%' }}
          placeholder="this is disabled Mentions"
          disabled
        >
          {getOptions()}
        </Mentions>
      </div>
      <Mentions
        style={{ width: '100%' }}
        placeholder="this is readOnly Mentions"
        readOnly
      >
        {getOptions()}
```

## 向上展开

向上展开建议。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Mentions } from 'choerodon-ui/pro';

const { Option } = Mentions;

ReactDOM.render(
  <Mentions style={{ width: '100%' }} placement="top">
    <Option value="mike">mike</Option>
    <Option value="jason">jason</Option>
    <Option value="Kevin">Kevin</Option>
  </Mentions>,
  document.getElementById('container'),
);
```

## 自动大小

自适应内容高度。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Mentions } from 'choerodon-ui/pro';

const { Option } = Mentions;

ReactDOM.render(
  <Mentions autoSize style={{ width: '100%' }}>
    <Option value="mike">mike</Option>
    <Option value="jason">jason</Option>
    <Option value="Kevin">Kevin</Option>
  </Mentions>,
  document.getElementById('container'),
);
```

## 受控模式

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Mentions } from 'choerodon-ui/pro';

const { Option, getMentions } = Mentions;

class App extends React.Component {
  state = {
    value: '@mike',
  };

  handleChange = (editorState) => {
    console.log(
      'getMentions: ',
      editorState && getMentions(editorState, { mentionsKey: '@', split: ' ' }),
    );

    this.setState({
      value: editorState,
    });
  };

  render() {
    const { value } = this.state;
    return (
      <Mentions
        style={{ width: '100%' }}
        onChange={this.handleChange}
```

## API

```jsx
<Mentions onChange={onChange}>
  <Mentions.Option value="sample">Sample</Mentions.Option>
</Mentions>
```

### Mentions API

| API | 说明 | 类型 |
| --- | --- | --- |
| getMentions | 根据输入值解析提及人的列表信息 | 类型Function(value: string, config?: mentionsKey?: string string[], split?: }): mentionsKey: value: }[] |

### Mentions

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| notFoundContent | 当下拉列表为空时显示的内容 | 类型ReactNode默认值无匹配结果。 |
| split | 设置选中项前后分隔符 | 类型string默认值' |
| transitionName | 动画名称，可选值：zoomfadeslide-upslide-downslide-leftslide-rightswingmove | 类型string |
| placement | 弹出层展示位置 | 类型top\|bottom |
| mentionsKey | 设置触发关键字 | 类型string string[]默认值@ |
| filterOption | 自定义过滤逻辑 | 类型false (input: string, option: OptionProps) => boolean |
| validateSearch | 自定义触发验证逻辑 | 类型(text: string, props: MentionsProps) => void |
| onSelect | 选择选项时触发 | 类型(option: OptionProps, mentionsKey: string) => void |
| onSearch | 搜索时触发 | 类型(text: string, mentionsKey: string) => void |
| getPopupContainer | 指定建议框挂载的 HTML 节点 | 类型(triggerNode: Element) => HTMLElement |
| loading | 是否正在加载选项 | 类型boolean |

### Option

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| value | 选择时填充的值 | 类型string |
| key | 唯一值 | 类型string |
| disabled | 是否禁用 | 类型boolean |
| children | 选项内容 | 类型ReactNode |
| className | 选项类名 | 类型string |
| style | 选项样式 | 类型CSSProperties |

更多属性请参考TextArea。
