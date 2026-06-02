---
source: hzero-dev-skill/references/llms.txt
file: Modal.md
originalPath: doc\Modal.md
---

# Modal 模态框

- 支持多种交互，默认 Esc 键关闭弹窗、控制点击蒙层关闭、可调整大小、拖拽位置...
- 个性化，开启个性化配合接口保存位置信息、大小等
- 支持内嵌使用及穿越 iframe

## 何时使用

需要用户处理事务，又不希望跳转页面以致打断工作流程时，可以使用Modal在当前页面正中打开一个浮层，承载相应的操作。

另外当需要一个简洁的确认框询问用户时，可以使用Modal.confirm()等语法糖方法。

请预先在项目页面根节点外包裹ModalProvider，demo 中 APP 节点外包裹即可省略。

## 代码演示

## 基本使用

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { useModal, Button, ModalProvider } from 'choerodon-ui/pro';

const ModalContent = ({ modal }) => {
  modal.handleOk(() => {
    console.log('do OK');
    return false;
  });
  modal.handleCancel(() => {
    console.log('do Cancel');
    modal.close();
  });
  const toggleOkDisabled = React.useCallback(() => {
    modal.update({
      okProps: { disabled: !modal.props.okProps.disabled },
      okText: '保存',
    });
  }, []);
  console.log('modal', modal);

  return (
    <div>
      <p>Some contents...</p>
      <p>Some contents...</p>
      <p>Some contents...</p>
      <Button color="primary" onClick={modal.close}>
        custom button for close modal
```

## 异步关闭

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { useModal, Button, ModalProvider } from 'choerodon-ui/pro';

const App = () => {
  const Modal = useModal();

  const openModal = React.useCallback(() => {
    Modal.open({
      title: 'Synchronize',
      children: (
        <div>
          <p>Some contents...</p>
          <p>Some contents...</p>
          <p>Some contents...</p>
        </div>
      ),
      onOk: () =>
        new Promise((resolve) => {
          setTimeout(() => {
            resolve();
          }, 1000);
        }),
      onCancel: () =>
        new Promise((resolve, reject) => {
          setTimeout(() => {
            reject(new Error('error'));
          }, 1000);
```

## 自定义页脚

自定义页脚。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { useModal, Button, ModalProvider } from 'choerodon-ui/pro';

const App = () => {
  const Modal = useModal();

  const openModal = React.useCallback(() => {
    const modal = Modal.open({
      title: 'Custom Footer',
      children: (
        <div>
          <p>Some contents...</p>
          <p>Some contents...</p>
          <p>Some contents...</p>
        </div>
      ),
      footer: <Button onClick={closeModal}>关闭</Button>,
    });

    function closeModal() {
      modal.close();
    }
  }, [Modal]);

  const openNoFooter = React.useCallback(() => {
    Modal.open({
      title: 'No Footer',
```

## 多层

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { useModal, Button, Modal, ModalProvider } from 'choerodon-ui/pro';

const { confirm } = Modal;

const App = () => {
  const UseModal = useModal();

  const openSubModal = React.useCallback(async () => {
    return (await confirm('确认关闭？')) === 'ok';
  }, [UseModal]);

  const openModal = React.useCallback(() => {
    UseModal.open({
      title: 'Multilayer',
      children: (
        <div>
          <p>Some contents...</p>
          <p>Some contents...</p>
          <p>Some contents...</p>
        </div>
      ),
      onClose: openSubModal,
    });
  }, [UseModal, openSubModal]);

  return <Button onClick={openModal}>Open</Button>;
```

## 自定义坐标

自定义坐标。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { useModal, Button, ModalProvider } from 'choerodon-ui/pro';

const App = () => {
  const Modal = useModal();

  const openModal = React.useCallback(() => {
    Modal.open({
      title: 'No Footer',
      children: (
        <div>
          <p>Some contents...</p>
          <p>Some contents...</p>
          <p>Some contents...</p>
        </div>
      ),
      style: {
        left: 100,
        top: 200,
      },
    });
  }, [Modal]);

  return <Button onClick={openModal}>Open</Button>;
};

ReactDOM.render(
```

## 关闭按钮

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { useModal, Button, ModalProvider } from 'choerodon-ui/pro';

const App = () => {
  const Modal = useModal();

  const openModal = React.useCallback(() => {
    Modal.open({
      title: 'Close button',
      children: (
        <div>
          <p>Some contents...</p>
          <p>Some contents...</p>
          <p>Some contents...</p>
        </div>
      ),
      closable: true,
    });
  }, [Modal]);

  return <Button onClick={openModal}>Open</Button>;
};

ReactDOM.render(
  <ModalProvider>
    <App />
  </ModalProvider>,
```

## 确认框

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Modal, Button, ModalProvider } from 'choerodon-ui/pro';

function doConfirm() {
  Modal.confirm({
    title: 'Confirm',
    children: (
      <div>
        <p>Some contents...</p>
        <p>Some contents...</p>
        <p>Some contents...</p>
      </div>
    ),
  }).then((button) => {
    Modal.info(`Click ${button}`);
  });
}

function info() {
  Modal.info({
    title: 'This is title',
    children: '您的订单已经提交!',
  });
}

function success() {
  Modal.success('订单提交成功!');
```

## 全屏显示

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { useModal, Button, ModalProvider } from 'choerodon-ui/pro';

const App = () => {
  const Modal = useModal();

  const openModal = React.useCallback(() => {
    Modal.open({
      title: 'Full screen',
      children: (
        <div>
          <p>Some contents...</p>
          <p>Some contents...</p>
          <p>Some contents...</p>
        </div>
      ),
      fullScreen: true,
    });
  }, [Modal]);

  return <Button onClick={openModal}>Open</Button>;
};

ReactDOM.render(
  <ModalProvider>
    <App />
  </ModalProvider>,
```

## 多层抽屉

通过设定多个 drawer 类型的弹出框形成多层抽屉，可指定弹出层宽度，弹出动画。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { useModal, Button, ModalProvider } from 'choerodon-ui/pro';

const App = () => {
  const Modal = useModal();

  const openSubModal2 = React.useCallback(() => {
    return new Promise((resolve) => {
      Modal.open({
        title: 'Sub Mode 2',
        size: 'large',
        drawer: true,
        drawerTransitionName: 'slide-left',
        children: (
          <div>
            <p>Open Sub Modal2...</p>
            <p>Open Sub Modal2...</p>
          </div>
        ),
        onOk: resolve,
      });
    });
  }, [Modal]);

  const openSubModal1 = React.useCallback(() => {
    return new Promise((resolve) => {
      Modal.open({
```

## 更新渲染

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { useModal, Button, ModalProvider } from 'choerodon-ui/pro';

const ModalContent = ({ modal }) => {
  modal.handleOk(() => {
    console.log('do OK');
    return false;
  });
  modal.handleCancel(() => {
    console.log('do Cancel');
    modal.close();
  });
  const handleUpdate = React.useCallback(() => {
    modal.update({
      title: 'update',
      children: (
        <div>
          <p>update contents...</p>
        </div>
      ),
      okText: '保存',
      cancelText: '退出',
      onOk: () => modal.close(),
    });
  }, [modal]);

  return (
```

## destroyAll

destroyAll 销毁所有弹出的Modal框。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Modal, Button, ModalProvider } from 'choerodon-ui/pro';

function destroyAll() {
  Modal.destroyAll();
}

function destroyConfirm() {
  for (let i = 0; i < 4; i++) {
    setTimeout(() => {
      Modal.confirm({
        title: 'Confirm',
        children: <Button onClick={destroyAll}>Click to destroy all</Button>,
      });
    }, i * 600);
  }
}

ReactDOM.render(
  <Button onClick={destroyConfirm}>Open</Button>,
  document.getElementById('container'),
);
```

## 自定义遮罩样式

自定义遮罩样式

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { useModal, Button, Modal, ModalProvider } from 'choerodon-ui/pro';

const maskStyle = {
  backgroundColor: 'rgb(0, 193, 255,.3)',
};

const App = () => {
  const modal = useModal();

  const openModal = React.useCallback(
    (mask = true) => {
      (mask ? modal : Modal).open({
        title: mask ? 'Customized mask' : 'No mask',
        children: (
          <div>
            <p>Some contents...</p>
            <p>Some contents...</p>
            <p>Some contents...</p>
            {mask && <ModalProvider />}
            <Button onClick={openNoMask}>No mask</Button>
          </div>
        ),
        okText: '确定',
        maskStyle,
        mask,
        maskClosable: true,
```

## 穿越iframe

穿越 iframe, 跨域时不生效, 不支持 ModalProvider 提供的 modal， 保证顶层引入了 choerodon-ui/pro 的样式。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';

import { ModalProvider, Modal, Button, DatePicker } from 'choerodon-ui/pro';

const App = () => {
  const openModal = React.useCallback(() => {
    Modal.open({
      title: 'Across Iframe',
      children: <DatePicker required />,
      okText: '确定',
    });
  }, []);

  return (
    <>
      <Button onClick={openModal}>Open</Button>
    </>
  );
};

ReactDOM.render(
  <ModalProvider>
    <App />
  </ModalProvider>,
  document.getElementById('container'),
);
```

## 内嵌

可用于指定模态框所在的容器, 用于嵌入式模态框。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { useModal, Button, ModalProvider } from 'choerodon-ui/pro';

const ModalContent = () => {
  return (
    <div>
      <p>Some contents...</p>
      <p>Some contents...</p>
      <p>Some contents...</p>
    </div>
  );
};

const OpenModalButton = ({ children, drawer, autoCenter }) => {
  const Modal = useModal();
  const openModal = React.useCallback(() => {
    Modal.open({
      drawer,
      title: 'Basic',
      children: <ModalContent />,
      closeOnLocationChange: false,
      mask: !drawer,
      size: 'small',
      autoCenter,
    });
  }, [Modal]);

  return (
    <Button onClick={openModal} style={{ verticalAlign: 'top' }}>
      {children}
    </Button>
  );
};

const App = () => {
  const containerRef = React.useRef();
```

## 个性化

个性化，设置后默认将会存储调整大小后的宽高等个性化设置更改到 localStorage，如果要存储到后端, 请重写全局配置中的表格个性化钩子： customizedSave | customizedLoad。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { useModal, Button, ModalProvider } from 'choerodon-ui/pro';

const ModalContent = () => {
  return (
    <div>
      <p>Some contents...</p>
      <p>Some contents...</p>
      <p>Some contents...</p>
    </div>
  );
};

const App = () => {
  const Modal = useModal();

  const openModal = React.useCallback(
    (mode) => {
      Modal.open({
        title: 'Customized',
        children: <ModalContent />,
        drawer: mode === 'Drawer',
        resizable: true,
        customizable: true,
        customizedCode: `customized${mode}Code`,
      });
    },
```

## API

### Modal

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| key | 唯一键， 当 destroyOnClose 为 false 时，必须指定 key。为了避免与其他 modal 的 key 重复，可通过 Modal.key()来获取唯一 key。 | 类型string |
| title | 标题 | 类型ReactNode |
| closable | 显示右上角关闭按钮 | 类型boolean默认值false |
| border | 默认 Modal 的头和脚有边框线 | 类型boolean默认值true |
| drawerBorder | 默认 drawer 的头和脚有边框线 | 类型boolean默认值true版本1.3.0 |
| movable | 可移动， drawer 无法移动 | 类型boolean默认值true |
| fullScreen | 全屏显示 | 类型boolean默认值false |
| maskClosable | 点击蒙层是否允许关闭，可选 boolean \| click \| dblclick | 类型boolean string默认值false |
| mask | 是否显示蒙层 | 类型boolean默认值true |
| maskStyle | 蒙层样式 | 类型CSSProperties |
| maskClassName | 蒙层自定义样式名 | 类型string |
| keyboardClosable | 按 esc 键是否允许关闭 | 类型boolean默认值true |
| destroyOnClose | 关闭时是否销毁 | 类型boolean默认值true |
| header | 头部内容 | 类型ReactNode 或(title: ReactNode, closeBtn: okBtn: cancelBtn: ReactNode) => ReactNode |
| footer | 底部内容 | 类型ReactNode (okBtn, cancelBtn, modal) => ReactNode |
| okText | 确认按钮文字 | 类型ReactNode默认值确定 |
| cancelText | 取消按钮文字 | 类型ReactNode默认值取消 |
| onClose | 关闭时回调，返回false \| Promise.resolve(false)或Promise.reject()不会关闭， 其他自动关闭 | 类型() => Promise<boolean> |
| onOk | 点击确定回调，返回false \| Promise.resolve(false)或Promise.reject()不会关闭， 其他自动关闭 | 类型() => Promise<boolean> |
| onCancel | 点击取消回调，返回false \| Promise.resolve(false)或Promise.reject()不会关闭， 其他自动关闭 | 类型() => Promise<boolean> |
| afterClose | 关闭后回调 | 类型() => void |
| drawer | 抽屉模式 | 类型boolean默认值false |
| drawerTransitionName | 抽屉模式使用的动画 | 类型string默认值'slide-right' |
| drawerOffset | 抽屉之间的位移距离 | 类型number默认值150 |
| okButton | 显示 ok 按钮 | 类型boolean默认值true |
| cancelButton | 显示 cancel 按钮 | 类型boolean |
| buttonTrigger | ok 和 cancel 按钮的触发方式 | 类型'click' 'mouseDown'默认值'click'版本1.6.5 |
| okCancel | 同时显示 ok 和 cancel 按钮，false 的时候只显示 ok 按钮 | 类型boolean默认值true |
| okFirst | ok 按钮是否排在第一个 | 类型boolean默认值true |
| okProps | ok 按钮属性 | 类型object |
| cancelProps | cancel 按钮属性 | 类型object |
| autoCenter | 是否居中显示 | 类型boolean默认值false |
| contentStyle | 内容样式 | 类型object版本1.0.0 |
| bodyStyle | 内容体样式 | 类型object版本1.0.0 |
| closeOnLocationChange | 路由变更时自动关闭, 注意必须要有一个设置了 location 的 ModalProvider。由 ModalProvider 提供的 Modal， 即使 closeOnLocationChange 设为 false 也会因其 ModalProvider 的销毁而被强制关闭 | 类型boolean默认值true版本1.3.2 |
| resizable | 是否可调整大小 | 类型boolean默认值false版本1.5.2 |
| customizable | 是否开启个性化 | 类型boolean默认值false版本1.5.2 |
| customizedCode | 个性化编码，设置后默认将会存储调整大小后的宽高等个性化设置更改到 localStorage，如果要存储到后端, 请重写全局配置中的表格个性化钩子： customizedSave \| customizedLoad | 类型string版本1.5.2 |
| transitionAppear | 是否开启 Modal 打开和关闭时的动画 | 类型boolean默认值true版本1.6.0 |
| beforeOpen | 弹框打开前回调 | 类型() => void版本1.6.4 |
| afterOpenChange | 打开和关闭 Modal 时动画结束后的回调 | 类型(open: boolean) => void版本1.6.4 |
| modalOkAndCancelIcon | Modal 确认和取消按钮是否展示icon。true 展示默认icon，false不展示，对象类型可以分别设置确认和取消icon | 类型boolean okIconType?: string boolean, cancelIconType?: boolean }版本1.6.6 |

### ModalProvider > v0.8.50

- 使用 Modal 前，需要在页面根节点外包裹ModalProvider。如果路由切换时要清空所有 Modal，需要在 ModalProvider 传入 location，如下所示。
- 如果 Modal 要获取 React Context，请在对应的 Context.Provider 子节点外包裹ModalProvider，并使用 ModalProvider 提供的 injectModal 或 useModal 来代替 Modal.open。

```jsxharmony
import { ModalProvider } from 'choerodon-ui/pro';
import { withRouter } from 'react-router';

@withRouter
class App extends React.Component {
  render() {
    const { location } = this.props;
    return (
      <ModalProvider location={location}>
        <Main />
      </ModalProvider>
    );
  }
}

render(<App />, mountNode);
```

### ModalContainer <= v0.8.50

- 使用 Modal 前，需要在页面 Root 内插入 ModalContainer。如果路由切换时要清空所有 Modal，需要在 ModalContiner 传入 location，如下所示。
- 如果 Modal 要获取 React Context，请将 ModalContainer 至于 Context.Provider 之下。
- 为了避免多个 ModalContainer 之间 Context 错乱， ModalContainer 务必作为第一个子元素使用。

```jsxharmony
import { ModalContainer } from 'choerodon-ui/pro';
import { withRouter } from 'react-router';

@withRouter
class App extends React.Component {
  render() {
    const { location } = this.props;
    return (
      <div>
        <ModalContainer location={location} />
        <Main />
      </div>
    );
  }
}

render(<App />, mountNode);
```

### Modal.open

Modal.open()返回一个对象，该对象具有如下方法：

| 名称 | 说明 | 属性名 |
| --- | --- | --- |
| close(destroy) | 关闭 | 属性名destroy 是否销毁 |
| open() | 打开 |  |
| update(props) | 更新 |  |

### Modal.preview

Modal.preview(props, modalProps) 图片预览, props参数如下

| 名称 | 说明 | 类型 |
| --- | --- | --- |
| list | 图片地址组 | 类型string[] |
| defaultIndex | list的index | 类型number |

### props.modal

Modal 会向内部组件注入 modal 对象，该对象具有如下属性与方法：

| 名称 | 说明 | 属性名 |
| --- | --- | --- |
| handleOk(callback) | 注册响应 ok 按钮的钩子，返回值为 false 将阻止关闭 | 属性名callback 钩子 |
| handleCancel(callback) | 注册响应 cancel 按钮的钩子，返回值为 false 将阻止关闭 | 属性名callback 钩子 |
| close(destroy) | 关闭 | 属性名destroy 是否销毁 |
| update(props) | 更新 |  |
| props | modal 的 props |  |
