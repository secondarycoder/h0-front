---
source: hzero-dev-skill/references/llms.txt
file: ModalProvider.md
originalPath: doc\ModalProvider.md
---

# ModalProvider 模态框提供者

模态框提供者。

## 何时使用

配合 useModal 使用, 为弹窗提供上下文。

## 代码演示

## 基本使用

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import {
  ModalProvider,
  Modal,
  Button,
  injectModal,
  useModal,
} from 'choerodon-ui/pro';

const Context = React.createContext('');

const ModalContent = () => {
  const context = React.useContext(Context);
  const modal = useModal();
  return context ? (
    <>
      {`Modal with context<${context}>`}
      <Button onClick={() => openModal(modal, 'Inner level 2', 300)}>
        open new provider
      </Button>
    </>
  ) : (
    'Modal without context'
  );
};

const openModal = (modal, title, width) => {
```

## API

### ModalProvider

| 属性名 | 说明 | 类型 |
| --- | --- | --- |
| location | 路由的 location 对象。当设定了 location，路由变更时会自动清空所有已打开的 Modal | 类型{ pathname: string |
| getContainer(1.5.0) | 指定模态框所在的容器, 用于嵌入式模态框, 当为false时取当前ModalProvider的父节点元素。 参考： demo -modal#内嵌 | 类型false () => HTMLElement |
