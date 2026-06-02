---
source: hzero-dev-skill/references/llms.txt
file: Picture.md
originalPath: doc\Picture.md
---

# Picture 图片

## 何时使用

当用户需要图片展示时。

1.4.4 版本新增组件。

## 代码演示

## 基本使用

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Picture, Row, Col, SelectBox } from 'choerodon-ui/pro';

const { Option } = SelectBox;
const App = () => {
  const [objectFit, setObjectFit] = React.useState('fill');
  const [objectPosition, setObjectPosition] = React.useState('center');
  return (
    <Row>
      <Col span={24}>
        <div style={{ marginBottom: 20 }}>
          <SelectBox
            label="objectFit"
            value={objectFit}
            onChange={setObjectFit}
            labelLayout="float"
          >
            <Option value="fill">fill</Option>
            <Option value="contain">contain</Option>
            <Option value="cover">cover</Option>
            <Option value="none">none</Option>
            <Option value="scale-down">scale-down</Option>
          </SelectBox>
        </div>
      </Col>
      <Col span={24}>
        <SelectBox
          label="objectPosition"
          value={objectPosition}
          onChange={setObjectPosition}
          labelLayout="float"
        >
          <Option value="center">center</Option>
          <Option value="top">top</Option>
          <Option value="bottom">bottom</Option>
          <Option value="left">left</Option>
          <Option value="right">right</Option>
        </SelectBox>
      </Col>
      <Col span={12}>
        <Picture
          border
          src="https://zos.alipayobjects.com/rmsportal/jkjgkEfvpUPVyRjUImniVslZfWPnJuuZ.png"
          width={200}
          height={100}
```

## 图片组

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Picture } from 'choerodon-ui/pro';

const App = () => {
  return (
    <Picture.Provider>
      <Picture
        src="https://zos.alipayobjects.com/rmsportal/jkjgkEfvpUPVyRjUImniVslZfWPnJuuZ.png"
        width={100}
        height={100}
        objectFit="contain"
        block={false}
        index={0}
        lazy
      />
      <Picture
        style={{ backgroundColor: '#000' }}
        src="https://choerodon.io/img/nav/logo.png"
        width={100}
        height={100}
        objectFit="contain"
        block={false}
        index={1}
        lazy
      />
    </Picture.Provider>
  );
};

ReactDOM.render(<App />, document.getElementById('container'));
```

## 懒加载

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Picture } from 'choerodon-ui/pro';

const App = () => {
  return (
    <div style={{ height: 200, width: 200, overflow: 'auto' }}>
      <Picture
        style={{ marginTop: 300 }}
        src="https://zos.alipayobjects.com/rmsportal/jkjgkEfvpUPVyRjUImniVslZfWPnJuuZ.png"
        width={100}
        height={100}
        lazy
      />
    </div>
  );
};

ReactDOM.render(<App />, document.getElementById('container'));
```

## 状态

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Picture } from 'choerodon-ui/pro';

const App = () => {
  return (
    <>
      <Picture border block={false} width={100} height={100} />
      <Picture src="unkown" border block={false} width={100} height={100} />
      <Picture status="empty" border block={false} width={100} height={100} />
      <Picture status="error" border block={false} width={100} height={100} />
      <Picture status="loading" border block={false} width={100} height={100} />
    </>
  );
};

ReactDOM.render(<App />, document.getElementById('container'));
```

## API

| 属性 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| width | 宽度 | 类型number |
| height | 高度 | 类型number |
| src | 路径 | 类型string |
| border | 边框 | 类型boolean |
| block | 块级图片 | 类型boolean默认值true |
| lazy | 懒加载 | 类型boolean |
| modalProps | 图片预览弹窗属性，详情见ModalProps | 类型ModalProps版本1.6.2 |
| preview | 可预览 | 类型boolean默认值true |
| previewUrl | 预览时的路径， 默认为src | 类型string |
| downloadUrl | 预览时的下载路径 | 类型string Function版本1.5.1 |
| previewTarget | 预览方式，若设置则通过 a 标签来预览， 默认是弹窗预览 | 类型string |
| index | 序号, 配合Picture.Provider进行组预览 | 类型number |
| status | 状态 | 类型'empty' 'loaded' 'error' 'loading' |
| objectFit | 填充方式,ObjectFit | 类型ObjectFit默认值'fill' |
| objectPosition | 指定图片在容器中的位置。 | 类型'top' 'right' 'bottom' 'left' 'center' string默认值'center' |
| sources | 根据媒体查询显示不同的图片，IE 不支持，Source | 类型Source[] |
| children | 代替图片渲染 | 类型ReactNode |

### Picture.Provider

图片组预览提供者

| 属性 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| modalProps | 图片预览弹窗属性，详情见ModalProps | 类型ModalProps版本1.6.2 |

### Picture.Context

图片组预览上下文

| 属性 | 说明 | 类型/默认值 |
| --- | --- | --- |
| preview(index) | 打开预览 | 类型Function |

### ObjectFit

| 属性 | 说明 |
| --- | --- |
| fill | 不保证保持原有的比例，内容拉伸填充整个内容容器。 |
| contain | 保持原有尺寸比例。内容被缩放。 |
| cover | 保持原有尺寸比例。但部分内容可能被剪切。 |
| none | 保留原有元素内容的长度和宽度，也就是说内容不会被重置。 |
| scale-down | 保持原有尺寸比例。内容的尺寸与 none contain 中的一个相同，取决于它们两个之间谁得到的对象尺寸会更小一些。 |

### Source

| 属性 | 说明 | 类型/默认值 |
| --- | --- | --- |
| media | 媒体查询， 如(min-width: 800) | 类型string |
| srcset | 图片路径， 当媒体查询匹配时显示 | 类型string |
