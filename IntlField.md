---
source: hzero-dev-skill/references/llms.txt
file: IntlField.md
originalPath: doc\IntlField.md
---

# IntlField 多语言输入框

多语言表单控件。

## 何时使用

当用户需要输入多语言说明，可以点击图标，弹出对应多语言输入列表进行输入。

## 代码演示

## 数据源

绑定数据源。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, IntlField, Row, Col } from 'choerodon-ui/pro';

function handleDataSetChange({ record, name, value, oldValue }) {
  console.log(
    '[dataset newValue]',
    value,
    '[oldValue]',
    oldValue,
    `[record.get('${name}')]`,
    record.get(name),
  );
}

class App extends React.Component {
  ds = new DataSet({
    primaryKey: 'pk',
    data: [{ 'first-name': '吴' }],
    tlsUrl: '/dataset/user/languages',
    fields: [
      {
        name: 'first-name',
        type: 'intl',
        defaultValue: 'Zhangsan',
        required: true,
      },
      {
```

## 多行

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { DataSet, IntlField, Row, Col } from 'choerodon-ui/pro';

function handleDataSetChange({ record, name, value, oldValue }) {
  console.log(
    '[dataset newValue]',
    value,
    '[oldValue]',
    oldValue,
    `[record.get('${name}')]`,
    record.get(name),
  );
}

class App extends React.Component {
  ds = new DataSet({
    primaryKey: 'pk',
    data: [{ 'first-name': '吴' }],
    tlsUrl: '/dataset/user/languages',
    fields: [
      {
        name: 'first-name',
        type: 'intl',
        defaultValue: 'Huazhen',
        required: true,
      },
      {
        name: 'last-name',
```

## 设置多语言字段校验属性

通过 modalProps 提供的 beforeOpen 回调函数，在打开多语言弹窗前设置多语言字段的校验属性。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { getConfig } from 'choerodon-ui';
import { DataSet, IntlField } from 'choerodon-ui/pro';

class App extends React.Component {
  hadSetValidation = false;

  ds = new DataSet({
    primaryKey: 'pk',
    data: [{ 'first-name': '吴' }],
    tlsUrl: '/dataset/user/languages',
    fields: [
      {
        name: 'first-name',
        type: 'intl',
        defaultValue: 'Huazhen',
        required: true,
      },
    ],
  });

  beforeOpen = () => {
    if (!this.hadSetValidation) {
      const tlsKey = getConfig('tlsKey');
      const fieldName = 'first-name';
      const languageKeys = ['en_GB', 'en_US'];
      languageKeys.forEach((languageKey) => {
```

## API

多行模式在 1.5.0 版本新增。

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| modalProps | 弹窗属性，详见ModalProps | 类型object |
| maxLengths | 多语言弹窗内选项输入最大长度(主语言 Field maxLength 配置优先) | 类型object |
| type | 单行或多行输入，可选值：singleLine\|multipleLine | 类型string默认值singleLine |
| rows | 文本域高(type为multipleLine有效) | 类型number默认值3 |
| resize | 是否能够拖拽调整大小(type为multipleLine有效)，可选值：none\|both\|vertical\|horizontal | 类型string默认值vertical |
| displayOutput(1.5.5) | 显示为 Output 样式 | 类型boolean |

更多属性请参考TextField或TextArea。
