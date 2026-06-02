---
source: hzero-dev-skill/references/llms.txt
file: Attachment.md
originalPath: doc\Attachment.md
---

# Attachment 附件

附件上传和展示。

集成功能强大、展示模式多变。
项目可从框架层配置组件全局配置，统一管理上传服务、地址、上传各阶段回调等处理。开发者无需单独配置，直接使用，便捷高效。

- 附件上传组件区别与选用指南：https://open.hand-china.com/choerodon-ui/zh/tutorials/attachment-upload

## 何时使用

需要上传文件时。

1.4.4 版本新增组件。

## 代码演示

## 基本使用

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { configure, Row, Col, message } from 'choerodon-ui';
import { Attachment, Axios } from 'choerodon-ui/pro';
import { v4 as uuid } from 'uuid';
import moment from 'moment';

const imgs = ['png', 'gif', 'jpg', 'webp', 'jpeg', 'bmp', 'tif', 'pic', 'svg'];
// 使用附件功能前需要在全局配置中配置如下， 开发者无需配置
configure({
  attachment: {
    defaultFileKey: 'file',
    defaultFileSize: 500 * 1024 * 1024,
    defaultChunkSize: 5 * 1024 * 1024,
    defaultChunkThreads: 3,
    orderField: 'orderSeq',
    action: {
      url: 'https://www.mocky.io/v2/5cc8019d300000980a055e76',
      headers: {
        'Access-Control-Allow-Origin': '*',
      },
    },
    fetchList({ attachmentUUID }) {
      return Axios.get(`/attachment/${attachmentUUID}`).then((response) => {
        return response.map((file) => ({
          uid: file.fileId,
          name: file.fileName,
          size: file.fileSize,
          type: file.fileType,
          url: file.fileUrl,
          creationDate: moment(file.creationDate).toDate(),
          status: 'done',
```

## 绑定数据源

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Attachment, DataSet, Form } from 'choerodon-ui/pro';

const App = () => {
  const ds = React.useMemo(
    () =>
      new DataSet({
        fields: [
          {
            name: 'attachment',
            type: 'attachment',
            label: <span>技术附件</span>,
            max: 9,
            required: true,
            template: {
              attachmentUUID: '4c74a34a-fa37-4e92-be9d-5cf726fb1472',
            },
          },
        ],
      }),
    [],
  );
  const props = {
    accept: ['.deb', '.txt', '.pdf', 'image/*'],
    name: 'attachment',
    labelLayout: 'float',
    showValidation: 'newLine',
    viewMode: 'popup',
  };

  React.useEffect(() => {
```

## 照片墙

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Attachment, Row, Col } from 'choerodon-ui/pro';

const App = () => {
  const [value, setValue] = React.useState(
    '88888888-fa37-4e92-be9d-5cf726fb1472',
  );
  const props = {
    label: '技术附件',
    labelLayout: 'float',
    accept: ['image/*'],
    listType: 'picture-card',
    max: 9,
    listLimit: 5,
    value,
    onChange: setValue,
    help: '图片支持PNG、JPG、JPEG格式，且不能大于1M',
    fileSize: 1024 * 1024,
  };
  return (
    <Row gutter={10}>
      <Col span={24}>
        <Attachment {...props} />
      </Col>
      <Col span={24}>
        <Attachment readOnly {...props} />
      </Col>
    </Row>
  );
};

ReactDOM.render(<App />, document.getElementById('container'));
```

## 图片附件

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Attachment, Row, Col } from 'choerodon-ui/pro';

const App = () => {
  const [value, setValue] = React.useState(
    '4c74a34a-fa37-4e92-be9d-5cf726fb1472',
  );
  const props = {
    label: '技术附件',
    labelLayout: 'float',
    accept: ['.deb', '.txt', '.pdf', 'image/*'],
    listType: 'picture',
    value,
    onChange: setValue,
  };
  return (
    <Row gutter={10}>
      <Col span={12}>
        <Attachment {...props} />
      </Col>
      <Col span={12}>
        <Attachment readOnly {...props} />
      </Col>
    </Row>
  );
};

ReactDOM.render(<App />, document.getElementById('container'));
```

## 气泡显示

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Attachment, Row, Col } from 'choerodon-ui/pro';

const App = () => {
  const [value, setValue] = React.useState();
  const props = {
    label: '技术附件',
    labelLayout: 'float',
    accept: ['.deb', '.txt', '.pdf', 'image/*'],
    max: 9,
    value,
    onChange: setValue,
    viewMode: 'popup',
  };

  React.useEffect(() => {
    setValue('4c74a34a-fa37-4e92-be9d-5cf726fb1472');
  }, []);

  return (
    <Row gutter={10}>
      <Col span={12}>
        <Attachment {...props} />
      </Col>
      <Col span={12}>
        <Attachment readOnly {...props} />
      </Col>
```

## 附件组合

附件组合显示。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Attachment, DataSet, Form } from 'choerodon-ui/pro';

const { Group } = Attachment;

const App = () => {
  const [value, setValue] = React.useState(
    '4c74a34a-fa37-4e92-be9d-5cf726fb1472',
  );
  const props = {
    labelLayout: 'float',
    accept: ['.deb', '.txt', '.pdf', 'image/*'],
    max: 9,
    showHistory: true,
    help: '支持文件类型： .deb .txt .pdf image/*',
  };

  const ds = React.useMemo(
    () =>
      new DataSet({
        data: [{ attachment: '88888888-fa37-4e92-be9d-5cf726fb1472' }],
        fields: [
          {
            name: 'attachment',
            type: 'attachment',
            label: <span>管理附件</span>,
            max: 9,
            required: true,
          },
        ],
      }),
    [],
```

## 在表格中显示

在表格中显示。

| 技术附件 | 管理附件 | 项目附件 |
| --- | --- | --- |
|  | 上传附件2/9 | 查看附件9 |
|  | 上传附件0/9 | 查看附件0 |
|  | 上传附件0/9 | 查看附件0 |

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Attachment, Table, DataSet } from 'choerodon-ui/pro';

const App = () => {
  const ds = React.useMemo(
    () =>
      new DataSet({
        fields: [
          {
            name: 'attachment',
            type: 'attachment',
            label: '技术附件',
            max: 9,
            accept: ['.deb', '.txt', '.pdf', 'image/*'],
            required: true,
          },
          { name: 'attachment2', type: 'attachment', label: '管理附件' },
          { name: 'attachment3', type: 'attachment', label: '项目附件' },
        ],
        data: [
          {
            attachment: '4c74a34a-fa37-4e92-be9d-5cf726fb1472',
            attachment2: '88888888-fa37-4e92-be9d-5cf726fb1472',
          },
          {},
          {},
        ],
      }),
    [],
  );
  const columns = React.useMemo(
    () => [
```

## 拖拽上传

可拖拽文件上传。

点击这里或者拖拽文件到这里上传

支持文件类型： .deb .txt .pdf image/*

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Icon } from 'choerodon-ui';
import { Attachment } from 'choerodon-ui/pro';

const { Dragger } = Attachment;

const App = () => {
  const [value, setValue] = React.useState(
    '4c74a34a-fa37-4e92-be9d-5cf726fb1472',
  );
  const props = {
    label: '技术附件',
    labelLayout: 'float',
    accept: ['.deb', '.txt', '.pdf', 'image/*'],
    max: 9,
    value,
    onChange: setValue,
    showHistory: true,
    help: '支持文件类型： .deb .txt .pdf image/*',
  };

  return (
    <Dragger {...props}>
      <div style={{ padding: 20 }}>
        <p className="c7n-upload-drag-icon">
          <Icon type="inbox" />
        </p>
        <p style={{ paddingTop: 20, color: 'rgba(0, 0, 0, 0.85)' }}>
          点击这里或者拖拽文件到这里上传
        </p>
        <p style={{ color: 'rgba(0, 0, 0, 0.45)' }}>
          支持文件类型： .deb .txt .pdf image/*
        </p>
      </div>
    </Dragger>
  );
};
```

## 文件预览

设置 getPreviewUrl 可以设置预览地址，默认使用 AttachmentFile.url 预览。示例展示了 同步 和 异步 设置预览地址

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Row, Col } from 'choerodon-ui';
import { Attachment } from 'choerodon-ui/pro';

// 视频文件类型
const attachmentUUID1 = 'qwera34a-fa37-4e92-be9d-5cf726fb1472';
// 图片文件类型
const attachmentUUID2 = '4c74a34a-fa37-4e92-be9d-5cf726fb1472';
const App = () => {
  const [value, setValue] = React.useState(attachmentUUID1);
  const [value2, setValue2] = React.useState(attachmentUUID2);
  const props = {
    label: '技术附件',
    labelLayout: 'float',
    max: 9,
    showHistory: true,
  };

  const getPreviewUrl = (props) => {
    console.log('getPreviewUrl', props);
    // 返回具体预览地址
    // return 'https://www.bilibili.com/video/BV1tg411Q7Wk/?spm_id_from=333.999.0.0&vd_source=320c615b96f3210ef81bd881e5041647';
    return props.attachment.url;
  };

  // 异步请求预览地址示例
  const getPreviewUrlAsync = (props) => {
    return () => {
      console.log('getPreviewUrlAsync', props);
      return new Promise((resolve) => {
        setTimeout(() => {
```

## 临时删除

设置 removeImmediately 属性为 false 则不会立即删除附件。可通过实例方法 remove 和 reset 进行删除或还原。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { observer } from 'mobx-react';
import { Attachment, useModal, Form, Output, Button } from 'choerodon-ui/pro';

const attachmentUUID1 = '4c74a34a-fa37-4e92-be9d-5cf726fb1472';
// const attachmentUUID2 = '88888888-fa37-4e92-be9d-5cf726fb1472';
const Children = ({ attRef }) => {
  const [value, setValue] = React.useState(attachmentUUID1);
  const [count, setCount] = React.useState(0);

  const handleTempAttachmentsChange = React.useCallback(
    (atts = []) => {
      setCount(atts.length);
    },
    [setCount],
  );

  const attProps = {
    label: '附件临时删除',
    labelLayout: 'float',
    accept: ['.deb', '.txt', '.pdf', 'image/*'],
    max: 9,
    value,
    onChange: setValue,
    removeImmediately: false,
    onTempRemovedAttachmentsChange: handleTempAttachmentsChange,
  };

  const removeFunc = React.useCallback(() => {
    if (attRef?.current?.tempRemovedAttachments?.length > 0) {
      attRef?.current?.remove();
```

## API

| 属性 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| accept | 接受上传的文件类型input accept Attribute | 类型string[] |
| data | 上传所需参数 | 类型object |
| headers | 设置上传的请求头部，IE10 以上有效 | 类型object |
| height | Attachment.Dragger的高度设置 | 类型number |
| multiple | 是否支持多选，IE10 以上有效 | 类型boolean默认值true |
| withCredentials | 上传请求时是否携带 cookie | 类型boolean默认值false |
| listType | 上传列表的内建样式，支持三种基本样式 text \| picture 和 picture-card | 类型string默认值text |
| viewMode | 上传列表的显示模式，支持三种基本样式 none, list 和 popup | 类型string默认值list |
| sortable | 是否可排序, 只读模式下不可拖拽 | 类型boolean默认值true |
| fileKey | 上传文件的参数名 | 类型string默认值attachment.defaultFileKey |
| fileSize | 上传文件的大小限制, 单位B | 类型number默认值attachment.defaultFileSize |
| useChunk | 是否开启分片上传 | 类型boolean版本1.5.2 |
| chunkSize | 分片大小 | 类型number默认值attachment.defaultChunkSize版本1.5.2 |
| chunkThreads | 分片上传并发数 | 类型number默认值attachment.defaultChunkThreads版本1.5.2 |
| pictureWidth | 图片尺寸， 只适用于 listType 为 picture 和 picture-card | 类型number |
| count | 自定义附件数量 | 类型number |
| max | 同时上传文件的最大数量,0表示无限制(设置 multiple 为 false 后, max 无效) | 类型number |
| showHistory | 可显示操作历史记录 | 类型boolean |
| listLimit | 上传列表最大显示数量，只适用于只读模式 | 类型number |
| downloadAll | 是否显示全部下载按钮，只适用于只读模式， 必须配置attachment.getDownloadAllUrl | 类型boolean ButtonProps默认值true |
| bucketName | 附件上传的桶名 | 类型string |
| bucketDirectory | 附件上传的桶目录 | 类型string |
| storageCode | 附件存储编码 | 类型string |
| template | 附件模板 | 类型{ bucketName?: string, bucketDirectory?: storageCode?:string, attachmentUUID: isPublic?: boolean }版本1.5.5 |
| showSize | 显示文件大小信息 | 类型boolean默认值true版本1.5.3 |
| previewTarget | 预览链接跳转对象， 如要在iframe内预览， 可给 iframe 指定 name={previewTarget} | 类型string默认值'attachment-preview'版本1.5.1 |
| isPublic | 是否是公共的，attachment配置中相关钩子会使用该属性 | 类型boolean版本1.5.0 |
| attachments | 附件列表 | 类型(AttachmentFile FileLike)[] |
| showValidation | 校验信息展示方式 | 类型newLine tooltip默认值viewMode == popup tooltip newLine |
| getUUID | 获取 uuid | 类型() => Promise\| string默认值attachment.getAttachmentUUID版本1.5.3 |
| buttons | 功能按钮，默认存在download和remove值，且可传递数组或自定义 Dom 格式，数组为可选值字符串+按钮配置属性对象 | 类型string[] [string, object] ReactNode[]默认值[['download', 'remove']]版本1.6.2 |
| onAttachmentsChange | 附件列表变更事件 | 类型(AttachmentFile[]) => void |
| beforeUpload | 上传文件之前的钩子，参数为上传的文件，可对文件在上传之前进行校验操作若返回 false 则停止上传并从列表充删除。支持返回一个 Promise 对象，Promise 对象 reject 或 resolve(false) 时则停止上传，resolve 时开始上传。 | 类型(attachment: AttachmentFile, list: AttachmentFile[]) => (boolean Promise)默认值- |
| onUploadProgress | 上传进度变化的回调 | 类型(percent: number, attachment: AttachmentFile) => void |
| onUploadSuccess | 上传成功的回调 | 类型(response: any, attachment: AttachmentFile) => void |
| onUploadError | 上传出错的回调 | 类型(error: Error, attachment: AttachmentFile) => void |
| onRemove | 删除文件回调，用于发送删除请求, 返回 false 或抛出异常将中止删除 | 类型({ attachment: AttachmentFile, bucketName?: string, bucketDirectory?: storageCode?:string, attachmentUUID: isPublic?: boolean }, multiple: boolean) => |
| getPreviewUrl | 获取预览地址，默认使用 AttachmentFile.url，返回空则不可预览。其中函数的返回值为 (() => string \| Promise< string>) 时，仅支持 listType 为 text 的情况 | 类型({ attachment: AttachmentFile, bucketName?: string, bucketDirectory?: storageCode?:string, attachmentUUID: isPublic?: boolean }) => (string (() string Promise< string>) undefined)版本1.6.3 |
| removeImmediately | 是否立即删除 | 类型boolean默认值true版本1.6.5 |
| onTempRemovedAttachmentsChange | 临时删除文件变化回调，removeImmediately为 false 时生效 | 类型(tempRemovedAttachments?: AttachmentFile[]) => void版本1.6.5 |
| filesLengthLimitNotice | 上传文件时，数量超过限定数量的自定义提示 | 类型(defaultInfo: string) => void默认值(defaultInfo) Modal.error(defaultInfo)版本1.6.6 |
| countTextRenderer | 上传按钮中数量显示 renderer | 类型(count?: number, max?: defaultCountText?: ReactNode) => ReactNode版本1.6.6 |

更多属性请参考FormField和Button。

附件对象参考AttachmentFile

全局配置参考attachment

### Attachment.Group

1.5.0 版本新增组件。

附件组, 属性如下:

| 属性 | 说明 | 类型/默认值 |
| --- | --- | --- |
| viewMode | 上传列表的显示模式，可选 list \| popup | 类型string默认值popup |
| text | 按钮文字 | 类型ReactNode |
| count | 自定义附件数量, 未设置时会自动获取组内的附件数量 | 类型number |

更多属性请参考Button。

### Attachment.Dragger

1.5.2 版本新增组件。

### Attachment Instance Methods

| 属性 | 说明 | 属性名/返回值类型/版本 |
| --- | --- | --- |
| remove | 删除临时移除文件 | 返回值类型void版本1.6.5 |
| reset | 还原临时移除文件 | 返回值类型void版本1.6.5 |
