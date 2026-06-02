---
source: hzero-dev-skill/references/llms.txt
file: Spin.md
originalPath: doc\Spin.md
---

# Spin 加载中

用于页面和区块的加载中状态。

## 何时使用

页面局部处于等待异步数据或正在渲染过程时，合适的加载动效会有效缓解用户的焦虑。Spin 单独使用加载时具有高度，注意布局及样式，避免出现样式问题。

## 代码演示

## 基本用法

一个简单的 loading 状态。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Spin } from 'choerodon-ui/pro';

ReactDOM.render(<Spin />, document.getElementById('container'));
```

## 各种大小

小的用于文本加载，默认用于卡片容器级加载，大的用于页面级加载。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Spin } from 'choerodon-ui/pro';

ReactDOM.render(
  <div>
    <Spin size="small" />
    <Spin />
    <Spin size="large" />
  </div>,
  document.getElementById('container'),
);
```

## 绑定数据源

绑定数据源。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, Form, TextField, NumberField, SelectBox, Switch, Button, Spin } from 'choerodon-ui/pro';

const { Option } = SelectBox;

class App extends React.Component {
 ds = new DataSet({
    primaryKey: 'userid',
    name: 'user',
    autoQuery: true,
    pageSize: 5,
    fields:  [
      {
        name: 'userid',
        type: 'string',
        label: '编号',
        required: true,
      },
      {
        name: 'name',
        type: 'intl',
        label: '姓名',
      },
      {
        name: 'age',
        type: 'number',
        label: '年龄',
        max: 100,
        step: 1,
      },
      {
        name: 'sex',
        type: 'string',
        label: '性别',
        lookupCode: 'HR.EMPLOYEE_GENDER',
        required: true,
      },
      { name: 'enable', type: 'boolean', label: '是否开启' },
    ],
  });
```

## 容器

放入一个容器中，Spin 具有高度，注意布局及样式，避免居中出现问题。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Spin } from 'choerodon-ui/pro';

ReactDOM.render(
  <div className="example">
    <Spin />
  </div>,
  document.getElementById('container'),
);
```

## 卡片加载中

可以直接把内容内嵌到 Spin 中，将现有容器变为加载状态。注意布局及样式，避免居中出现问题。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Spin, Switch } from 'choerodon-ui/pro';
import { Alert } from 'choerodon-ui';

class Card extends React.Component {
  state = { loading: false };

  toggle = (value) => {
    this.setState({ loading: value });
  };

  render() {
    const { loading } = this.state;
    return (
      <div>
        <Spin spinning={loading}>
          <Alert
            message="Alert message title"
            description="Further details about the context of this alert."
            type="info"
          />
        </Spin>
        <div style={{ marginTop: 16 }}>
          Loading state：
          <Switch checked={loading} onChange={this.toggle} />
        </div>
      </div>
    );
  }
}

ReactDOM.render(<Card />, document.getElementById('container'));
```

## 自定义描述文案

自定义描述文案。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Spin } from 'choerodon-ui/pro';
import { Alert } from 'choerodon-ui';

ReactDOM.render(
  <Spin tip="Loading...">
    <Alert
      message="Alert message title"
      description="Further details about the context of this alert."
      type="info"
    />
  </Spin>,
  document.getElementById('container'),
);
```

## 延迟

延迟显示 loading 效果。当 spinning 状态在 delay 时间内结束，则不显示 loading 状态。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Spin, Switch } from 'choerodon-ui/pro';
import { Alert } from 'choerodon-ui';

class Card extends React.Component {
  state = { loading: false };

  toggle = (value) => {
    this.setState({ loading: value });
  };

  render() {
    const { loading } = this.state;
    const container = (
      <Alert
        message="Alert message title"
        description="Further details about the context of this alert."
        type="info"
      />
    );
    return (
      <div>
        <Spin spinning={loading} delay={500}>
          {container}
        </Spin>
        <div style={{ marginTop: 16 }}>
          Loading state：
          <Switch checked={loading} onChange={this.toggle} />
        </div>
      </div>
    );
  }
}
```

## 自定义指示符

使用自定义指示符。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Spin } from 'choerodon-ui/pro';

const c7nIcon = (
  <span className="custom-spin-dot">
    <i />
    <i />
    <i />
    <i />
  </span>
);

ReactDOM.render(
  <div>
    <Spin indicator={c7nIcon} size="small" />
    <Spin indicator={c7nIcon} />
    <Spin indicator={c7nIcon} size="large" />
  </div>,
  document.getElementById('container'),
);
```

## API

### Spin

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| delay | 延迟显示加载效果的时间（防止闪烁） | 类型number (毫秒)默认值- |
| indicator | 加载指示符 | 类型ReactElement默认值- |
| size | 组件大小，可选值为smalldefaultlarge | 类型string默认值'default' |
| spinning | 是否旋转 | 类型boolean默认值true |
| tip | 当作为包裹元素时，可以自定义描述文案 | 类型string默认值- |
| wrapperClassName | 包装器的类属性 | 类型string默认值- |
