---
source: hzero-dev-skill/references/llms.txt
file: Button.md
originalPath: doc\Button.md
---

# Button 按钮

按钮用于开始一个即时操作。

- debounce or throttle
- Tooltip按钮内容
- Block

## 何时使用

标记了一个（或封装一组）操作命令，响应用户点击行为，触发相应的业务逻辑。

## 代码演示

## 按钮展现模式

按钮的展现模式，有flat、raised和link三种，默认为raised。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Button, Row } from 'choerodon-ui/pro';

class App extends React.PureComponent {
  render() {
    return (
      <div>
        <Row>
          <Button>默认raised按钮</Button>
          <Button funcType="flat">flat按钮</Button>
          <Button funcType="raised">raised按钮</Button>
          <Button funcType="link">link按钮</Button>
        </Row>
        <Row style={{ marginTop: '20px' }}>
          <Button color="primary">color="primary"</Button>
          <Button funcType="flat" color="primary">
            color="primary"
          </Button>
          <Button funcType="raised" color="primary">
            color="primary"
          </Button>
          <Button funcType="link" color="primary">
            color="primary"
          </Button>
        </Row>
      </div>
    );
  }
}

ReactDOM.render(<App />, document.getElementById('container'));
```

## 按钮颜色

按钮的颜色，当 funcType 为 flat 时，color 为字体颜色。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Button, Switch } from 'choerodon-ui/pro';

class App extends React.PureComponent {
  state = {
    loading: false,
  };

  handleChange = (value) => this.setState({ loading: value });

  render() {
    const { loading } = this.state;
    return (
      <div>
        <Switch checked={loading} onChange={this.handleChange} value>
          Loading
        </Switch>
        <div>
          <div style={{ margin: '20px 0' }}>
            Background Color(With raised funcType)
          </div>
          <Button loading={loading} color="primary">
            Primary
          </Button>
          <Button loading={loading} color="secondary">
            Secondary
          </Button>
          <Button loading={loading} color="default">
            Default
          </Button>
          <Button loading={loading} color="gray">
            Gray
          </Button>
          <Button loading={loading} color="blue">
            Blue
          </Button>
          <Button loading={loading} color="green">
            Green
          </Button>
```

## 按钮不可选择

添加 disabled 属性即可让按钮处于不可用状态，同时按钮样式也会改变。disabled 默认为 false。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Button } from 'choerodon-ui/pro';

class App extends React.PureComponent {
  render() {
    return (
      <div>
        <Button>默认可选择按钮</Button>
        <Button disabled>disabled 按钮</Button>
        <Button color="primary" disabled>
          disabled + color:primary按钮
        </Button>
      </div>
    );
  }
}

ReactDOM.render(<App />, document.getElementById('container'));
```

## 图标按钮

当需要在 Button 内嵌入 Icon 时，可以设置 icon 属性，或者直接在 Button 内使用 Icon 组件。如果想控制 Icon 具体的位置，只能直接使用 Icon 组件，而非 icon 属性。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Row, Col, Divider } from 'choerodon-ui';
import { Button, Icon } from 'choerodon-ui/pro';

class App extends React.PureComponent {
  render() {
    return (
      <div>
        <Divider orientation="left">funcType="raised"</Divider>
        <Row>
          <Col span={12}>
            <em>icon="save" & children - false</em> &nbsp;{' '}
            <Button icon="save">{false}</Button>
          </Col>
          <Col span={12}>
            <em>children - Icon type="sync"</em> &nbsp;{' '}
            <Button>
              <Icon type="sync" />
            </Button>
          </Col>
        </Row>
        <Divider orientation="left">funcType="flat"</Divider>
        <Row>
          <Col span={12}>
            <em>color="primary" & icon="save" & children - 保存</em> &nbsp;
            <Button funcType="flat" color="primary" icon="save">
              保存
            </Button>
          </Col>
          <Col span={12}>
            <em>icon="sync"</em> &nbsp; <Button funcType="flat" icon="sync" />
          </Col>
        </Row>
        <Row>
          <Col span={12}>
            <em>color="primary" & icon="search"</em> &nbsp;{' '}
            <Button funcType="flat" icon="search" color="primary" />
          </Col>
          <Col span={12}>
```

## 图标加载中

添加 loading 属性即可让按钮处于加载状态。关联数据源，ds loading 状态关联按钮加载状态。最后一个按钮演示点击后进入加载状态。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Button } from 'choerodon-ui/pro';
import { runInAction } from 'mobx';

class App extends React.Component {
  ds = new DataSet();

  state = {
    loading: true,
  };

  componentWillMount() {
    runInAction(() => {
      this.ds.status = 'submitting';
    });
  }

  handleClick = () => {
    this.setState({ loading: !this.state.loading });
    return new Promise((resolve) => setTimeout(resolve, 1000));
  };

  render() {
    return (
      <div>
        <Button icon="save" loading={this.state.loading}>
          保存
```

## 超链接按钮

超链接按钮，配置 href、target 超链接相关属性。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Button } from 'choerodon-ui/pro';

ReactDOM.render(
  <div>
    <Button href="https://choerodon.io" target="_blank">跳转按钮</Button>
    <Button funcType="flat" href="https://choerodon.io" target="_blank">跳转按钮</Button>
    <Button funcType="flat" href="https://choerodon.io" target="_blank" icon="link" />
  </div>,
  document.getElementById('container')
);
```

## 按钮节流

按钮点击节流、防抖，可用于避免频繁触发按钮事件，优化性能和调用频率。注意，该类型按钮事件无法冒泡。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Button } from 'choerodon-ui/pro';

class App extends React.Component {
  state = {
    num: 0,
  };

  handleClick = e => {
    e.stopPropagation();
    this.setState({
      num: this.state.num + 1,
    });
  };

  handleBubbleClick = () => {
    console.log('bubble click');
  };

  render() {
    return (
      <div onClick={this.handleBubbleClick}>
        <Button onClick={this.handleClick} wait={1000} waitType="throttle">
          节流按钮{this.state.num}
        </Button>
        <Button onClick={this.handleClick} wait={1000} waitType="debounce">
          去抖按钮{this.state.num}
```

## 按钮文字气泡

使用 Tooltip 来显示按钮内容，可用于内容超长或自定义禁用状态提示语场景。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Button, Tooltip } from 'choerodon-ui/pro';

const App = () => {
  const [flag, setFlag] = React.useState(true);
  const handleClick = React.useCallback(() => setFlag(!flag), [flag]);
  const overflowStyle = React.useMemo(
    () => ({
      maxWidth: 100,
      overflow: 'hidden',
      textOverflow: 'ellipsis',
      whiteSpace: 'nowrap',
    }),
    [],
  );
  return (
    <>
      <div style={{ marginBottom: 20 }}>基础文字气泡</div>
      <Tooltip title="外部包裹tooltip" placement="bottom">
        <Button tooltip="always" disabled>
          始终显示气泡的按钮
        </Button>
      </Tooltip>
      <Button
        tooltip="overflow"
        style={flag ? overflowStyle : undefined}
        onClick={handleClick}
      >
        内容超长时显示气泡&lt;点击改变样式&gt;
      </Button>
      <Button
```

## Block 按钮

块级元素方式展示，用于需要宽度全填充的场景。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Button } from 'choerodon-ui/pro';

class App extends React.PureComponent {
  render() {
    return (
      <div>
        <Button funcType="flat" color="primary" block>
          flat按钮
        </Button>
        <Button funcType="raised" color="primary" block>
          raised按钮
        </Button>
        <Button funcType="link" color="primary" block>
          link按钮
        </Button>
      </div>
    );
  }
}

ReactDOM.render(<App />, document.getElementById('container'));
```

## API

按钮的属性说明如下：

| 属性 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| type | 设置按钮类型，可选值为 button \| submit \| reset | 类型string默认值button |
| color | 设置按钮颜色风格，可选值为 default \| primary \| secondary \| blue \| yellow \| red \| dark \| green \| purple | 类型string默认值default |
| funcType | 设置按钮展现模式，可选值为 flat \| raised \| link | 类型string默认值raised |
| loading | 设置按钮是否是加载状态 | 类型boolean默认值false |
| icon | 设置按钮图标 | 类型string |
| href | 点击跳转的地址，指定此属性 button 的行为和 a 链接一致 | 类型string |
| target | 相当于 a 链接的 target 属性，href 存在时生效 | 类型string |
| wait | 设置按钮点击间隔时间 | 类型number |
| waitType | 设置按钮点击间隔类型，可选值： throttle \| debounce | 类型string默认值throttle |
| onClick | 点击按钮时的回调, 当回调返回值为 Promise，则会出现 loading 状态直到 Promise 的状态不为 pending | 类型(e) => void默认值Promise |
| block | 块级按钮 | 类型boolean默认值false版本1.4.4 |
| tooltip | 用 Tooltip 显示单元格内容。可选值nonealwaysoverflow或 [always\|overflow, 文字提示配置属性对象] | 类型string [string, object]默认值globalConfig.tooltip版本1.5.0-beta.0（Tooltip 基础） 1.5.7（Tooltip 属性拓展） |

更多属性请参考ViewComponent。
