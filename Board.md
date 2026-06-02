---
source: hzero-dev-skill/references/llms.txt
file: Board.md
originalPath: doc\Board.md
---

# Board 看板

多视图切换查看。

## 何时使用

基于表格默认视图，结合后端接口实现多视图切换查看。(当前 demo 接口为本地 mock，存在新增视图重复、切换视图异常的情况，实际项目中使用无此问题。)

## 代码演示

## 多视图切换

基于表格默认视图，结合后端接口实现多视图切换查看。

| 编号 | 姓名 | 年龄 | 性别 | 分组 | 操作 |
| --- | --- | --- | --- | --- | --- |
|  | 12 | 蔡超texttexttexttexttexttexttexttexttext | 26 | 男 |  |
|  | 11 | 黄敏texttexttexttexttexttexttexttexttext | 31 | 女 |  |
|  | 19 | 吕杰texttexttexttexttexttexttexttexttext | 33 | 男 |  |
|  | 15 | 戴刚texttexttexttexttexttexttexttexttext | 35 | 女 |  |
|  | 7 | 赵秀英texttexttexttexttexttexttexttexttext | 36 | 女 |  |
|  | 16 | 许磊texttexttexttexttexttexttexttexttext | 44 | 男 |  |
|  | 4 | 叶芳texttexttexttexttexttexttexttexttext | 45 | 女 |  |
|  | 5 | 雷秀兰texttexttexttexttexttexttexttexttext | 49 | 男 |  |
|  | 6 | 唐静texttexttexttexttexttexttexttexttext | 51 | 男 |  |
|  | 13 | 史涛texttexttexttexttexttexttexttexttext | 52 | 女 |  |
|  | 9 | 谢秀兰texttexttexttexttexttexttexttexttext | 57 | 男 |  |
|  | 18 | 程丽texttexttexttexttexttexttexttexttext | 57 | 男 |  |
|  | 0 | 彭霞texttexttexttexttexttexttexttexttext | 63 | 女 |  |
|  | 8 | 杨军texttexttexttexttexttexttexttexttext | 64 | 男 |  |
|  | 2 | 孟艳texttexttexttexttexttexttexttexttext | 70texttexttexttexttexttexttexttexttexttexttexttexttexttexttexttexttexttexttexttexttext | 男 |  |
|  | 17 | 毛强texttexttexttexttexttexttexttexttext | 78texttexttexttexttexttexttexttexttexttexttexttexttexttexttexttexttexttexttexttexttext | 女 |  |
|  | 10 | 冯杰texttexttexttexttexttexttexttexttext | 80texttexttexttexttexttexttexttexttexttexttexttexttexttexttexttexttexttexttexttexttext | 女 |  |
|  | 1 | 孔秀兰texttexttexttexttexttexttexttexttext | 84texttexttexttexttexttexttexttexttexttexttexttexttexttexttexttexttexttexttexttexttext | 男 |  |
|  | 3 | 邱芳texttexttexttexttexttexttexttexttext | 86texttexttexttexttexttexttexttexttexttexttexttexttexttexttexttexttexttexttexttexttext | 男 |  |
|  | 14 | 廖军texttexttexttexttexttexttexttexttext | 89texttexttexttexttexttexttexttexttexttexttexttexttexttexttexttexttexttexttexttexttext | 女 |  |

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { observer } from 'mobx-react';
import {
  DataSet,
  Table,
  Form,
  TextField,
  NumberField,
  CheckBox,
  SelectBox,
  Modal,
  Button,
  Board,
} from 'choerodon-ui/pro';

const { Column } = Table;

const codeCodeDynamicProps = {
  // 代码code_code值绑定 为 字段code 的 值列表的值字段为code.codevalue
  bind({ record }) {
    if (record) {
      const field = record.getField('code');
      if (field) {
        const valueField = field.get('valueField');
        return `code.${valueField}`;
      }
    }
  },
};

const codeDescriptionDynamicProps = {
  bind({ record }) {
    if (record) {
      const field = record.getField('code');
      if (field) {
        const textField = field.get('textField');
        return `code.${textField}`;
      }
    }
  },
};

class EditButton extends React.Component {
  handleClick = (e) => {
    const { record, onClick } = this.props;
    onClick(record, e);
  };

  render() {
    return (
      <Button
        funcType="flat"
```

## API

### Board

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| viewVisible | 控制组件视图渲染, 对应视图 false 视图新建和切换被隐藏 | 类型{ card: boolean, kanban: table: boolean} boolean默认值true版本1.6.1 |
| renderCommand | 渲染操作按钮 | 类型({ command, viewMode, record, dataSet }) => command版本1.6.1 |
| onConfigChange | 配置切换事件 | 类型(props) => void版本1.6.1 |
| cardProps | 卡片配置 | 版本1.6.1 |
| tableProps | 表格配置 | 版本1.6.1 |
| kanbanProps | 看板配置 | 版本1.6.1 |

更多属性请参考Table。
更多个性化存储实例请参考Table#用户个性化。
