---
source: hzero-dev-skill/references/llms.txt
file: WaterMark.md
originalPath: doc\WaterMark.md
---

# WaterMark 水印组件

## 何时使用

一种数字保护的手段，需要能证明本人或者公司的产品版权即可在指定容器上添加水印

## 代码演示

## 文字水印

水印的基础使用。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { WaterMark } from 'choerodon-ui';

ReactDOM.render(
  <>
    <WaterMark content="Choerodon-ui" gapX={100} gapY={100} height={50}>
      <div style={{ height: 500 }} />
    </WaterMark>
  </>,
  document.getElementById('container'),
);
```

## 前置水印

水印组件默认实现为前置水印，即设想水印会显示在内容的上方，zIndex 默认设置为 9，如果你不希望水印遮挡上层内容，可以调整该值到小于上层内容的 zIndex。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { WaterMark } from 'choerodon-ui';
import { Table, DataSet } from 'choerodon-ui/pro';

class App extends React.Component {
  userDs = new DataSet({
    primaryKey: 'userid',
    name: 'user',
    autoQuery: true,
    pageSize: 5,
    fields: [
      {
        name: 'userid',
        type: 'string',
        label: '编号',
        required: true,
      },
      {
        name: 'name',
        type: 'intl',
        label: '姓名',
      },
      {
        name: 'age',
        type: 'number',
        label: '年龄',
        max: 100,
        step: 1,
      },
      {
        name: 'sex',
        type: 'string',
        label: '性别',
        lookupCode: 'HR.EMPLOYEE_GENDER',
        required: true,
      },
      { name: 'enable', type: 'boolean', label: '是否开启' },
    ],
  });

  get columns() {
    return [
      { name: 'userid' },
      { name: 'name', editor: true },
      { name: 'age', editor: true },
```

## 指定容器渲染

使用 getContainer 属性指定容器渲染。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { WaterMark } from 'choerodon-ui';

ReactDOM.render(
  <>
    <WaterMark
      content="Choerodon-ui"
      getContainer={() => document.getElementById('water-mark')}
    />
    <div style={{ height: 500 }} id="water-mark" />
  </>,
  document.getElementById('container'),
);
```

## 图片水印

显示图片的水印

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { WaterMark } from 'choerodon-ui';

ReactDOM.render(
  <WaterMark
    height={200}
    width={200}
    image="https://gimg2.baidu.com/image_search/src=http%3A%2F%2Fpic1.zhimg.com%2Fv2-8c8d380247c1b2f6eaaef1cdbe3a3081_xs.jpg%3Fsource%3D172ae18b&refer=http%3A%2F%2Fpic1.zhimg.com&app=2002&size=f9999,10000&q=a80&n=0&g=0n&fmt=auto?sec=1663752192&t=89fab4f5bc22f04a744676288517002c"
    markStyle={{ opacity: 0.2 }}
  >
    <div style={{ height: 500 }}>
      <p>
        Lorem ipsum dolor sit, amet consectetur adipisicing elit. Quisquam
        aliquid perferendis, adipisci dolorum officia odio natus facere cumque
        iusto libero repellendus praesentium ipsa cupiditate iure autem eos
        repudiandae delectus totam?
      </p>
      <p>
        Lorem ipsum dolor sit amet consectetur adipisicing elit. Illo
        praesentium, aperiam numquam voluptatibus asperiores odio? Doloribus
        saepe, eligendi facere inventore culpa, exercitationem explicabo earum
        laborum deleniti reiciendis deserunt accusantium ullam.
      </p>
      <p>
        Lorem ipsum dolor sit amet consectetur adipisicing elit. Officia
        voluptas numquam impedit architecto facilis aliquam at assumenda,
        nostrum explicabo accusantium ipsam error provident voluptate molestias
        magnam quisquam excepturi illum sit!
      </p>
      <p>
        Lorem ipsum dolor sit amet consectetur adipisicing elit. Aperiam,
        accusantium quo corporis fugit possimus quaerat ad consequatur veniam
        voluptatum ut cumque illo beatae. Magni assumenda eligendi itaque eum
        voluptate non!
      </p>
    </div>
  </WaterMark>,
  document.getElementById('container'),
);
```

## API

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| width | 水印的宽度 | 类型number默认值120 |
| height | 水印的高度 | 类型number默认值64 |
| rotate | 水印绘制时，旋转的角度，单位 ° | 类型number默认值-22 |
| image | 图片源，建议导出 2 倍或 3 倍图，优先使用图片渲染水印 | 类型string默认值- |
| zIndex | 追加的水印元素的 z-index | 类型number默认值9 |
| content | 水印文字内容 | 类型string默认值- |
| markStyle | 水印文字样式 | 类型{ color: string; fontStyle:none\|normal\|italic\|oblique; fontFamily: fontWeight:normal\|light\|weight\| number; fontSize: size opacity: }默认值{ 'rgba(0,0,0,.15)', fontStyle: 'normal', fontWeight: ... |
| markClassName | 水印层的类名 | 类型string默认值- |
| gapX | 水印之间的水平间距 | 类型number默认值212 |
| gapY | 水印之间的垂直间距 | 类型number默认值222 |
| offsetLeft | 水印在 canvas 画布上绘制的水平偏移量, 正常情况下，水印绘制在中间位置, 即offsetTop = gapX / 2 | 类型number默认值offsetTop gapX |
| offsetTop | 水印在 canvas 画布上绘制的垂直偏移量，正常情况下，水印绘制在中间位置, 即offsetTop = gapY / 2 | 类型number默认值offsetTop gapY |
| enable | 是否启用 | 类型boolean默认值true |
| removeable | 是否可移除，设置为 true 则可以通过浏览器控制台对水印 Dom 节点进行删除或者样式属性进行修改 | 类型boolean默认值false |
