---
source: hzero-dev-skill/references/llms.txt
file: Message.md
originalPath: doc\Message.md
---

# Message 全局提示

全局展示操作反馈信息。

## 何时使用

- 可提供成功、警告和错误等反馈信息。
- 默认左下角（leftBottom）显示并自动消失，是一种不打断用户操作的轻量级提示方式。

## 代码演示

## 普通提示

信息提醒反馈。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { message, Button } from 'choerodon-ui';

const info = () => {
  message.info('This is a normal message');
};

ReactDOM.render(
  <Button type="primary" onClick={info}>Display normal message</Button>,
  document.getElementById('container'));
```

## 其他提示类型

包括成功、失败、警告。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { message, Button } from 'choerodon-ui';

message.config({
  top: '24px',
});

const success = () => {
  message.success('This is a message of success');
};

const error = () => {
  message.error('This is a message of error');
};

const warning = () => {
  message.warning('This is message of warning');
};

ReactDOM.render(
  <div>
    <Button onClick={success}>Success</Button>
    <Button onClick={error}>Error</Button>
    <Button onClick={warning}>Warning</Button>
  </div>,
  document.getElementById('container'));
```

## 修改延时

自定义时长10s，默认时长为3s。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { message, Button } from 'choerodon-ui';

const success = () => {
  message.success('This is a prompt message for success, and it will disappear in 10 seconds', 10);
};

ReactDOM.render(
  <Button onClick={success}>Customized display duration</Button>,
  document.getElementById('container'));
```

## 加载中

进行全局 loading，异步自行移除。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { message, Button } from 'choerodon-ui';

const success = () => {
  const hide = message.loading('Action in progress..', 0);
  // Dismiss manually and asynchronously
  setTimeout(hide, 2500);
};

ReactDOM.render(
  <Button onClick={success}>Display a loading indicator</Button>,
  document.getElementById('container'));
```

## 消息位置

定义消息位置。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { message, Button } from 'choerodon-ui';

const handleClick = (placement) => {
  message.destroy();
  message.config({
    top: 100,
    bottom: 100,
    duration: 5,
  });
  message.success(placement, undefined, undefined, placement);
};

ReactDOM.render(
  <div>
    <Button onClick={() => { handleClick('topLeft'); }}>topLeft</Button>
    <Button onClick={() => { handleClick('top'); }}>top</Button>
    <Button onClick={() => { handleClick('topRight'); }}>topRight</Button>
    <Button onClick={() => { handleClick('leftTop'); }}>leftTop</Button>
    <Button onClick={() => { handleClick('left'); }}>left</Button>
    <Button onClick={() => { handleClick('leftBottom'); }}>leftBottom</Button>
    <Button onClick={() => { handleClick('rightTop'); }}>rightTop</Button>
    <Button onClick={() => { handleClick('right'); }}>right</Button>
    <Button onClick={() => { handleClick('rightBottom'); }}>rightBottom</Button>
    <Button onClick={() => { handleClick('bottomLeft'); }}>bottomLeft</Button>
    <Button onClick={() => { handleClick('bottom'); }}>bottom</Button>
    <Button onClick={() => { handleClick('bottomRight'); }}>bottomRight</Button>
  </div>,
  document.getElementById('container'));
```

## Promise 接口

可以通过 then 接口在关闭后运行 callback 。以上用例将在每个 message 将要结束时通过 then 显示新的 message 。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { message, Button } from 'choerodon-ui';

const success = () => {
  message
    .loading('Action in progress..', 2.5)
    .then(() => message.success('Loading finished', 2.5))
    .then(() => message.info('Loading finished is finished', 2.5));
};

ReactDOM.render(
  <div>
    <Button onClick={success}>Display a sequence of message</Button>
  </div>,
  document.getElementById('container'),
);
```

## API

组件提供了一些静态方法，使用方式和参数如下：

- message.success(content, [duration], [onClose], placement)
- message.error(content, [duration], [onClose], placement)
- message.info(content, [duration], [onClose], placement)
- message.warning(content, [duration], [onClose], placement)
- message.warn(content, [duration], [onClose], placement)// alias of warning
- message.loading(content, [duration], [onClose], placement)

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| content | 提示内容 | 类型string\|ReactNode默认值- |
| duration | 自动关闭的延时，单位秒 | 类型number默认值3 |
| onClose | 关闭时触发的回调函数 | 类型Function默认值- |
| placement | 消息展示的位置, 可选值：topleftrightbottomtopLefttopRightbottomLeftbottomRightleftTopleftBottomrightToprightBottom | 类型string默认值leftBottom |

还提供了全局配置和全局销毁方法：

- message.config(options)
- message.destroy()

组件同时提供 promise 接口

1.5.1 版本支持

- message[level](content, [duration]).then(afterClose)
- message[level](content, [duration], onClose).then(afterClose)

其中message[level]是组件已经提供的静态方法。then接口返回值是 Promise 。

### message.config

```js
message.config({
  top: 100,
  duration: 2,
});
```

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| duration | 默认自动关闭延时，单位秒 | 类型number默认值3 |
| getContainer | 配置渲染节点的输出位置 | 类型() => HTMLElement默认值() document.body |
| top | 消息在顶部出现时距离顶部的位置 | 类型number默认值24 |
| bottom | 消息在底部出现时距离底部的位置 | 类型number默认值24 |
| placement | 消息展示的位置, 可选值：topleftrightbottomtopLefttopRightbottomLeftbottomRightleftTopleftBottomrightToprightBottom | 类型string默认值leftBottom |
| maxCount(1.5.0-beta.0) | 最大显示数, 超过限制时，最早的消息会被自动关闭 | 类型number |
