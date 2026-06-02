---
source: hzero-dev-skill/references/llms.txt
file: Carousel.md
originalPath: doc\Carousel.md
---

# Carousel 走马灯

旋转木马，一组轮播的区域。

## 何时使用

- 当有一组平级的内容。
- 当内容空间不足时，可以用走马灯的形式进行收纳，进行轮播展现。
- 常用于一组图片或卡片轮播。

## 代码演示

## 基本

最简单的用法。

### 4

### 1

### 2

### 3

### 4

### 1

### 2

### 3

### 4

- 1
- 2
- 3
- 4

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Carousel } from 'choerodon-ui';

function onChange(a, b, c) {
  console.log(a, b, c);
}

ReactDOM.render(
  <Carousel className="c7n-slick-slide" afterChange={onChange} arrows>
    <div>
      <h3>1</h3>
    </div>
    <div>
      <h3>2</h3>
    </div>
    <div>
      <h3>3</h3>
    </div>
    <div>
      <h3>4</h3>
    </div>
  </Carousel>,
  document.getElementById('container'),
);
```

## 垂直

- 1
- 2
- 3
- 4

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Carousel } from 'choerodon-ui';

ReactDOM.render(
  <Carousel
    vertical
    draggable
    theme="dark"
    verticalSwiping
    style={{ height: 200 }}
    className="pic-carousel"
  >
    <div>
      <div>
        <img alt="1" src="http://placekitten.com/g/400/200" />
      </div>
    </div>
    <div>
      <div>
        <img alt="2" src="http://placekitten.com/g/400/200" />
      </div>
    </div>
    <div>
      <div>
        <img alt="3" src="http://placekitten.com/g/400/200" />
      </div>
    </div>
    <div>
      <div>
        <img alt="4" src="http://placekitten.com/g/400/200" />
      </div>
    </div>
  </Carousel>,
```

## 渐显

切换效果为渐显。

### 1

### 2

### 3

### 4

- 1
- 2
- 3
- 4

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Carousel } from 'choerodon-ui';

ReactDOM.render(
  <Carousel effect="fade" className="c7n-slick-slide">
    <div>
      <h3>1</h3>
    </div>
    <div>
      <h3>2</h3>
    </div>
    <div>
      <h3>3</h3>
    </div>
    <div>
      <h3>4</h3>
    </div>
  </Carousel>,
  document.getElementById('container'),
);
```

## 自动切换

定时切换下一张。

### 4

### 1

### 2

### 3

### 4

### 1

### 2

### 3

### 4

- 1
- 2
- 3
- 4

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Carousel } from 'choerodon-ui';

ReactDOM.render(
  <Carousel autoplay className="c7n-slick-slide">
    <div>
      <h3>1</h3>
    </div>
    <div>
      <h3>2</h3>
    </div>
    <div>
      <h3>3</h3>
    </div>
    <div>
      <h3>4</h3>
    </div>
  </Carousel>,
  document.getElementById('container'),
);
```

## 自定义箭头

配置 class 类名来自定义箭头样式，也可以使用 prevArrow、nextArrow 返回自定义 dom 结构样式。

### 4

### 1

### 2

### 3

### 4

### 1

### 2

### 3

### 4

- 1
- 2
- 3
- 4

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Carousel } from 'choerodon-ui';

function SampleNextArrow(props) {
  const { className, style, onClick } = props;
  return (
    <div
      className={className}
      style={{ ...style, display: 'block' }}
      onClick={onClick}
    />
  );
}

function SamplePrevArrow(props) {
  const { className, style, onClick } = props;
  return (
    <div
      className={className}
      style={{ ...style, display: 'block' }}
      onClick={onClick}
    />
  );
}

ReactDOM.render(
  <Carousel
    arrows
    className="my-class"
    prevArrow={<SamplePrevArrow />}
    nextArrow={<SampleNextArrow />}
  >
    <div>
      <h3>1</h3>
```

## 自定义指示器

配置 dotsClass 类名，可根据类名自定义指示器样式。

### 4

### 1

### 2

### 3

### 4

### 1

### 2

### 3

### 4

- 1
- 2
- 3
- 4

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Carousel } from 'choerodon-ui';

ReactDOM.render(
  <Carousel dotsClass="mydot-class" className="c7n-slick-slide">
    <div>
      <h3>1</h3>
    </div>
    <div>
      <h3>2</h3>
    </div>
    <div>
      <h3>3</h3>
    </div>
    <div>
      <h3>4</h3>
    </div>
  </Carousel>,
  document.getElementById('container'),
);
```

## API

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| afterChange | 切换面板的回调 | 类型function(current)默认值无 |
| autoplay | 是否自动切换 | 类型boolean默认值false |
| beforeChange | 切换面板的回调 | 类型function(from, to)默认值无 |
| dots | 是否显示面板指示点 | 类型boolean默认值true |
| easing | 动画效果 | 类型string默认值linear |
| effect | 动画效果函数，可取 scrollx, fade | 类型string默认值scrollx |
| vertical | 垂直显示 | 类型boolean默认值false |
| className | 组件自定义类名 | 类型string版本1.6.4 |
| dotsClass | 指示器类名 | 类型string版本1.6.4 |
| prevArrow | 自定义上一个箭头 | 类型HTMLElement版本1.6.4 |
| nextArrow | 自定义下一个箭头 | 类型HTMLElement版本1.6.4 |
| theme | 箭头和指示器主题 | 类型dark light默认值light版本1.6.4 |
| arrows | 是否显示箭头 | 类型boolean默认值false版本1.6.4 |
| dotsActionType | 指示器触发方式 | 类型[['click', 'hover']]默认值['ckick']版本1.6.4 |
| slidesToShow | 一个画面中显示多少张（可以是小数） | 类型number默认值1版本1.6.4 |
| verticalSwiping | 垂直方向拖动 | 类型boolean默认值false版本1.6.4 |
| pauseOnDotsHover | 鼠标在指示器上停止播放 | 类型boolean默认值true版本1.6.4 |
| pauseOnArrowsHover | 鼠标在箭头上停止播放 | 类型boolean默认值true版本1.6.4 |

## 方法

| 名称 | 描述 |
| --- | --- |
| goTo(slideNumber) | 切换到指定面板 |
| next() | 切换到下一面板 |
| prev() | 切换到上一面板 |

更多参数可参考：https://github.com/akiran/react-slick

## Q&A

- 拖动的过程出现画面卡住一半的情况。

解决方案：请使用 div 对内容多包裹一层进行处理。详情参考垂直demo。

- 切换下一张图片时导致溢出的问题

解决方案：配置 slidesToShow 为小数点，可以避免。 例如：理论上一个画面显示 1 张，实际确显示了 1.01  张，配置 0.99 即可解决。

更多参数可参考：https://github.com/akiran/react-slick
