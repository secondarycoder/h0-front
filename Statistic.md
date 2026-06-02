---
source: hzero-dev-skill/references/llms.txt
file: Statistic.md
originalPath: doc\Statistic.md
---

# Statistic 数值统计

展示统计数值。

## 何时使用

- 当需要突出某个或某组数字时。
- 当需要展示带描述的统计类数据时使用。

## 代码演示

## 基本

简单的展示。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Statistic, Row, Col, Button } from 'choerodon-ui';

ReactDOM.render(
  <Row gutter={16}>
    <Col span={12}>
      <Statistic title="Active Users" value={112893} />
    </Col>
    <Col span={12}>
      <Statistic title="Account Balance (CNY)" value={112893} precision={2} />
      <Button style={{ marginTop: 16 }} type="primary">
        Recharge
      </Button>
    </Col>
  </Row>,
  document.getElementById('container'),
);
```

## 在卡片中使用

在卡片中展示统计数值。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Statistic, Card, Row, Col, Icon } from 'choerodon-ui';

ReactDOM.render(
  <div style={{ background: '#ececec', padding: '30px' }}>
    <Row gutter={16}>
      <Col span={12}>
        <Card>
          <Statistic
            title="Active"
            value={11.28}
            precision={2}
            valueStyle={{ color: '#3f8600' }}
            prefix={<Icon type="backup-o" />}
            suffix="%"
          />
        </Card>
      </Col>
      <Col span={12}>
        <Card>
          <Statistic
            title="Idle"
            value={9.3}
            precision={2}
            valueStyle={{ color: '#cf1322' }}
            prefix={<Icon type="cloud_download-o" />}
            suffix="%"
          />
        </Card>
      </Col>
    </Row>
  </div>,
  document.getElementById('container'),
```

## 倒计时组件

倒计时组件。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Statistic, Row, Col } from 'choerodon-ui';

const { Countdown } = Statistic;
const deadline = Date.now() + 1000 * 60 * 60 * 24 * 2 + 1000 * 30; // Moment is also OK

function onFinish() {
  console.log('finished!');
}

function countDownFormatter(value) {
  return (
    <>
      <span style={{ fontWeight: 400, fontSize: 14, marginRight: 10 }}>
        COUNTDOWN:
      </span>
      {value}
    </>
  );
}

ReactDOM.render(
  <Row gutter={16}>
    <Col span={12}>
      <Countdown title="Countdown" value={deadline} onFinish={onFinish} />
    </Col>
    <Col span={12}>
      <Countdown
        title="Million Seconds"
        value={deadline}
        format="HH:mm:ss:SSS"
      />
    </Col>
```

## 单位

通过前缀和后缀添加单位。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Statistic, Row, Col, Icon } from 'choerodon-ui';

ReactDOM.render(
  <div>
    <Row gutter={16}>
      <Col span={12}>
        <Statistic
          title="Feedback"
          value={1128}
          prefix={<Icon type="people_outline-o" />}
        />
      </Col>
      <Col span={12}>
        <Statistic title="Unmerged" value={93} suffix="/ 100" />
      </Col>
    </Row>
  </div>,
  document.getElementById('container'),
);
```

## API

#### Statistic

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| decimalSeparator | 设置小数点 | 类型string默认值. |
| formatter | 自定义数值展示 | 类型(value) => ReactNode默认值- |
| groupSeparator | 设置千分位标识符 | 类型string默认值, |
| precision | 数值精度 | 类型number默认值- |
| prefix | 设置数值的前缀 | 类型string ReactNode默认值- |
| suffix | 设置数值的后缀 | 类型string ReactNode默认值- |
| title | 数值的标题 | 类型string ReactNode默认值- |
| value | 数值内容 | 类型string number默认值- |
| valueStyle | 设置数值的样式 | 类型CSSProperties默认值- |

#### Statistic.Countdown

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| format | 格式化倒计时展示，参考moment | 类型string默认值HH:mm:ss |
| onFinish | 倒计时完成时触发 | 类型() => void默认值- |
| prefix | 设置数值的前缀 | 类型string ReactNode默认值- |
| suffix | 设置数值的后缀 | 类型string ReactNode默认值- |
| title | 数值的标题 | 类型string ReactNode默认值- |
| value | 数值内容 | 类型number moment默认值- |
| valueStyle | 设置数值的样式 | 类型CSSProperties默认值- |
| formatter | 自定义数值展示 | 类型(value) => ReactNode默认值-版本1.5.4 |
