---
source: hzero-dev-skill/references/llms.txt
file: DataSet_Example.md
originalPath: doc\DataSet_Example.md
---

# DataSet Example 数据源示例

针对 DataSet 关键属性做示例说明。

## 代码演示

## 数据转化案例

通过表格示例，观察执行结果理解 DataSet 数据转化 dataToJSON 属性。

| 名称 | 编码 | 数字 | 多选日期 |
| --- | --- | --- | --- |
|  | name1 | code1 | 30 |
|  | name2 | code2 | 30 |

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import {
  Button,
  DataSet,
  Form,
  Table,
  SelectBox,
  CodeArea,
  Row,
  Col,
} from 'choerodon-ui/pro';
import { action } from 'mobx';
// 引入格式化器
import JSONFormatter from 'choerodon-ui/pro/lib/code-area/formatters/JSONFormatter';
// 引入 json lint
import 'choerodon-ui/pro/lib/code-area/lint/json';
// 处理 codemirror 的SSR问题， 如无需SSR，请用import代替require;
import 'codemirror/mode/javascript/javascript';

const data = [
  {
    id: '1',
    code: 'code1',
    name: 'name1',
    number: 30,
    date_multiple_range: [
      ['1984-11-22', '1985-07-01'],
      ['2020-11-22', '2021-07-01'],
    ],
    jsonData: JSON.stringify({
      view: [
        { id: 'id1-1', code: 'code1-1', name: 'view1-1' },
        { id: 'id1-2', code: 'code1-2', name: 'view1-2' },
      ],
      model: [
        { id: 'id1-1', code: 'code1-1', name: 'model1-1' },
        { id: 'id1-2', code: 'code1-2', name: 'model1-2' },
      ],
    }),
  },
  {
    id: '2',
    code: 'code2',
    name: 'name2',
    number: 30,
    jsonData: JSON.stringify({
      view: [
        { id: 'id2-1', code: 'code2-1', name: 'view2-1' },
        { id: 'id2-2', code: 'code2-2', name: 'view2-2' },
      ],
      model: [
        { id: 'id2-1', code: 'code2-1', name: 'model2-1' },
        { id: 'id2-2', code: 'code2-2', name: 'model2-2' },
      ],
    }),
  },
];
const json = JSON.stringify(data, null, 2);

const jsonStyle = { height: 400 };

const App = () => {
  const [result, setResult] = React.useState();
  const [dataToJSON, setDataToJSON] = React.useState('dirty');
  const dataToJSONOptions = React.useMemo(
    () =>
      new DataSet({
        data: [
          { value: 'dirty', meaning: 'dirty' },
          { value: 'dirty-field', meaning: 'dirty-field' },
          { value: 'selected', meaning: 'selected' },
          { value: 'all', meaning: 'all' },
          { value: 'normal', meaning: 'normal' },
          { value: 'dirty-self', meaning: 'dirty-self' },
          { value: 'dirty-field-self', meaning: 'dirty-field-self' },
          { value: 'selected-self', meaning: 'selected-self' },
          { value: 'all-self', meaning: 'all-self' },
          { value: 'normal-self', meaning: 'normal-self' },
        ],
      }),
    [],
```

## API

更多属性请参考DataSet。
