---
source: hzero-dev-skill/references/llms.txt
file: Hooks.md
originalPath: doc\Hooks.md
---

# Hooks 钩子

基于 choerodon-ui，方便开发的 hooks。

## 使用

```jsx
import React from 'react';
import ReactDOM from 'react-dom';
import { ConfigProvider, useConfig } from 'choerodon-ui';
import { Button, ModalProvider, useDataSet, useModal, Form } from 'choerodon-ui/pro';

const App = () => {
  const config = useConfig();
  const modal = useModal();
  const dataSet = useDataSet(() => ({
    autoQuery: true,
  }), []);
  const handleOpenModal = React.useCallback(() => modal.open({
    children: (
      <Form dataSet={dataSet} />
    ),
  }), [modal]);
  console.log(config.getConfig('prefixCls'));
  return <Button onClick={handleOpenModal}>Open Modal</Button>
}

ReactDOM.render(
  <ConfigProvider prefixCls="c7n">
    <ModalProvider>
     <App />
    </ModalProvider>
  </ConfigProvider>,
  document.getElementById('container')
);
```

## API

| 钩子 | 说明 | 属性名/版本 |
| --- | --- | --- |
| useConfig() | 获取配置实例, 受ConfigProvider控制 | 版本1.5.0 |
| useDataSet(factory, deps) | 获取DataSet实例, 相关配置受ConfigProvider控制 | 属性名factory- 返回 DataSet 配置的函数deps- 钩子依赖列表版本1.5.0 |
| useModal() | 获取 Modal 实例， 配合ModalProvider使用时可以传递上下文 |  |
