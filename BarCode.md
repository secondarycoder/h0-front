---
source: hzero-dev-skill/references/llms.txt
file: BarCode.md
originalPath: doc\BarCode.md
---

# BarCode 条码

展示二维码或条码

## 何时使用

用于将信息存储在二维码或条形码中。

1.5.0 版本新增组件。

## 代码演示

## 二维码

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { BarCode } from 'choerodon-ui';

ReactDOM.render(
  <BarCode value="我是二维码" />,
  document.getElementById('container'),
);
```

## 条形码

设置type='bar'可以显示条形码。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { BarCode } from 'choerodon-ui';

class Demo extends React.Component {
  constructor() {
    super();
    this.state = {};
  }

  render() {
    return <BarCode type="bar" value="123456789" />;
  }
}

ReactDOM.render(<Demo />, document.getElementById('container'));
```

## 设置颜色

可以对二维码/条形码设置背景色或者前景色。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { BarCode } from 'choerodon-ui';

class Demo extends React.Component {
  constructor() {
    super();
    this.state = {};
  }

  render() {
    return (
      <div
        style={{ display: 'flex', width: 400, justifyContent: 'space-around' }}
      >
        <BarCode
          value="我是一个有颜色的二维码"
          bgColor="#3f51b5"
          fgColor="#FFFFFF"
        />
        <BarCode
          type="bar"
          value="123456789"
          bgColor="#3f51b5"
          fgColor="#FFFFFF"
        />
      </div>
    );
  }
}

ReactDOM.render(<Demo />, document.getElementById('container'));
```

## 设置图片

在二维码中设置图片。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { BarCode } from 'choerodon-ui';

ReactDOM.render(
  <BarCode
    value="我是一个有图片的二维码"
    imageSettings={{
      src:
        'https://zos.alipayobjects.com/rmsportal/jkjgkEfvpUPVyRjUImniVslZfWPnJuuZ.png',
      height: 30,
      width: 30,
      excavate: true,
    }}
  />,
  document.getElementById('container'),
);
```

## 下载二维码

可以把二维码当做图片下载下来。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { BarCode } from 'choerodon-ui';

class App extends React.Component {
  download = () => {
    const canvas = document.querySelector('.HpQrcode > canvas');
    this.downloadRef.href = canvas.toDataURL();
    this.downloadRef.download = 'QRCode.png';
  };

  render() {
    return (
      <div className="HpQrcode">
        <div style={{ margin: '10 0' }}>
          <a
            ref={(ref) => {
              this.downloadRef = ref;
            }}
            onClick={this.download}
          >
            点击这里下载二维码
          </a>
        </div>
        <BarCode value="我是二维码" />
      </div>
    );
  }
}

ReactDOM.render(<App />, document.getElementById('container'));
```

## 自定义条形码样式

使用option 参数可以自定义条形码样式。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { BarCode } from 'choerodon-ui';

class Demo extends React.Component {
  constructor(props) {
    super(props);
    this.state = {};
  }

  render() {
    const option = {
      width: 3,
      height: 50,
      text: 'Hi',
      textAlign: 'left',
      textPosition: 'top',
      textMargin: 15,
      fontSize: 24,
    };

    return <BarCode type="bar" value="123456789" option={option} />;
  }
}

ReactDOM.render(<Demo />, document.getElementById('container'));
```

## API

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| value | 文本字符串 | 类型string |
| renderAs | 渲染方式 | 类型'canvas' 'svg'默认值canvas |
| size | 二维码大小 | 类型number默认值128 |
| bgColor | 背景色 | 类型string默认值#FFFFFF |
| fgColor | 前景色 | 类型string默认值#000000 |
| level | 二维码容错等级 | 类型string 可选值 ('L' 'M' 'Q' 'H')默认值L |
| includeMargin | 二维码是否有外边距 | 类型boolean默认值false |
| imageSettings | 二维码图片设置 | 类型object |
| option | 条形码选项,参考option | 类型object |

### option

用于设置条形码参数。

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| format | 条形码格式类型 | 类型string默认值auto (CODE128) |
| displayValue | 是否显示文本 | 类型boolean默认值true |
| text | 显示文本 | 类型string |
| width | 宽度 | 类型number默认值2 |
| height | 高度 | 类型number默认值100 |
| font | 字体 | 类型string默认值monospace |
| textAlign | 文本排列方式 | 类型string默认值center |
| textPosition | 文本位置 | 类型string默认值bottom |
| textMargin | 字体间距 | 类型number默认值2 |
| fontSize | 字体大小 | 类型number默认值20 |
| background | 背景颜色（优先级高于bgColor） | 类型string默认值#ffffff |
| lineColor | 线条颜色（颜色高于fgColor） | 类型string默认值#000000 |
| margin | 边距（包含上下左右） | 类型number默认值10 |
| marginTop | 上边距 | 类型number |
| marginRight | 右边距 | 类型number |
| marginBottom | 下边距 | 类型number |
| marginLeft | 左边距 | 类型number |
