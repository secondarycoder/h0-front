---
source: hzero-dev-skill/references/llms.txt
file: SecretField.md
originalPath: doc\SecretField.md
---

# SecretField 脱敏组件

信息二次认证。

## 何时使用

需要对敏感信息进行查看或修改时，需要二次认证才可查看或修改。
使用脱敏组件前需要在全局配置中配置参考Demo， 开发者无需配置。

1.5.0 版本新增组件。

## 代码演示

## 在表单中显示

在表单中显示。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { configure } from 'choerodon-ui';
import { Axios, DataSet, Form, SecretField } from 'choerodon-ui/pro';

// 使用脱敏组件前需要在全局配置中配置如下， 开发者无需配置
configure({
  secretFieldFetchVerifyCode() {
    return Promise.resolve({
      captcha: null,
      captchaKey: 'ff62f4b0bcbc440d981fb1145beb9089',
      lastCheckKey: null,
      message: '短信验证码已发送至手机:185*****331，请在5分钟内完成验证',
      code: 'captcha.send.phone',
      interval: 60,
      errorTimes: 0,
      surplusTimes: 0,
      messageParams: null,
      success: true,
    });
  },
  secretFieldTypes() {
    return [
      { type: 'phone', name: '电话', value: '110' },
      { type: 'email', name: '邮箱', value: '100@gmail.com' },
    ];
  },
  secretFieldEnable() {
    return true;
  },
  secretFieldQueryData(params) {
    return Axios.get(`/secretField/queryField`).then((res) => {
```

## 在表格中显示

在表格中显示。

| 脱敏组件查看 | 脱敏组件编辑 |
| --- | --- |
|  | t***1 |
|  | t***2 |

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Table, DataSet, SecretField } from 'choerodon-ui/pro';

const App = () => {
  const ds = React.useMemo(
    () =>
      new DataSet({
        autoCreate: true,
        fields: [
          {
            name: 'secretField',
            type: 'secret',
            label: '脱敏组件查看',
            readOnly: true,
          },
          {
            name: 'secretField1',
            type: 'secret',
            label: '脱敏组件编辑',
            readOnly: false,
          },
        ],
        data: [
          {
            secretField: 't***1',
            secretField1: 't***1',
            _token: '111',
          },
          {
            secretField: 't***2',
            secretField1: 't***2',
            _token: '222',
```

## API

| 属性 | 说明 | 类型/默认值 |
| --- | --- | --- |
| modalProps | 该属性可以覆盖脱敏组件弹窗的部分属性 | 类型属性详情请参考ModalProps |

### SecretField

属性说明如下：

更多属性请参考TextField。
