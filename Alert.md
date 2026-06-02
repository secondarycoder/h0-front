---
source: hzero-dev-skill/references/llms.txt
file: Alert.md
originalPath: doc\Alert.md
---

# Alert 警告提示

警告提示，展现需要关注的信息。

## 何时使用

- 当某个页面需要向用户显示警告的信息时。
- 非浮层的静态展现形式，始终展现，不会自动消失，用户可以点击关闭。

## 代码演示

## 基本

最简单的用法，适用于简短的警告提示。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Alert } from 'choerodon-ui';

ReactDOM.render(
  <Alert message="Success Text" type="success" />,
  document.getElementById('container'));
```

## 四种样式

共有四种样式success、info、warning、error。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Alert } from 'choerodon-ui';

ReactDOM.render(
  <div>
    <Alert style={{ margin: '4px' }} message="Success Text" type="success" />
    <Alert style={{ margin: '4px' }} message="Info Text" type="info" />
    <Alert style={{ margin: '4px' }} message="Warning Text" type="warning" />
    <Alert style={{ margin: '4px' }} message="Error Text" type="error" />
  </div>,
  document.getElementById('container'),
);
```

## 可关闭的警告提示

显示关闭按钮，点击可关闭警告提示。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Alert } from 'choerodon-ui';

const onClose = function (e) {
  console.log(e, 'I was closed.');
};

ReactDOM.render(
  <div>
    <Alert
      style={{ margin: '4px' }}
      message="Warning Text Warning Text Warning TextW arning Text Warning Text Warning TextWarning Text"
      type="warning"
      closable
      onClose={onClose}
    />
    <Alert
      style={{ margin: '4px' }}
      message="Error Text"
      description="Error Description Error Description Error Description Error Description Error Description Error Description"
      type="error"
      closable
      onClose={onClose}
    />
  </div>,
  document.getElementById('container'),
);
```

## 含有辅助性文字介绍

含有辅助性文字介绍的警告提示。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Alert } from 'choerodon-ui';

ReactDOM.render(
  <div>
    <Alert
      style={{ margin: '4px' }}
      message="Success Text"
      description="Success Description Success Description Success Description"
      type="success"
    />
    <Alert
      style={{ margin: '4px' }}
      message="Info Text"
      description="Info Description Info Description Info Description Info Description"
      type="info"
    />
    <Alert
      style={{ margin: '4px' }}
      message="Warning Text"
      description="Warning Description Warning Description Warning Description Warning Description"
      type="warning"
    />
    <Alert
      style={{ margin: '4px' }}
      message="Error Text"
      description="Error Description Error Description Error Description Error Description"
      type="error"
    />
  </div>,
  document.getElementById('container'),
);
```

## 图标

可口的图标让信息类型更加醒目。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Alert } from 'choerodon-ui';

ReactDOM.render(
  <div>
    <Alert
      style={{ margin: '4px' }}
      message="Success Tips"
      type="success"
      showIcon
    />
    <Alert
      style={{ margin: '4px' }}
      message="Informational Notes"
      type="info"
      showIcon
    />
    <Alert
      style={{ margin: '4px' }}
      message="Warning"
      type="warning"
      showIcon
    />
    <Alert style={{ margin: '4px' }} message="Error" type="error" showIcon />
    <Alert
      style={{ margin: '4px' }}
      message="Success Tips"
      description="Detailed description and advices about successful copywriting."
      type="success"
      showIcon
    />
    <Alert
      style={{ margin: '4px' }}
      message="Informational Notes"
      description="Additional description and informations about copywriting."
      type="info"
      showIcon
    />
    <Alert
      style={{ margin: '4px' }}
      message="Warning"
      description="This is a warning notice about copywriting."
      type="warning"
      showIcon
    />
    <Alert
      style={{ margin: '4px' }}
      message="Error"
      description="This is an error message about copywriting."
      type="error"
      showIcon
    />
  </div>,
  document.getElementById('container'),
);
```

## 自定义关闭

可以自定义关闭，自定义的文字会替换原先的关闭Icon。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Alert } from 'choerodon-ui';

ReactDOM.render(
  <Alert message="Info Text" type="info" closeText="Close Now" />,
  document.getElementById('container'));
```

## 顶部公告

页面顶部通告形式，默认有图标且type为 'warning'。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Alert } from 'choerodon-ui';

ReactDOM.render(
  <div>
    <Alert message="Warning text" banner />
    <br style={{ margin: '4px' }} />
    <Alert
      message="Very long warning text warning text text text text text text text"
      banner
      closable
    />
    <br style={{ margin: '4px' }} />
    <Alert showIcon={false} message="Warning text without icon" banner />
    <br style={{ margin: '4px' }} />
    <Alert type="error" message="Error text" banner />
  </div>,
  document.getElementById('container'),
);
```

## 平滑地卸载

平滑、自然的卸载提示

placeholder text here

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Alert } from 'choerodon-ui';

class App extends React.Component {
  state = {
    visiable: true,
  }

  handleClose = () => {
    this.setState({ visiable: false });
  }

  render() {
    return (
      <div>
        {
          this.state.visiable ? (
            <Alert
              message="Alert Message Text"
              type="success"
              closable
              afterClose={this.handleClose}
            />
          ) : null
        }
        <p>placeholder text here</p>
      </div>
    );
  }
```

## API

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| afterClose | 关闭动画结束后的回掉 | 类型() => void默认值- |
| banner | 是否用作顶部公告 | 类型boolean默认值false |
| closable | 默认不显示关闭按钮 | 类型boolean默认值无 |
| closeText | 自定义关闭按钮 | 类型string\|ReactNode默认值无 |
| description | 警告提示的辅助性文字介绍 | 类型string\|ReactNode默认值无 |
| message | 警告提示内容 | 类型string\|ReactNode默认值无 |
| showIcon | 是否显示辅助图标 | 类型boolean默认值false，banner模式下默认值为 true |
| iconType | 自定义图标类型，showIcon为true时有效 | 类型string默认值- |
| type | 指定警告提示的样式，有四种选择success、info、warning、error | 类型string默认值info，banner模式下默认值为warning |
| onClose | 关闭时触发的回调函数 | 类型(e: MouseEvent) => void默认值无 |
