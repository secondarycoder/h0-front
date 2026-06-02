---
source: hzero-dev-skill/references/llms.txt
file: CodeArea.md
originalPath: doc\CodeArea.md
---

# CodeArea 代码域

代码编辑器。

## 何时使用

用于输入表单域代码内容，实现对应语言高亮时。

## 代码演示

## 基本使用

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { CodeArea, Switch, Row, Col } from 'choerodon-ui/pro';

const style = { height: 60 };

class App extends React.Component {
  state = { readOnly: true, disabled: true };

  handleChange = (value) => {
    this.setState({ readOnly: value });
  };

  handleDisabledChange = (value) => {
    this.setState({ disabled: value });
  };

  render() {
    const { readOnly, disabled } = this.state;
    return (
      <Row gutter={10}>
        <Col span={8}>
          <CodeArea style={style} themeSwitch="idea" />
        </Col>
        <Col span={8}>
          <CodeArea readOnly={readOnly} style={style} defaultValue="ReadOnly" />
          <Switch onChange={this.handleChange} checked={readOnly}>
            只读
          </Switch>
        </Col>
        <Col span={8}>
          <CodeArea disabled={disabled} style={style} defaultValue="Disabled" />
          <Switch onChange={this.handleDisabledChange} checked={disabled}>
            禁用
          </Switch>
        </Col>
      </Row>
```

## 受控代码框

受控代码框。

```javascript
Controlled Value
```

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { CodeArea } from 'choerodon-ui/pro';

const style = { height: 80 };

class App extends React.Component {
  state = {
    value: 'Controlled Value',
  };

  handleChange = (value) => {
    this.setState({ value });
  };

  render() {
    return (
      <CodeArea
        value={this.state.value}
        style={style}
        onChange={this.handleChange}
      />
    );
  }
}

ReactDOM.render(<App />, document.getElementById('container'));
```

## 数据绑定

```javascript
{
  "compilerOptions": {
    "strictNullChecks": true,
    "moduleResolution": "node",
    "allowSyntheticDefaultImports": true,
    "experimentalDecorators": true,
    "jsx": "preserve",
    "noUnusedParameters": true,
    "noUnusedLocals": true,
    "declaration": true,
    "target": "es6",
    "lib": [
      "dom",
      "dom.iterable",
      "es7",
      "es2017.object"]
  },
  "exclude": [
    "node_modules",
    "lib",
    "es"
  ]
}
```

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { CodeArea, DataSet } from 'choerodon-ui/pro';

const jsonText = `{
  "compilerOptions": {
    "strictNullChecks": true,
    "moduleResolution": "node",
    "allowSyntheticDefaultImports": true,
    "experimentalDecorators": true,
    "jsx": "preserve",
    "noUnusedParameters": true,
    "noUnusedLocals": true,
    "declaration": true,
    "target": "es6",
    "lib": [
      "dom",
      "dom.iterable",
      "es7",
      "es2017.object"]
  },
  "exclude": [
    "node_modules",
    "lib",
    "es"
  ]
}
`;

const style = { height: 550 };

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      { name: 'content', type: 'string', defaultValue: jsonText, required: true, readOnly: true },
    ],
  });

  render() {
    return <CodeArea dataSet={this.ds} name="content" style={style} />;
  }
}

ReactDOM.render(
  <App />,
  document.getElementById('container')
);
```

## 主题

使用不同主题。

```javascript
{
  "compilerOptions": {
    "strictNullChecks": true,
    "moduleResolution": "node",
    "allowSyntheticDefaultImports": true,
    "experimentalDecorators": true,
    "jsx": "preserve",
    "noUnusedParameters": true,
    "noUnusedLocals": true,
    "declaration": true,
    "target": "es6",
    "lib": [
      "dom",
      "dom.iterable",
      "es7",
      "es2017.object"]
  },
  "exclude": [
    "node_modules",
    "lib",
    "es"
  ]
}
```

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { CodeArea, Switch, DataSet } from 'choerodon-ui/pro';
// 这两个主题不是组件内置的主题，需要手动引入
import 'codemirror/theme/eclipse.css';
import 'codemirror/theme/neat.css';
// 引入 javascript lint
import 'choerodon-ui/pro/lib/code-area/lint/javascript';
// 处理 codemirror 的SSR问题， 如无需SSR，请用import代替require;
import 'codemirror/mode/javascript/javascript';
// if (typeof window !== 'undefined') {
//   // 提供对应语言的语法高亮
//   require('codemirror/mode/javascript/javascript');
// }

const jsonText = `{
  "compilerOptions": {
    "strictNullChecks": true,
    "moduleResolution": "node",
    "allowSyntheticDefaultImports": true,
    "experimentalDecorators": true,
    "jsx": "preserve",
    "noUnusedParameters": true,
    "noUnusedLocals": true,
    "declaration": true,
    "target": "es6",
    "lib": [
      "dom",
      "dom.iterable",
      "es7",
      "es2017.object"]
  },
  "exclude": [
    "node_modules",
    "lib",
    "es"
  ]
}
`;

const style = { height: 525 };

const placeholder = `demo:
function example() {
  console.log('xxx');
}`;

class App extends React.Component {
  state = {
    theme: 'neat',
  };

  ds = new DataSet({
```

## Javascript格式化

使用快捷键格式化代码，要传入一个 formatter 对象。默认的格式化快捷键是Alt + F，去格式化快捷键是Alt + R，可以通过属性手动配置。

#### Javascript

```javascript
function getOptions() {
  var options = {
    "compilerOptions": {
      "strictNullChecks": true,
      "moduleResolution": "node",
      "allowSyntheticDefaultImports": true,
      "experimentalDecorators": true,
      "jsx": "preserve",
      "noUnusedParameters": true,
      "noUnusedLocals": true,
      "declaration": true,
      "target": "es6",
      "lib": [
        "dom",
        "dom.iterable",
        "es7",
        "es2017.object"
      ]
    },
    "exclude": [
      "node_modules",
      "lib",
      "es"
    ]
  };

  return options;
}
```

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { CodeArea, DataSet } from 'choerodon-ui/pro';
// 引入格式化器
import JSFormatter from 'choerodon-ui/pro/lib/code-area/formatters/JSFormatter';
// 引入 javascript lint
import 'choerodon-ui/pro/lib/code-area/lint/javascript';
// 处理 codemirror 的SSR问题， 如无需SSR，请用import代替require;
import 'codemirror/mode/javascript/javascript';
// if (typeof window !== 'undefined') {
//   // 提供对应语言的语法高亮
//   require('codemirror/mode/javascript/javascript');
// }

const options = { mode: 'javascript' };

const jsText = `function getOptions() {
  var options = {
    "compilerOptions": {
      "strictNullChecks": true,
      "moduleResolution": "node",
      "allowSyntheticDefaultImports": true,
      "experimentalDecorators": true,
      "jsx": "preserve",
      "noUnusedParameters": true,
      "noUnusedLocals": true,
      "declaration": true,
      "target": "es6",
      "lib": [
        "dom",
        "dom.iterable",
        "es7",
        "es2017.object"
      ]
    },
    "exclude": [
      "node_modules",
      "lib",
      "es"
    ]
  };

  return options;
}
`;

const jsStyle = { height: 500 };

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
```

## JSON格式化

使用快捷键格式化代码，要传入一个 formatter 对象。默认的格式化快捷键是Alt + F，去格式化快捷键是Alt + R，可以通过属性手动配置。

#### JSON

```javascript
{
  "compilerOptions": {
    "strictNullChecks": true,
    "moduleResolution": "node",
    "allowSyntheticDefaultImports": true,
    "experimentalDecorators": true,
    "jsx": "preserve",
    "noUnusedParameters": true,
    "noUnusedLocals": true,
    "declaration": true,
    "target": "es6",
    "lib": [
      "dom",
      "dom.iterable",
      "es7",
      "es2017.object"
    ]
  },
  "exclude": [
    "node_modules",
    "lib",
    "es"
  ]
}
```

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { CodeArea, DataSet } from 'choerodon-ui/pro';
// 引入格式化器
import JSONFormatter from 'choerodon-ui/pro/lib/code-area/formatters/JSONFormatter';
// 引入 json lint
import 'choerodon-ui/pro/lib/code-area/lint/json';
// 处理 codemirror 的SSR问题， 如无需SSR，请用import代替require;
import 'codemirror/mode/javascript/javascript';
// if (typeof window !== 'undefined') {
//   // 提供对应语言的语法高亮
//   require('codemirror/mode/javascript/javascript');
// }

const options = { mode: { name: 'javascript', json: true } };

const jsonText = `{
  "compilerOptions": {
    "strictNullChecks": true,
    "moduleResolution": "node",
    "allowSyntheticDefaultImports": true,
    "experimentalDecorators": true,
    "jsx": "preserve",
    "noUnusedParameters": true,
    "noUnusedLocals": true,
    "declaration": true,
    "target": "es6",
    "lib": [
      "dom",
      "dom.iterable",
      "es7",
      "es2017.object"
    ]
  },
  "exclude": [
    "node_modules",
    "lib",
    "es"
  ]
}
`;

const jsonStyle = { height: 500 };

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      {
        name: 'content',
        type: 'string',
        defaultValue: jsonText,
```

## HTML格式化

使用快捷键格式化代码，要传入一个 formatter 对象。默认的格式化快捷键是Alt + F，去格式化快捷键是Alt + R，可以通过属性手动配置。

#### HTML

```javascript
<div class="demo-wrapper">
    <span id="demo">Demo</span>
</div>
<script>
var demo = document.getElementById('demo');
demo.style.cssText = 'color: red;';
</script>
```

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { CodeArea, DataSet } from 'choerodon-ui/pro';
// 引入格式化器
import HTMLFormatter from 'choerodon-ui/pro/lib/code-area/formatters/HTMLFormatter';
// 引入 html lint
import 'choerodon-ui/pro/lib/code-area/lint/html';
// 处理 codemirror 的SSR问题， 如无需SSR，请用import代替require;
import 'codemirror/mode/htmlmixed/htmlmixed';
// if (typeof window !== 'undefined') {
//   // 提供对应语言的语法高亮
//   require('codemirror/mode/htmlmixed/htmlmixed');
// }

const options = { mode: 'htmlmixed' };

const htmlText = `<div class="demo-wrapper">
    <span id="demo">Demo</span>
</div>
<script>
var demo = document.getElementById('demo');
demo.style.cssText = 'color: red;';
</script>
`;

const htmlStyle = { height: 200 };

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      {
        name: 'content',
        type: 'string',
        defaultValue: htmlText,
        required: true,
      },
```

## YAML格式化

使用快捷键格式化代码，要传入一个 formatter 对象。默认的格式化快捷键是Alt + F，去格式化快捷键是Alt + R，可以通过属性手动配置。

#### YAML

```javascript
YAML:
  - A human-readable data serialization language
  - https://en.wikipedia.org/wiki/YAML
yaml:
  - A complete JavaScript implementation
  - https://www.npmjs.com/package/yaml
```

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { CodeArea, DataSet } from 'choerodon-ui/pro';
// 引入格式化器，注意使用模块的默认导出
import YAMLFormatter from 'choerodon-ui/pro/lib/code-area/formatters/YAMLFormatter';
// 引入 yaml lint
import 'choerodon-ui/pro/lib/code-area/lint/yaml';
// 处理 codemirror 的SSR问题， 如无需SSR，请用import代替require;
import 'codemirror/mode/yaml/yaml';
// if (typeof window !== 'undefined') {
//   // 提供对应语言的语法高亮
//   require('codemirror/mode/yaml/yaml');
// }

const options = { mode: 'yaml' };

const yamlText = `YAML:
  - A human-readable data serialization language
  - https://en.wikipedia.org/wiki/YAML
yaml:
  - A complete JavaScript implementation
  - https://www.npmjs.com/package/yaml
`;

const yamlStyle = { height: 200 };

class App extends React.Component {
  ds = new DataSet({
    autoCreate: true,
    fields: [
      {
        name: 'content',
        type: 'string',
        defaultValue: yamlText,
        required: true,
      },
    ],
```

## 标题

```javascript
{
  "compilerOptions": {
    "strictNullChecks": true,
    "moduleResolution": "node",
    "allowSyntheticDefaultImports": true,
    "experimentalDecorators": true,
    "jsx": "preserve",
    "noUnusedParameters": true,
    "noUnusedLocals": true,
    "declaration": true,
    "target": "es6",
    "lib": [
      "dom",
      "dom.iterable",
      "es7",
      "es2017.object"]
  },
  "exclude": [
    "node_modules",
    "lib",
    "es"
  ]
}
```

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { CodeArea, DataSet } from 'choerodon-ui/pro';
import { Icon } from 'choerodon-ui';
// 处理 codemirror 的SSR问题， 如无需SSR，请用import代替require;
import 'codemirror/mode/javascript/javascript';
// if (typeof window !== 'undefined') {
//   // 提供对应语言的语法高亮
//   require('codemirror/mode/javascript/javascript');
// }

const jsonText = `{
  "compilerOptions": {
    "strictNullChecks": true,
    "moduleResolution": "node",
    "allowSyntheticDefaultImports": true,
    "experimentalDecorators": true,
    "jsx": "preserve",
    "noUnusedParameters": true,
    "noUnusedLocals": true,
    "declaration": true,
    "target": "es6",
    "lib": [
      "dom",
      "dom.iterable",
      "es7",
      "es2017.object"]
  },
  "exclude": [
    "node_modules",
    "lib",
    "es"
  ]
}
`;
const style = { height: 525 };

class App extends React.Component {
  state = {
    hiddenContent: false,
  };

  ds = new DataSet({
    autoCreate: true,
    fields: [
      {
        name: 'content',
        type: 'string',
        defaultValue: jsonText,
        required: true,
      },
    ],
  });
```

## API

### CodeArea

| 属性 | 说明 | 类型/默认值 |
| --- | --- | --- |
| options | 编辑器配置，详见CodeMirror Options | 类型object |
| formatHotKey | 格式化快捷键 | 类型string默认值Alt+F |
| unFormatHotKey | 清除格式化快捷键 | 类型string默认值Alt+R |
| formatter | CodeAreaFormatter类的实例，用于格式化 | 类型CodeAreaFormatter默认值new JSONFormatter() |
| editorDidMount | 在实例挂载前回调函数 | 类型(editor: IInstance, value: string, cb: () => void) void; |
| themeSwitch(1.5.0) | 默认主题切换设置( options 中设置 theme 或者不设置 themeSwitch，则不显示主题切换按钮)。不设置，默认 idea 主题，可选值idea\|material | 类型string |
| title(1.5.0) | 标题 | 类型ReactNode |
| placeholder(1.6.4) | 占位词 | 类型string |
| valueChangeAction(1.6.6) | 触发值变更的动作, 可选值：blurinput | 类型blur |
| wait(1.6.6) | 设置值变更间隔时间，只有在 valueChangeAction 为 input 时起作用 | 类型number默认值- |
| waitType(1.6.6) | 设置值变更间隔类型，只有在 valueChangeAction 为 input 时起作用，可选值：throttledebounce | 类型string默认值debounce |

更多属性请参考FormField。

### 自定义主题

组件内置'neat''idea''material'三个主题，默认'idea'，使用更多主题需要引入对应的样式文件，如下：

```less
// style.less
@import '~codemirror/theme/eclipse.css';
```

或在*.js文件中引用

```js
import 'codemirror/theme/eclipse.css';
```

所有可用主题请参考CodeMirror Themes。

关于 CodeArea 引入主题资源教程请参考CodeArea 引入主题资源。

### 更多编辑器配置项

更多编辑器配置可以直接作为输入属性传递给组件，如下：

```ts
const options = { tabSize: 4, viewportMargin: Infinity };
<CodeArea options={options} />;
```

所有可用的配置项请参考CodeMirror Options。
