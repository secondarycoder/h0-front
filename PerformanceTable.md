---
source: hzero-dev-skill/references/llms.txt
file: PerformanceTable.md
originalPath: doc\PerformanceTable.md
---

# PerformanceTable 大数据表格

展示行列数据。

## 何时使用

- 当有大数据需要高性能展现时；
- 千级数据量，简单需求，高流畅要求；
- 与数据源DS结合使用。单页数据量大于300条可开启虚拟滚动。 单页数据量大于5000条建议不使用DS。(暂无在线编辑demo)。详细代码查看：https://gitee.com/choerodon-ui/hzero-sample/tree/master/packages/hzero-sample-demo1/src/pages/performanceEditTable

## 代码演示

## 基本

最简单的用法。

```javascript
import React, { useEffect, useState } from 'react';
import ReactDOM from 'react-dom';
import { PerformanceTable, Button } from 'choerodon-ui/pro';

const Table = () => {
  const tableRef = React.createRef();
  const [fakeLargeData, setFakeLargeData] = useState([]);
  const columns = [
    {
      title: 'Id',
      dataIndex: 'id',
      key: 'id',
      width: 70,
      fixed: true,
    },
    {
      title: '姓',
      dataIndex: 'lastName',
      key: 'lastName',
      width: 150,
    },
    {
      title: '名',
      dataIndex: 'firstName',
      key: 'firstName',
      width: 150,
    },
    {
      title: '城市',
      dataIndex: 'city',
      key: 'city',
      width: 300,
    },
    {
      title: '街道',
      dataIndex: 'street',
      key: 'street',
      width: 300,
    },
    {
      title: '公司',
      dataIndex: 'companyName',
      key: 'companyName',
      width: 300,
    },
  ];

  useEffect(() => {
    fetch('../data/fakeLargeData.json')
      .then((response) => response.json())
```

## 大数据表格调整列宽

把鼠标移动到列分割线的时候，会显示出一个蓝色的移动手柄，点击不松开并左右拖动就可以调整列的宽度。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { PerformanceTable } from 'choerodon-ui/pro';

class ResizableColumnTable extends React.Component {
  constructor(props) {
    super(props);
    const data = fakeData.filter((v, i) => i < 8);
    this.state = {
      data,
    };
  }

  render() {
    const { data } = this.state;
    const columns = [
      {
        title: 'Id',
        dataIndex: 'id',
        key: 'id',
        width: 50,
        resizable: true,
        fixed: true,
      },
      {
        title: '姓名',
        dataIndex: 'firstName',
        key: 'firstName',
        width: 100,
        resizable: true,
        onResize: (columnWidth, dataKey) => {
          console.log(columnWidth, dataKey);
        },
      },
      {
        title: '城市',
        dataIndex: 'city',
        key: 'city',
        width: 400,
        resizable: true,
      },
      {
        title: '街道',
        dataIndex: 'street',
        key: 'street',
        width: 400,
        resizable: true,
      },
      {
        title: '公司',
```

## 流体列宽

如果需要把某列设置为自动宽度，需要配置 flexGrow 属性。 flexGrow 是 number 类型。会按照所有 flexGrow 总和比例撑满剩下的宽度。

注意: 设置 flexGrow 以后，就不能设置 width 和 resizable 属性。 可以通过 minWidth 设置一个最小宽度。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { PerformanceTable } from 'choerodon-ui/pro';

class FluidColumnTable extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      data: fakeData,
    };
  }

  render() {
    const { data } = this.state;
    const columns = [
      {
        title: 'Id',
        dataIndex: 'id',
        key: 'id',
        width: 70,
        fixed: true,
      },
      {
        title: '姓',
        dataIndex: 'lastName',
        key: 'lastName',
        width: 100,
        fixed: true,
      },
      {
        title: '名',
        dataIndex: 'firstName',
        key: 'firstName',
        width: 130,
        resizable: true,
        sortable: true,
      },
      {
        title: (
          <span>
            城市 <code>flexGrow: 1 </code>
          </span>
        ),
        dataIndex: 'city',
        key: 'city',
        flexGrow: 1,
        sortable: true,
      },
      {
        title: (
```

## 锁定列

Fixed 锁定列。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { PerformanceTable } from 'choerodon-ui/pro';

class FixedColumnTable extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      data: fakeData,
    };
  }
  render() {
    const columns = [
      {
        title: 'Id',
        dataIndex: 'id',
        key: 'id',
        width: 70,
        fixed: true,
      },
      {
        title: '姓',
        dataIndex: 'lastName',
        key: 'lastName',
        width: 130,
        fixed: true,
      },
      {
        title: '名',
        dataIndex: 'firstName',
        key: 'firstName',
        width: 130,
      },
      {
        title: '城市',
        dataIndex: 'city',
        key: 'city',
        width: 200,
      },
      {
        title: '街道',
        dataIndex: 'street',
        key: 'street',
        width: 200,
      },
      {
        title: '公司',
        dataIndex: 'companyName',
        key: 'companyName',
        width: 300,
```

## 自动换行

如果想让单元格自动换行，需要设置 wordWrap。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { PerformanceTable } from 'choerodon-ui/pro';

class WordWrapTable extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      data: fakeData,
    };
  }
  render() {
    const columns = [
      {
        title: 'Id',
        dataIndex: 'id',
        key: 'id',
        width: 70,
        fixed: true,
      },
      {
        title: '姓名',
        dataIndex: 'firstName',
        key: 'firstName',
        width: 150,
      },
      {
        title: '城市',
        dataIndex: 'city',
        key: 'city',
        width: 200,
      },
      {
        title: '街道',
        dataIndex: 'street',
        key: 'street',
        width: 300,
      },
      {
        title: '公司',
        dataIndex: 'companyName',
        key: 'companyName',
        width: 300,
      },
      {
        title: '邮箱',
        dataIndex: 'email',
        key: 'email',
        width: 300,
      },
```

## 自定义单元格

根据不同的业务场景，单元格中可以自己定义显示的内容。如果有相关单元格需要key唯一，获取rowIndex处理。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Popover } from 'choerodon-ui';
import { PerformanceTable } from 'choerodon-ui/pro';

const NameCell = ({ rowData, dataIndex }) => {
  return (
    <Popover
      title="Description"
      content={
        <>
          <p>
            <b>Name:</b> {`${rowData.firstName} ${rowData.lastName}`}{' '}
          </p>
          <p>
            <b>Email:</b> {rowData.email}{' '}
          </p>
          <p>
            <b>Company:</b> {rowData.companyName}{' '}
          </p>
          <p>
            <b>Sentence:</b> {rowData.sentence}{' '}
          </p>
        </>
      }
    >
      {rowData[dataIndex].toLocaleString()}
    </Popover>
  );
};

const ActionCell = ({ rowData, dataIndex }) => {
  function handleAction() {
    alert(`id:${rowData[dataIndex]}`);
    console.log(rowData, dataIndex);
  }

  return (
    <span>
      <a onClick={handleAction}> Edit </a>|
      <a onClick={handleAction}> Remove </a>
    </span>
  );
};

class CustomColumnTable extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      data: fakeData,
```

## 排序

设置 sortable，同时在 performanceTable 定义一个 onSortColumn 回调函数，点击列头排序图标的时候，会触发该方法，并返回 sortColumn 和 sortType。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { PerformanceTable } from 'choerodon-ui/pro';

class SortTable extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      sortColumn: 'id',
      data: fakeData,
    };
    this.handleSortColumn = this.handleSortColumn.bind(this);
  }

  getData() {
    const { data, sortColumn, sortType } = this.state;

    if (sortColumn && sortType) {
      return data.sort((a, b) => {
        let x = a[sortColumn];
        let y = b[sortColumn];
        if (typeof x === 'string') {
          x = x.charCodeAt();
        }
        if (typeof y === 'string') {
          y = y.charCodeAt();
        }
        if (sortType === 'asc') {
          return x - y;
        } else {
          return y - x;
        }
      });
    }
    return data;
  }

  handleSortColumn(sortColumn, sortType) {
    this.setState({
      loading: true,
    });

    setTimeout(() => {
```

## 树形

树形表格，主要为了展示有结构关系的数据，需要在 Table 组件上设置一个 isTree 属性，同时 data 中的数据需要通过 children 来定义关系结构。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { PerformanceTable, Icon } from 'choerodon-ui/pro';

class TreeTable extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      data: fakeTreeData,
    };
  }

  render() {
    const { data } = this.state;
    const columns = [
      {
        title: 'Key',
        dataIndex: 'key',
        width: 100,
      },
      {
        title: 'Label (Tree Col)',
        dataIndex: 'labelName',
        flexGrow: 1,
        treeCol: true,
      },
      {
        title: 'Status',
        width: 100,
        dataIndex: 'status',
      },
      {
        title: 'Count',
        width: 100,
        dataIndex: 'count',
      },
    ];
    return (
      <div>
        <PerformanceTable
          isTree
          virtualized
          minHeight={260}
          height={400}
          data={data}
          columns={columns}
          defaultExpandedRowKeys={[0]}
          onExpandChange={(expanded, rowData) => {
            console.log(expanded, rowData);
          }}
```

## 可展开

实现一个可以展开的 Table ,需要以下几个属性的组合完成。

第一步：给 Table 设置属性 renderRowExpanded(rowData) => React.Node 用来返回需要在展开面板中渲染的内容rowExpandedHeight 设置可展开区域的高度， 默认是 100expandedRowKeys（受控） 和 defaultExpandedRowKeys 用来配置需要展开的行。

需要注意的是这两个属性接收的参数是一个的数组，数组中是 rowKey。rowKey 给每一行数据对一个唯一 key , 对应 data 中的一个唯一值的 key。

第二步：自定义 Cell自定义一个 Cell， 在内部放一个可以操作按钮，用于操作 expandedRowKeys 中的。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { PerformanceTable, Button } from 'choerodon-ui/pro';

const rowKey = 'id';
const ExpandCell = ({ rowData, dataIndex, expandedRowKeys, onChange }) => (
  <Button
    onClick={() => {
      onChange(rowData);
    }}
    funcType="flat"
    size="small"
  >
    {expandedRowKeys.some((key) => key === rowData[rowKey]) ? '-' : '+'}
  </Button>
);

class ExpandedTable extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      data: fakeData,
      expandedRowKeys: [0],
    };
    this.handleExpanded = this.handleExpanded.bind(this);
  }
  handleExpanded(rowData, dataKey) {
    const { expandedRowKeys } = this.state;

    let open = false;
    const nextExpandedRowKeys = [];

    expandedRowKeys.forEach((key) => {
      if (key === rowData[rowKey]) {
        open = true;
      } else {
        nextExpandedRowKeys.push(key);
      }
    });

    if (!open) {
      nextExpandedRowKeys.push(rowData[rowKey]);
    }
    this.setState({
      expandedRowKeys: nextExpandedRowKeys,
    });
  }
  render() {
    const { expandedRowKeys, data } = this.state;
    const columns = [
```

## 可编辑

可编辑的表格。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { PerformanceTable } from 'choerodon-ui/pro';

export const EditCell = ({ rowData, dataIndex, onChange }) => {
  return rowData.status === 'EDIT' ? (
    <input
      className="input"
      style={{ height: 26 }}
      defaultValue={rowData[dataIndex]}
      onChange={(event) => {
        onChange && onChange(rowData.id, dataIndex, event.target.value);
      }}
    />
  ) : (
    rowData[dataIndex]
  );
};

const ActionCell = ({ rowData, onClick }) => {
  return (
    <a
      onClick={() => {
        onClick && onClick(rowData.id);
      }}
    >
      {rowData.status === 'EDIT' ? 'Save' : 'Edit'}
    </a>
  );
};

class EditTable extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      data: fakeData.filter((item, index) => index < 20),
    };
    this.handleChange = this.handleChange.bind(this);
    this.handleEditState = this.handleEditState.bind(this);
  }
  handleChange(id, key, value) {
    const { data } = this.state;
    // 可使用 _.clone
    const nextData = [...data];
    nextData.find((item) => item.id === id)[key] = value;
    this.setState({
      data: nextData,
    });
  }
  handleEditState(id) {
```

## 组合列

在某些情况下，需要合并列来组织数据之间的关系，设置 colSpan 属性，同时通过 children 设置表头分组。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { PerformanceTable } from 'choerodon-ui/pro';

class FixedColumnTable extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      data: fakeDataForColSpan,
    };
  }

  render() {
    const columns = [
      {
        title: 'Id',
        dataIndex: 'id',
        key: 'id',
        width: 70,
        verticalAlign: 'middle',
        fixed: true,
      },
      {
        header: '基本信息',
        type: 'ColumnGroup',
        align: 'center',
        verticalAlign: 'middle',
        fixed: true,
        children: [
          {
            title: '姓',
            dataIndex: 'lastName',
            key: 'lastName',
            width: 150,
            resizable: true,
          },
          {
            title: '名',
            dataIndex: 'firstName',
            key: 'firstName',
            width: 150,
            resizable: true,
          },
          {
            title: '邮箱',
            dataIndex: 'email',
            key: 'email',
            width: 200,
            resizable: true,
          },
```

## 自动高度

自适应高度。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { PerformanceTable } from 'choerodon-ui/pro';

class AutoHeightTable extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      data: fakeData,
    };
  }

  render() {
    const columns = [
      {
        title: 'Id',
        dataIndex: 'id',
        key: 'id',
        width: 70,
        fixed: true,
      },
      {
        title: '姓名',
        dataIndex: 'firstName',
        key: 'firstName',
        width: 130,
        resizable: true,
        onResize: (columnWidth, dataKey) => {
          console.log(columnWidth, dataKey);
        },
      },
      {
        title: '城市',
        dataIndex: 'city',
        key: 'city',
        width: 200,
      },
      {
        title: '街道',
        dataIndex: 'street',
        key: 'street',
        width: 300,
      },
      {
        title: '公司',
        dataIndex: 'companyName',
        key: 'companyName',
        width: 300,
      },
      {
```

## 虚拟滚动

虚拟滚动，大数据表格。

```javascript
import React, { useEffect, useState } from 'react';
import ReactDOM from 'react-dom';
import { PerformanceTable, Button } from 'choerodon-ui/pro';

const LargeListsTable = () => {
  const tableRef = React.createRef();
  const [fakeLargeData, setFakeLargeData] = useState([]);
  const columns = [
    {
      title: 'Id',
      dataIndex: 'id',
      key: 'id',
      width: 70,
      fixed: true,
    },
    {
      title: '姓',
      dataIndex: 'lastName',
      key: 'lastName',
      width: 150,
    },
    {
      title: '名',
      dataIndex: 'firstName',
      key: 'firstName',
      width: 150,
    },
    {
      title: '城市',
      dataIndex: 'city',
      key: 'city',
      width: 300,
    },
    {
      title: '街道',
      dataIndex: 'street',
      key: 'street',
      width: 300,
    },
    {
      title: '公司',
      dataIndex: 'companyName',
      key: 'companyName',
      width: 300,
    },
  ];

  useEffect(() => {
    fetch('../data/fakeLargeData.json')
      .then((response) => response.json())
```

## 固定横向滚动条页面底部

固定横向滚动条页面底部。

⬇️ Scroll down the page ⬇️

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { PerformanceTable } from 'choerodon-ui/pro';

class AffixHorizontalScrollbarTable extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      data: fakeData,
    };
  }

  render() {
    const columns = [
      {
        title: 'Id',
        dataIndex: 'id',
        key: 'id',
        width: 70,
        fixed: true,
      },
      {
        title: '姓名',
        dataIndex: 'firstName',
        key: 'firstName',
        width: 130,
        resizable: true,
        onResize: (columnWidth, dataKey) => {
          console.log(columnWidth, dataKey);
        },
      },
      {
        title: '城市',
        dataIndex: 'city',
        key: 'city',
        width: 200,
      },
      {
        title: '街道',
        dataIndex: 'street',
        key: 'street',
        width: 300,
      },
      {
        title: '公司',
        dataIndex: 'companyName',
        key: 'companyName',
        width: 300,
      },
      {
```

## 合并单元格

合并单元格。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { PerformanceTable } from 'choerodon-ui/pro';

const transformData = (data) => {
  const rowCombineArr = [];
  let currentName = null;
  let repeatNum = 0;
  let repeatStart = 0;
  for (let i = 0; i < data.length; i++) {
    const record = data[i];
    // 根据name进行合并
    const { companyName } = record;
    if (currentName === null) {
      currentName = companyName;
      repeatNum = 1;
      repeatStart = i;
      rowCombineArr[repeatStart] = 1;
    } else if (currentName === companyName) {
      rowCombineArr[i] = 0;
      repeatNum += 1;
    } else {
      currentName = null;
      rowCombineArr[repeatStart] = repeatNum;
      repeatNum = 0;
      i -= 1;
    }
    if (i === data.length - 1) {
      rowCombineArr[repeatStart] = repeatNum;
    }
  }
  return rowCombineArr;
};
const rowCombineArr = transformData(fakeDataForColSpan);

class FixedColumnTable extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      data: fakeDataForColSpan,
    };
  }

  render() {
    const columns = [
      {
        title: 'Id',
        dataIndex: 'id',
        key: 'id',
        width: 70,
```

## 拖拽

```javascript
import { PerformanceTable, Icon } from 'choerodon-ui/pro';
import React from 'react';
import ReactDOM from 'react-dom';
import { useDrag, useDrop, DndProvider } from 'react-dnd';
// import { HTML5Backend } from 'react-dnd-html5-backend';

const { Column, Cell, HeaderCell } = PerformanceTable;

const style = {
  border: '1px dashed gray',
  cursor: 'move',
  padding: '0 0.1rem',
};

const ItemTypes = {
  COLUMN: 'column',
  ROW: 'row',
};

function DraggableHeaderCell({ children, onDrag, id, ...rest }) {
  const ref = React.useRef(null);

  const [{ canDrop, isOver }, drop] = useDrop({
    accept: ItemTypes.COLUMN,
    collect: (monitor) => ({
      isOver: monitor.isOver(),
      canDrop: monitor.canDrop(),
    }),
    drop(item, _monitor) {
      onDrag(item.id, id);
    },
  });

  const [{ isDragging }, drag] = useDrag({
    item: { id, type: ItemTypes.COLUMN },
    collect: (monitor) => ({
      isDragging: monitor.isDragging(),
    }),
  });
  const opacity = isDragging ? 0 : 1;
  const isActive = canDrop && isOver;

  drag(drop(ref));

  const styles = {
    ...style,
    opacity,
    background: isActive ? '#ddd' : null,
  };
```

## 动态筛选条

queryBar type 设为 filterBar，查询条件为无边框可动态配置筛选条，结合后端标准接口可实现筛选列表保存。

```javascript
import React, { useEffect, useMemo, useState } from 'react';
import ReactDOM from 'react-dom';
import { PerformanceTable, Button, DataSet } from 'choerodon-ui/pro';

const optionData = [
  { text: '男', value: 'M' },
  { text: '女', value: 'F' },
];

const Table = () => {
  const tableRef = React.createRef();
  const [fakeLargeData, setFakeLargeData] = useState([]);
  const optionDs = useMemo(
    () =>
      new DataSet({
        data: optionData,
        selection: 'single',
      }),
    [],
  );

  const ds = useMemo(
    () =>
      new DataSet({
        queryFields: [
          { name: 'name', type: 'string', label: '姓名' },
          { name: 'enable', type: 'boolean', label: '是否开启' },
          { name: 'age', type: 'number', label: '年龄' },
          {
            name: 'sex.text',
            type: 'string',
            label: '性别',
            textField: 'text',
            valueField: 'value',
            options: optionDs, // 下拉框组件的菜单数据集
            defaultValue: 'F',
          },
          { name: 'date.startDate', type: 'date', label: '开始日期' },
          {
            name: 'sexMultiple',
            type: 'string',
            label: '性别（多值）',
            lookupCode: 'HR.EMPLOYEE_GENDER',
            multiple: true,
          },
        ],
      }),
    [],
  );

  const handleQuery = (props) => {
    console.log('handleQuery', props);
```

## 用户个性化

支持对列的各项属性进行配置并个性化存储。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { PerformanceTable, Button } from 'choerodon-ui/pro';

class App extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      sortColumn: 'id',
      data: fakeData,
      hid: true,
      checkValues: [],
    };
    this.handleSortColumn = this.handleSortColumn.bind(this);
  }

  getData() {
    const { data, sortColumn, sortType } = this.state;

    if (sortColumn && sortType) {
      return data.sort((a, b) => {
        let x = a[sortColumn];
        let y = b[sortColumn];
        if (typeof x === 'string') {
          x = x.charCodeAt();
        }
        if (typeof y === 'string') {
          y = y.charCodeAt();
        }
        if (sortType === 'asc') {
          return x - y;
        } else {
          return y - x;
        }
      });
    }
    return data;
  }

  handleSortColumn(sortColumn, sortType) {
    this.setState({
      loading: true,
    });

    setTimeout(() => {
      console.log(sortColumn);
      this.setState({
        sortColumn,
```

## API

### PerformanceTable

| 属性名称 | 类型 | 描述/版本 |
| --- | --- | --- |
| columns | Column[] | 描述表格列的配置描述，具体项见下表 |
| affixHeader | boolean,number | 描述将表头固定到页面上的指定位置 |
| affixHorizontalScrollbar | boolean,number | 描述将横向滚动条固定在页面底部的指定位置 |
| autoHeight | boolean | 描述自动高度 |
| bodyRef | React.Ref | 描述表格主体部分上的 ref |
| bordered | boolean(true) | 描述表格边框 |
| data * | Array<Object> | 描述表格数据 |
| defaultExpandAllRows | boolean | 描述默认展开所有节点 |
| defaultExpandedRowKeys | string[] | 描述通过 rowKey 指定默认展开的行 |
| defaultSortType | enum: 'desc', 'asc' | 描述排序类型 |
| expandedRowKeys | string[] | 描述通过 rowKey 指定展开的行 (受控) |
| headerHeight | number(33) | 描述表头高度 |
| height | number(200) | 描述高度 |
| hover | boolean(true) | 描述表格的行设置鼠标悬停效果 |
| isTree | boolean | 描述是否展示为树表格 |
| loading | boolean | 描述显示 loading 状态 |
| locale | object | 描述本地化语言配置 |
| minHeight | number(0) | 描述最小高度 |
| onDataUpdated | (nextData: object[], scrollTo: (coord: { x: number; y: number }) => void) => void | 描述数据更新后的回调函数 |
| onExpandChange | (expanded:boolean, rowData:object) => void | 描述树形表格，在展开节点的回调函数 |
| onRowClick | (rowData:object) => void | 描述行点击后的回调函数， 返回rowData |
| onScroll | (scrollX:object, scrollY:object) => void | 描述滚动条滚动时候的回调函数 |
| onSortColumn | (dataKey:string, sortType:string) => void | 描述点击排序列的回调函数，返回sortColumn,sortType这两个值 |
| renderEmpty | (info: React.Node) => React.Node | 描述自定义渲染数据为空的状态 |
| renderLoading | (loading: React.Node) => React.Node | 描述自定义渲染数据加载中的状态 |
| renderRowExpanded | (rowData?: Object) => React.Node | 描述自定义可以展开区域的内容 |
| renderTreeToggle | (icon:node, rowData:object, expanded:boolean) => node | 描述树形表格，在展开节点的回调函数 |
| rowClassName | string , (rowData:object) => string | 描述为行自定义 className |
| rowExpandedHeight | number(100) | 描述设置可展开区域的高度 |
| rowHeight | (rowData:object) => number, number(33) | 描述行高 |
| rowKey | string('key') | 描述每一个行对应的data中的唯一key |
| shouldUpdateScroll | boolean(true) | 描述数据更新后更新滚动条位置 |
| showHeader | boolean(true) | 描述显示表头 |
| showScrollArrow | boolean(false) | 描述显示滚动条箭头 |
| sortColumn | string | 描述排序列名称 |
| sortType | enum: 'desc', 'asc' | 描述排序类型（受控） |
| clickScrollLength | object({horizontal?: 100;vertical?: 33;}) | 描述滚动条箭头点击滚动距离 |
| virtualized | boolean | 描述呈现大表格数据 |
| width | number | 描述宽度 |
| wordWrap | boolean | 描述单元格自动换行 |
| highLightRow | boolean(true) | 描述点击行显示高亮行, 开启虚拟滚动时需指定 rowKey版本1.4.1 |
| queryBar | queryBarProps | 描述查询条版本1.4.2 |
| toolbar | toolbarProps | 描述工具栏版本1.4.2 |
| toolBarRender | (props: object) => React.ReactNode[] | 描述工具栏渲染 |
| columnHideable | boolean(true) | 描述可调整列显示, customizable true 才起作用 |
| columnTitleEditable | boolean | 描述可编辑列标题, customizable true 才起作用版本1.4.3 |
| columnDraggable | boolean(false) | 描述列拖拽, customizable true 才起作用版本1.4.3 |
| customizable | boolean | 描述是否显示个性化设置入口按钮 |
| customizedCode | string | 描述个性化编码，设置后默认将会存储列拖拽等个性化设置更改到 localStorage，如果要存储到后端, 请重写全局配置中的表格个性化钩子： customizedSave customizedLoad版本1.4.3 |
| rowSelection(1.4.4) | object | 描述表格行是否可选择，配置项 |
| rowDraggable(1.4.4) | boolean(false) | 描述行拖拽，实现行的拖拽 |
| onDragEnd(1.4.4) | (resultDrag: DropResult, provided: ResponderProvided, data) => void | 描述完成拖拽后的触发事件 |
| onDragEndBefore(1.4.4) | (resultDrag: DropResult, provided: ResponderProvided) => void | 描述完成拖拽前的触发事件 |
| onDragStart(1.5.0-beta.0) | (initial: DragStart, provided: ResponderProvided) => void | 描述拖拽前触发事件 |
| components | TableComponents | 描述覆盖默认的 table 元素 |

### Form methods

- scrollTop

垂直滚动条滚动到指定位置

```ts
scrollTop: (top: number) => void;
```

- scrollLeft

横向滚动条滚动到指定位置

```ts
scrollLeft: (left: number) => void;
```

### Column

| 属性名称 | 类型 | 描述 |
| --- | --- | --- |
| align | enum: 'left','center','right' | 描述对齐方式 |
| colSpan | number | 描述合并列单元格，当被合并列的 dataKey 对应的值为 null 或者 undefined时，才会合并。 |
| fixed | boolean, 'left', 'right' | 描述固定列 |
| flexGrow | number | 描述设置列宽自动调节，当设置了 flexGrow 就不能设置 resizable width 属性 |
| minWidth | number(200) | 描述当使用了 flexGrow 以后，可以通过 minWidth 设置一个最小宽度 |
| onResize | (columnWidth?: number, dataKey?: string) => void | 描述列宽改变后的回调 |
| resizable | boolean | 描述可自定义调整列宽 |
| sortable | boolean | 描述可排序 |
| treeCol | boolean | 描述指定列显示为 Tree |
| verticalAlign | enum: 'top', 'middle', 'bottom' | 描述垂直对齐方式 |
| width | number | 描述列宽 |
| hidden | boolean | 描述隐藏 |
| hideable | boolean(true) | 描述是否可隐藏 |
| titleEditable | boolean(true) | 描述个性化是否可编辑列头 |
| onCell(1.4.4) | ({ rowData, dataIndex, rowIndex }) => object | 描述设置单元格属性 |
| render | ({ rowData, dataIndex, rowIndex }) => ReactNode | 描述覆盖渲染单元格内容 |

sortable是用来定义该列是否可排序，但是根据什么key排序需要 在Cell设置一个dataKey这里的排序是服务端排序，所以需要在<Table>的onSortColumn回调函数中处理逻辑，回调函数会返回sortColumn,sortType这两个值。

### ColumnGroup

| 属性名称 | 类型 | 描述 |
| --- | --- | --- |
| align | enum: 'left','center','right' | 描述对齐方式 |
| fixed | boolean, 'left', 'right' | 描述固定列组 |
| verticalAlign | enum: 'top', 'middle', 'bottom' | 描述垂直对齐方式 |
| header | React.ReactNode | 描述分组表头 |

### Cell

| 属性名称 | 类型 | 描述 |
| --- | --- | --- |
| dataKey | string | 描述数据绑定的 key ，同时也是排序的 |
| rowData | object | 描述行数据 |
| rowIndex | number | 描述行号 |
| rowSpan(1.4.4) | number | 描述行合并,设置为 时，不渲染 |

分页请结合 Pagination 组件。

### toolBarProps

| 属性名称 | 类型 | 描述 |
| --- | --- | --- |
| header | React.ReactNode | 描述表格标题 |
| hideToolbar | boolean | 描述是否显示工具栏 |
| buttons | React.ReactNode[] | 描述工具栏右侧操作区 |
| settings | (ReactNode \| Setting)[] | 描述工作栏右侧设置区 |

### queryBarProps

| 属性名称 | 类型 | 描述 |
| --- | --- | --- |
| type | TableQueryBarType: filter, professionalBar | 描述查询条类型 |
| renderer | (props: TableQueryBarHookProps) => React.ReactNode | 描述渲染覆盖 |
| dataSet | DataSet | 描述数据源 |
| queryFormProps | FormProps | 描述查询条表单属性 |
| defaultExpanded | Boolean | 描述是否默认展开 |
| queryDataSet | DataSet | 描述查询数据源 |
| queryFields | React.ReactElement[] | 描述自定义查询字段组件或默认组件属性 |
| queryFieldsLimit | ReactElement | 描述显示的查询字段的数量 |
| onQuery | (props: object) => void | 描述查询回调 |
| onReset | () => void | 描述重置回调 |

### rowSelection

选择功能的配置，使用请指明 rowKey。

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| columnWidth | 自定义列表选择框宽度 | 类型string\|number默认值60px |
| columnTitle | 自定义列表选择框标题 | 类型string\|React.ReactNode |
| columnIndex | 自定义列表选择框列顺序 | 类型number |
| fixed | 把选择框列固定在左边 | 类型boolean默认值left |
| getCheckboxProps | 选择框的默认属性配置 | 类型Function(record) |
| hideDefaultSelections | 自定义选择项时去掉『全选』『反选』两个默认选项 | 类型boolean默认值false |
| selectedRowKeys | 指定选中项的 key 数组，需要和 onChange 进行配合 | 类型string[]\|number[]默认值[] |
| selections | 自定义选择项配置项, 设为true时使用默认选择项 | 类型object[]\|boolean默认值true |
| type | 多选/单选，checkboxorradio | 类型string默认值checkbox |
| onChange | 选中项发生变化时的回调 | 类型Function(selectedRowKeys, selectedRows) |
| onSelect | 用户手动选择/取消选择某行的回调 | 类型Function(record, selected, selectedRows, nativeEvent) |
| onSelectAll | 用户手动选择/取消选择所有行的回调 | 类型Function(selected, selectedRows, changeRows) |
| onSelectInvert | 用户手动选择反选的回调 | 类型Function(selectedRows) |

使用请指明 rowKey。

### selection

| 属性名 | 说明 | 类型 |
| --- | --- | --- |
| key | React 需要的 key，建议设置 | 类型string |
| text | 选择项显示的文字 | 类型string\|React.ReactNode |
| onSelect | 选择项点击回调 | 类型Function(changeableRowKeys) |

### tablecomponents

| 属性名称 | 类型 | 描述 |
| --- | --- | --- |
| table | ReactNode | 描述覆盖表格组件 |
| header | { wrapper: ReactNode; row: ReactNode; cell: ReactNode; } | 描述覆盖表格 header 组件 |
| body | { wrapper: ReactNode; row: ReactNode; cell: ReactNode; } | 描述覆盖表格 body 组件 |
