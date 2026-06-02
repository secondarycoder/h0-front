---
source: hzero-dev-skill/references/llms.txt
file: Typography.md
originalPath: doc\Typography.md
---

# Typography 排版

文本的基本格式。

- 可关联数据源 DataSet 展示
- 提供可点击和可复制等额外的交互能力

## 何时使用

- 当需要展示标题、段落、列表内容时使用，如文章/博客/日志的文本样式。
- 当需要一列基于文本的基础操作时，如拷贝/省略等。

## 代码演示

## 基础

展示文档样例。

# Introduction

## Guidelines and Resources

- Principles
- Patterns
- Resource Download

# 介绍

## 设计资源

- 设计原则
- 主题切换
- 定制主题

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Typography } from 'choerodon-ui/pro';

const { Title, Paragraph, Text, Link } = Typography;

const blockContent = `自汉得宣布开源以来，Choerodon猪齿鱼已被上千个组织所使用，帮助企业完成软件的生命周期管理，从而更快、更频繁地交付更稳定的软件。经过一千一百多天的奋战，2021年06月30日，Choerodon猪齿鱼迎来了1.0先行版正式发布，标志着Choerodon猪齿鱼走向的成熟和稳定，欢迎各位升级体验。`;

ReactDOM.render(
  <Typography>
    <Title>Introduction</Title>
    <Paragraph>
      In the process of internal desktop applications development, many
      different design specs and implementations would be involved, which might
      cause designers and developers difficulties and duplication and reduce the
      efficiency of development.
    </Paragraph>
    <Paragraph>
      After massive project practice and summaries, Choerodon-ui Design, a
      design language for background applications, is refined by Choerodon-ui
      UED Team, which aims to{' '}
      <Text strong>
        uniform the user interface specs for internal background projects, lower
        the unnecessary cost of design differences and implementation and
        liberate the resources of design and front-end development
      </Text>
      .
    </Paragraph>
    <Title level={2}>Guidelines and Resources</Title>
    <Paragraph>
      We supply a series of design principles, practical patterns and high
      quality design resources (<Text code>Sketch</Text> and{' '}
      <Text code>Axure</Text>), to help people create their product prototypes
      beautifully and efficiently.
    </Paragraph>

    <Paragraph>
      <ul>
        <li>
          <Link href="https://open-hand.gitee.io/choerodon-ui/zh/docs/other/introduce">
            Principles
          </Link>
        </li>
        <li>
          <Link href="https://open-hand.gitee.io/choerodon-ui/zh/docs/other/ued-theme">
            Patterns
          </Link>
        </li>
        <li>
          <Link href="https://open-hand.gitee.io/choerodon-ui/zh/docs/other/customize-theme">
            Resource Download
          </Link>
        </li>
      </ul>
    </Paragraph>

    <Paragraph>
      Press <Text keyboard>Esc</Text> to exit...
    </Paragraph>

    <br />

    <Title>介绍</Title>
    <Paragraph>
      自汉得宣布开源以来，Choerodon猪齿鱼已被上千个组织所使用，帮助企业完成软件的生命周期管理，从而更快、更频繁地交付更稳定的软件。经过一千一百多天的奋战，2021年06月30日，Choerodon猪齿鱼迎来了1.0先行版正式发布，标志着Choerodon猪齿鱼走向的成熟和稳定，欢迎各位升级体验。
    </Paragraph>
    <Paragraph>
      拥有开箱即用的高质量 React
      组件，全链路开发和设计工具体系，帮助企业级中后台产品提升开发效率。自V
      0.1.0就开始支撑Choerodon猪齿鱼的前端组件，并在2021年2月4日发布稳定开发正式版
      V
      1.0，支持平滑升级，目前除了Choerodon猪齿鱼还支撑着HZERO、飞搭等产品的前端组件。
      Choerodon-ui 基于<Text mark>『DataSet』和『抽象组件』</Text>
      的设计，通过模块化的解决方案，降低冗余的生产成本，让设计者专注于
      <Text strong>更好的用户体验</Text>。
    </Paragraph>
    <Title level={2}>设计资源</Title>
    <Paragraph>
      我们提供完善的设计原则、最佳实践和设计资源文件（<Text code>Sketch</Text>{' '}
      和<Text code>Axure</Text>），来帮助业务快速设计出高质量的产品原型。
```

## 标题组件

各种标题展示。

# h1. Choerodon-ui

## h2. Choerodon-ui

### h3. Choerodon-ui

#### h4. Choerodon-ui

##### h5. Choerodon-ui

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Typography } from 'choerodon-ui/pro';

const { Title } = Typography;

ReactDOM.render(
  <>
    <Title>h1. Choerodon-ui</Title>
    <Title level={2}>h2. Choerodon-ui</Title>
    <Title level={3}>h3. Choerodon-ui</Title>
    <Title level={4}>h4. Choerodon-ui</Title>
    <Title level={5}>h5. Choerodon-ui</Title>
  </>,
  document.getElementById('container'),
);
```

## 文本与超链接组件

内置不同样式的文本以及超链接组件。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Typography } from 'choerodon-ui/pro';

const { Text, Link } = Typography;

ReactDOM.render(
  <main style={{ display: 'flex', flexDirection: 'column' }}>
    <Text>Choerodon-ui (default)</Text>
    <Text type="secondary">Choerodon-ui (secondary)</Text>
    <Text type="success">Choerodon-ui (success)</Text>
    <Text type="warning">Choerodon-ui (warning)</Text>
    <Text type="danger">Choerodon-ui (danger)</Text>
    <Text disabled>Choerodon-ui (disabled)</Text>
    <Text mark>Choerodon-ui (mark)</Text>
    <Text code>Choerodon-ui (code)</Text>
    <Text keyboard>Choerodon-ui (keyboard)</Text>
    <Text underline>Choerodon-ui (underline)</Text>
    <Text delete>Choerodon-ui (delete)</Text>
    <Text strong>Choerodon-ui (strong)</Text>
    <Text italic>Choerodon-ui (italic)</Text>
    <Link href="https://open-hand.gitee.io/choerodon-ui/zh" target="_blank">
      Choerodon-ui (Link)
    </Link>
  </main>,
  document.getElementById('container'),
);
```

## 绑定数据源

可以绑定数据源在 Form 表单下展示

# 非 Form 下使用

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Typography, DataSet, Form } from 'choerodon-ui/pro';

const { Text, Link, Title, Paragraph } = Typography;

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      { name: 'title0', type: 'string', defaultValue: '非 Form 下使用' },
      {
        name: 'text0',
        type: 'string',
        defaultValue: '这个不在 Form 下的绑定数据源显示',
      },
      { name: 'link0', type: 'string', defaultValue: 'choerodon-ui' },
      {
        name: 'paragraph0',
        type: 'string',
        defaultValue: '这是一段不在 Form 表单下的段落展示。',
      },

      { name: 'title1', type: 'string', defaultValue: 'Introduce' },
      {
        name: 'title2',
        type: 'string',
        defaultValue: 'This is my personal profile',
      },
      {
        name: 'name',
        label: '姓名',
        type: 'string',
        defaultValue: 'LeBron James',
      },
      { name: 'age', label: '年龄', type: 'string', defaultValue: '28' },
      { name: 'sex', label: '性别', type: 'string', defaultValue: 'Male' },
      {
        name: 'habbit',
        label: '爱好',
        type: 'string',
        defaultValue: 'Basketball, rugby and Dancing',
      },
      {
        name: 'website',
        label: '网站',
        type: 'string',
        defaultValue: 'choerodon-ui',
      },
      {
        name: 'introduce',
        label: '个人经历',
        type: 'string',
        defaultValue:
          'Extensive business experience including accounting firms,legal firms,financial firms,insurance companies,transportation companies,medical environments,government agencies and non-profit groups',
      },
    ],
  });
```

## 可交互

提供可点击和可复制等额外的交互能力。

# h1. Choerodon-ui

## h2. Choerodon-ui

### h3. Choerodon-ui

#### h4. Choerodon-ui

##### h5. Choerodon-ui

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Typography } from 'choerodon-ui/pro';
import { Icon } from 'choerodon-ui';

const { Paragraph } = Typography;

const Demo = () => {
  const customIconStr = 'Custom icon and replace tooltip text.';
  const clickTriggerStr = 'Text or icon as trigger - click to start.';
  const customEnterIconStr = ' text with a custom enter icon in field.';
  const noEnterIconStr = 'table text with no enter icon in field.';
  const hideTooltipStr = 'Hide tooltip.';
  const lengthLimitedStr = 'This is text with limited length.';

  return (
    <>
      <Paragraph copyable>{customIconStr}</Paragraph>
      <Paragraph copyable>{clickTriggerStr}</Paragraph>
      <Paragraph copyable>{customEnterIconStr}</Paragraph>
      <Paragraph copyable>{noEnterIconStr}</Paragraph>
      <Paragraph copyable>{hideTooltipStr}</Paragraph>
      <Paragraph copyable>{lengthLimitedStr}</Paragraph>
      <Typography.Title copyable level={1} style={{ margin: 0 }}>
        h1. Choerodon-ui
      </Typography.Title>
      <Typography.Title copyable level={2} style={{ margin: 0 }}>
        h2. Choerodon-ui
      </Typography.Title>
      <Typography.Title copyable level={3} style={{ margin: 0 }}>
        h3. Choerodon-ui
      </Typography.Title>
      <Typography.Title copyable level={4} style={{ margin: 0 }}>
        h4. Choerodon-ui
      </Typography.Title>
      <Typography.Title copyable level={5} style={{ margin: 0 }}>
        h5. Choerodon-ui
      </Typography.Title>
      <br />
      <Paragraph copyable>This is a copyable text.</Paragraph>
      <Paragraph copyable={{ text: 'Hello, Choerodon-ui!' }}>
        Replace copy text.
      </Paragraph>
      <Paragraph
        copyable={{
          icon: [
            <Icon type="face_retouching_natural" key={1} />,
            <Icon type="face_retouching_off" key={2} />,
          ],
```

## 标题与段落

展示不同级别的标题。

# Introduction

## Guidelines and Resources

- Principles
- Patterns
- Resource Download

# 介绍

## 设计资源

- 设计原则
- 主题切换
- 定制主题

- I am an unordered item
- I am an unordered item with an ordered sublistI am orderedI am unordered

- Ordered list item with unordered sublistI am unordered!I am also unordered!

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Typography } from 'choerodon-ui/pro';

const { Title, Paragraph, Text } = Typography;

ReactDOM.render(
  <>
    <Title>Introduction</Title>
    <Paragraph>
      In the process of internal desktop applications development, many
      different design specs and implementations would be involved, which might
      cause designers and developers difficulties and duplication and reduce the
      efficiency of development.
    </Paragraph>
    <Paragraph>
      After massive project practice and summaries, Choerodon-ui, a design
      language for background applications, is refined by Choerodon-ui UED Team,
      which aims to
      <Text strong>
        uniform the user interface specs for internal background projects, lower
        the unnecessary cost of design differences and implementation and
        liberate the resources of design and front-end development
      </Text>
      .
    </Paragraph>
    <Title level={2}>Guidelines and Resources</Title>
    <Paragraph>
      We supply a series of design principles, practical patterns and high
      quality design resources (<Text code>Sketch</Text> and{' '}
      <Text code>Axure</Text>), to help people create their product prototypes
      beautifully and efficiently.
    </Paragraph>

    <Paragraph>
      <ul>
        <li>
          <a href="https://open-hand.gitee.io/choerodon-ui/zh/docs/other/introduce">
            Principles
          </a>
        </li>
        <li>
          <a href="https://open-hand.gitee.io/choerodon-ui/zh/docs/other/ued-theme">
            Patterns
          </a>
        </li>
        <li>
          <a href="https://open-hand.gitee.io/choerodon-ui/zh/docs/other/customize-theme">
            Resource Download
          </a>
        </li>
      </ul>
    </Paragraph>

    <Title id="intro">介绍</Title>
    <Paragraph>
      自汉得宣布开源以来，Choerodon猪齿鱼已被上千个组织所使用，帮助企业完成软件的生命周期管理，从而更快、更频繁地交付更稳定的软件。经过一千一百多天的奋战，2021年06月30日，Choerodon猪齿鱼迎来了1.0先行版正式发布，标志着Choerodon猪齿鱼走向的成熟和稳定，欢迎各位升级体验。
    </Paragraph>
    <Paragraph>
      随着商业化的趋势，越来越多的企业级产品对更好的用户体验有了进一步的要求。带着这样的一个终极目标，我们（组件库开发人员）经过大量的项目实践和总结，逐步打磨出一个服务于企业级产品的设计体系
      Choerodon-ui。基于<Text mark>『DataSet』和『抽象组件』</Text>
      的设计，通过模块化的解决方案，降低冗余的生产成本，让设计者专注于
      <Text strong>更好的用户体验</Text>。
    </Paragraph>
    <Title level={2}>设计资源</Title>
    <Paragraph>
      我们提供完善的设计原则、最佳实践和设计资源文件（<Text code>Sketch</Text>{' '}
      和<Text code>Axure</Text>），来帮助业务快速设计出高质量的产品原型。
    </Paragraph>

    <Paragraph>
      <ul>
        <li>
          <a href="https://open-hand.gitee.io/choerodon-ui/zh/docs/other/introduce">
```

## 省略号

多行文本省略。你可以通过 tooltip 属性配置省略展示内容，大量文本时推荐优先使用 expandable。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Typography, Switch } from 'choerodon-ui/pro';

const { Paragraph, Text } = Typography;

const Demo = () => {
  const [ellipsis, setEllipsis] = React.useState(true);

  return (
    <>
      <Switch
        checked={ellipsis}
        onChange={() => {
          setEllipsis(!ellipsis);
        }}
      />

      <Paragraph ellipsis={ellipsis}>
        Choerodon-ui, a design language for background applications, is refined
        by UED Team. Choerodon-ui Design, a design language for background
        applications, is refined by Choerodon-ui UED Team. Choerodon-ui Design,
        a design language for background applications, is refined by
        Choerodon-ui UED Team. Choerodon-ui Design, a design language for
        background applications, is refined by Choerodon-ui UED Team.
        Choerodon-ui Design, a design language for background applications, is
        refined by Choerodon-ui UED Team. Choerodon-ui Design, a design language
        for background applications, is refined by Choerodon-ui UED Team.
      </Paragraph>

      <Paragraph
        ellipsis={
          ellipsis ? { rows: 2, expandable: true, symbol: 'more' } : false
        }
      >
        Choerodon-ui, a design language for background applications, is refined
        by Choerodon-ui UED Team. Choerodon-ui Design, a design language for
```

## 中间省略号

使用 ellipsis={{ suffix: ... }} 可以封装一个从中间省略内容的组件，适合于需要保留文本末位特征的内容。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Typography } from 'choerodon-ui/pro';

const { Text } = Typography;

const EllipsisMiddle = ({ suffixCount, children }) => {
  const start = children.slice(0, children.length - suffixCount).trim();
  const suffix = children.slice(-suffixCount).trim();
  return (
    <Text style={{ maxWidth: '100%' }} ellipsis={{ suffix }} name="textName">
      {start}
    </Text>
  );
};

ReactDOM.render(
  <EllipsisMiddle suffixCount={12}>
    In the process of internal desktop applications development, many different
    design specs and implementations would be involved, which might cause
    designers and developers difficulties and duplication and reduce the
    efficiency of development.
  </EllipsisMiddle>,
  document.getElementById('container'),
);
```

## 后缀

添加后缀的省略。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Typography, Range } from 'choerodon-ui/pro';

const { Paragraph } = Typography;

class Demo extends React.Component {
  state = {
    rows: 1,
  };

  onChange = (rows) => {
    this.setState({ rows });
  };

  render() {
    const { rows } = this.state;
    const article =
      "To be, or not to be, that is a question: Whether it is nobler in the mind to suffer. The slings and arrows of outrageous fortune Or to take arms against a sea of troubles, And by opposing end them? To die: to sleep; No more; and by a sleep to say we end The heart-ache and the thousand natural shocks That flesh is heir to, 'tis a consummation Devoutly to be wish'd. To die, to sleep To sleep- perchance to dream: ay, there's the rub! For in that sleep of death what dreams may come When we have shuffled off this mortal coil, Must give us pause. There 's the respect That makes calamity of so long life";
    return (
      <>
        <div style={{ height: 50 }}>
          <Range value={rows} min={1} max={10} onChange={this.onChange} />
        </div>
        <br />
        <Paragraph
          ellipsis={{
            rows,
            expandable: true,
            suffix: '--William Shakespeare',
            onEllipsis: (ellipsis) => {
              console.log('Ellipsis changed:', ellipsis);
            },
          }}
          title={`${article}--William Shakespeare`}
        >
          {article}
```

## API

### Typography.Text

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| code | 添加代码样式 | 类型boolean默认值false |
| copyable | 是否可拷贝，为对象时可进行各种自定义 | 类型boolean \|copyable默认值false |
| delete | 添加删除线样式 | 类型boolean默认值false |
| disabled | 禁用文本 | 类型boolean默认值false |
| ellipsis | 自动溢出省略，为对象时不能设置省略行数、是否可展开、onExpand 展开事件 | 类型boolean \|ellipsis默认值false |
| keyboard | 添加键盘样式 | 类型boolean默认值false |
| mark | 添加标记样式 | 类型boolean默认值false |
| onClick | 点击 Text 时的回调 | 类型(event) => void默认值- |
| strong | 是否加粗 | 类型boolean默认值false |
| italic | 是否斜体 | 类型boolean默认值false |
| type | 文本类型 | 类型secondary\|success\|warning\|danger默认值- |
| underline | 添加下划线样式 | 类型boolean默认值false |

### Typography.Title

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| code | 添加代码样式 | 类型boolean默认值false |
| copyable | 是否可拷贝，为对象时可进行各种自定义 | 类型boolean \|copyable默认值false |
| delete | 添加删除线样式 | 类型boolean默认值false |
| disabled | 禁用文本 | 类型boolean默认值false |
| ellipsis | 自动溢出省略，为对象时可设置省略行数、是否可展开、添加后缀等 | 类型boolean \|ellipsis默认值false |
| level | 重要程度，相当于h1、h2、h3、h4、h5 | 类型number: 1, 2, 3, 4, 5默认值1 |
| mark | 添加标记样式 | 类型boolean默认值false |
| onClick | 点击 Title 时的回调 | 类型(event) => void默认值- |
| italic | 是否斜体 | 类型boolean默认值false |
| type | 文本类型 | 类型secondary\|success\|warning\|danger默认值- |
| underline | 添加下划线样式 | 类型boolean默认值false |

### Typography.Paragraph

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| code | 添加代码样式 | 类型boolean默认值false |
| copyable | 是否可拷贝，为对象时可进行各种自定义 | 类型boolean \|copyable默认值false |
| delete | 添加删除线样式 | 类型boolean默认值false |
| disabled | 禁用文本 | 类型boolean默认值false |
| ellipsis | 自动溢出省略，为对象时可设置省略行数、是否可展开、添加后缀等 | 类型boolean \|ellipsis默认值false |
| mark | 添加标记样式 | 类型boolean默认值false |
| onClick | 点击 Paragraph 时的回调 | 类型(event) => void默认值- |
| strong | 是否加粗 | 类型boolean默认值false |
| italic | 是否斜体 | 类型boolean默认值false |
| type | 文本类型 | 类型secondary\|success\|warning\|danger默认值- |
| underline | 添加下划线样式 | 类型boolean默认值false |

### copyable

```text
{
  text: string,
  onCopy: function,
  icon: ReactNode,
  tooltips: false | [ReactNode, ReactNode],
}
```

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| icon | 自定义拷贝图标：[默认图标, 拷贝后的图标] | 类型[ReactNode, ReactNode]默认值- |
| text | 拷贝到剪切板里的文本 | 类型string默认值- |
| tooltips | 自定义提示文案，为 false 时隐藏文案 | 类型[ReactNode, ReactNode]默认值[复制,复制成功] |
| onCopy | 拷贝成功的回调函数 | 类型function默认值- |

### ellipsis

```text
{
  rows: number,
  expandable: boolean,
  suffix: string,
  symbol: ReactNode,
  tooltip: boolean | ReactNode,
  onExpand: function(event),
  onEllipsis: function(ellipsis),
}
```

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| expandable | 是否可展开 | 类型boolean默认值- |
| rows | 最多显示的行数 | 类型number默认值- |
| suffix | 自定义省略内容后缀 | 类型string默认值- |
| symbol | 自定义展开描述文案 | 类型ReactNode默认值展开 |
| tooltip | 省略时，展示提示信息 | 类型boolean ReactNode默认值- |
| onEllipsis | 触发省略时的回调 | 类型function(ellipsis)默认值- |
| onExpand | 点击展开时的回调 | 类型function(event)默认值- |

更多属性请参考FormField。
