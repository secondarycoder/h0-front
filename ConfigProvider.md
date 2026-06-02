---
source: hzero-dev-skill/references/llms.txt
file: ConfigProvider.md
originalPath: doc\ConfigProvider.md
---

# ConfigProvider 配置提供程序

为组件提供统一的全局化配置, 优先级高于 configure。

## 使用

```jsx
import { ConfigProvider } from 'choerodon-ui';

// ...

export default () => (
  <ConfigProvider prefixCls="c7n">
    <App />
  </ConfigProvider>
);
```

## API

API 配置同configure。
