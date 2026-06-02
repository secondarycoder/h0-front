---
source: hzero-dev-skill/references/llms.txt
file: Upload.md
originalPath: doc\Upload.md
---

# Upload 上传

文件选择上传和拖拽上传控件。

- 附件上传组件区别与选用指南：https://open.hand-china.com/choerodon-ui/zh/tutorials/attachment-upload

## 何时使用

上传是将信息（网页、文字、图片、视频等）通过网页或者上传工具发布到远程服务器上的过程。

- 当需要上传一个或一些文件时。
- 当需要展现上传的进度时。
- 当需要使用拖拽交互时。

## 代码演示

## 点击上传

经典款式，用户点击按钮弹出文件选择框。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Upload, message, Button, Icon } from 'choerodon-ui';

const props = {
  name: 'file',
  action: '//jsonplaceholder.typicode.com/posts/',
  headers: {
    authorization: 'authorization-text',
  },
  onChange(info) {
    if (info.file.status !== 'uploading') {
      console.log(info.file, info.fileList);
    }
    if (info.file.status === 'done') {
      message.success(`${info.file.name} file uploaded successfully`);
    } else if (info.file.status === 'error') {
      message.error(`${info.file.name} file upload failed.`);
    }
  },
  showFileSize: true,
  showUploadList: {
    // showReUploadIcon: Upload 组件文件上传失败后是否显示重新上传按钮。当 listType 为 picture-card: true 为 icon, text 为文字形式; 其他 listType 都为文字形式
    showReUploadIcon: true,
  },
};

ReactDOM.render(
```

## 用户头像

点击上传用户头像，并使用beforeUpload限制用户上传的图片格式和大小。

beforeUpload的返回值可以是一个 Promise 以支持也支持异步检查：示例。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Upload, Icon, message } from 'choerodon-ui';

function getBase64(img, callback) {
  const reader = new FileReader();
  reader.addEventListener('load', () => callback(reader.result));
  reader.readAsDataURL(img);
}

function beforeUpload(file) {
  const isJPG = file.type === 'image/jpeg';
  if (!isJPG) {
    message.error('You can only upload JPG file!');
  }
  const isLt2M = file.size / 1024 / 1024 < 2;
  if (!isLt2M) {
    message.error('Image must smaller than 2MB!');
  }
  return isJPG && isLt2M;
}

class Avatar extends React.Component {
  state = {
    loading: false,
  };

  handleChange = (info) => {
    if (info.file.status === 'uploading') {
      this.setState({ loading: true });
      return;
    }
    if (info.file.status === 'done') {
```

## 已上传的文件列表

使用defaultFileList设置已上传的内容。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Upload, Button, Icon } from 'choerodon-ui';

const props = {
  action: '//jsonplaceholder.typicode.com/posts/',
  onChange({ file, fileList }) {
    if (file.status !== 'uploading') {
      console.log(file, fileList);
    }
  },
  defaultFileList: [
    {
      uid: 1,
      name: 'xxx.png',
      status: 'done',
      reponse: 'Server Error 500', // custom error message to show
      url: 'http://www.baidu.com/xxx.png',
    },
    {
      uid: 2,
      name: 'yyy.png',
      status: 'done',
      url: 'http://www.baidu.com/yyy.png',
    },
    {
      uid: 3,
      name: 'zzz.png',
      status: 'error',
      reponse: 'Server Error 500', // custom error message to show
      url: 'http://www.baidu.com/zzz.png',
    },
```

## 照片墙

用户可以上传图片并在列表中显示缩略图。当上传照片数到达限制后，上传按钮消失。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Upload, Icon, Modal } from 'choerodon-ui';

class PicturesWall extends React.Component {
  state = {
    previewVisible: false,
    previewImage: '',
    previewTitle: '',
    fileList: [
      {
        uid: -1,
        name: 'image1.png',
        status: 'done',
        url:
          'https://zos.alipayobjects.com/rmsportal/jkjgkEfvpUPVyRjUImniVslZfWPnJuuZ.png',
      },
    ],
  };

  handleCancel = () => this.setState({ previewVisible: false });

  handlePreview = (file) => {
    this.setState({
      previewImage: file.url || file.thumbUrl,
      previewVisible: true,
      previewTitle: file.name,
    });
  };

  handleChange = ({ fileList }) => this.setState({ fileList });
```

## 完全控制的上传列表

使用fileList对列表进行完全控制，可以实现各种自定义功能，以下演示三种情况：

- 上传列表数量的限制。
- 读取远程路径并显示链接。
- 按照服务器返回信息筛选成功上传的文件。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Upload, Button, Icon } from 'choerodon-ui';

class MyUpload extends React.Component {
  state = {
    fileList: [
      {
        uid: -1,
        name: 'xxx.png',
        status: 'done',
        url: 'http://www.baidu.com/xxx.png',
      },
    ],
  };

  handleChange = (info) => {
    let fileList = info.fileList;

    // 1. Limit the number of uploaded files
    //    Only to show two recent uploaded files, and old ones will be replaced by the new
    fileList = fileList.slice(-2);

    // 2. read from response and show file link
    fileList = fileList.map((file) => {
      if (file.response) {
        // Component will show file.url as link
        file.url = file.response.url;
      }
```

## 拖拽上传

把文件拖入指定区域，完成上传，同样支持点击上传。

设置multiple后，在IE10+可以一次上传多个文件。

Click or drag file to this area to upload

Support for a single or bulk upload. Strictly prohibit from uploading company data or other band files

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Upload, Icon, message } from 'choerodon-ui';

const Dragger = Upload.Dragger;

const props = {
  name: 'file',
  multiple: true,
  action: '//jsonplaceholder.typicode.com/posts/',
  onChange(info) {
    const status = info.file.status;
    if (status !== 'uploading') {
      console.log(info.file, info.fileList);
    }
    if (status === 'done') {
      message.success(`${info.file.name} file uploaded successfully.`);
    } else if (status === 'error') {
      message.error(`${info.file.name} file upload failed.`);
    }
  },
};

ReactDOM.render(
  <Dragger {...props}>
    <p className="c7n-upload-drag-icon">
      <Icon type="inbox" />
    </p>
    <p className="c7n-upload-text">Click or drag file to this area to upload</p>
    <p className="c7n-upload-hint">
      Support for a single or bulk upload. Strictly prohibit from uploading
      company data or other band files
    </p>
  </Dragger>,
```

## 图片列表样式

上传文件为图片，可展示本地缩略图。IE8/9不支持浏览器本地缩略图展示（Ref），可以写thumbUrl属性来代替。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Upload, Button, Icon } from 'choerodon-ui';

const fileList = [
  {
    uid: -1,
    name: 'xxx.png',
    status: 'done',
    url:
      'https://zos.alipayobjects.com/rmsportal/jkjgkEfvpUPVyRjUImniVslZfWPnJuuZ.png',
    thumbUrl:
      'https://zos.alipayobjects.com/rmsportal/jkjgkEfvpUPVyRjUImniVslZfWPnJuuZ.png',
  },
  {
    uid: -2,
    name: 'yyy.png',
    status: 'done',
    url:
      'https://zos.alipayobjects.com/rmsportal/jkjgkEfvpUPVyRjUImniVslZfWPnJuuZ.png',
    thumbUrl:
      'https://zos.alipayobjects.com/rmsportal/jkjgkEfvpUPVyRjUImniVslZfWPnJuuZ.png',
  },
];

const props = {
  action: '//jsonplaceholder.typicode.com/posts/',
  listType: 'picture',
  defaultFileList: [...fileList],
};

const props2 = {
  action: '//jsonplaceholder.typicode.com/posts/',
  listType: 'picture',
  defaultFileList: [...fileList],
  className: 'upload-list-inline',
};

ReactDOM.render(
  <div>
    <Upload {...props}>
      <Button>
```

## 手动上传

beforeUpload返回false后，手动上传文件。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Upload, Button, Icon, message } from 'choerodon-ui';
import reqwest from 'reqwest';

class Demo extends React.Component {
  state = {
    fileList: [],
    uploading: false,
  };

  handleUpload = () => {
    const { fileList } = this.state;
    const formData = new FormData();
    fileList.forEach((file) => {
      formData.append('files[]', file);
    });

    this.setState({
      uploading: true,
    });

    // You can use any AJAX library you like
    reqwest({
      url: '//jsonplaceholder.typicode.com/posts/',
      method: 'post',
      processData: false,
      data: formData,
      success: () => {
        this.setState({
```

## 可拖拽照片墙

用户可以上传图片并在列表中显示缩略图，可拖拽照片墙。当上传照片数到达限制后，上传按钮消失。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Upload, Icon, Modal } from 'choerodon-ui';

class PicturesWall extends React.Component {
  state = {
    previewVisible: false,
    previewImage: '',
    previewTitle: '',
    fileList: [
      {
        uid: -1,
        name: 'image1.png',
        status: 'done',
        url:
          'https://zos.alipayobjects.com/rmsportal/jkjgkEfvpUPVyRjUImniVslZfWPnJuuZ.png',
      },
      {
        uid: -2,
        name: 'image2.png',
        status: 'done',
        url:
          'https://zos.alipayobjects.com/rmsportal/jkjgkEfvpUPVyRjUImniVslZfWPnJuuZ.png',
      },
      {
        uid: -3,
        name: 'image3.png',
        status: 'done',
        url:
          'https://zos.alipayobjects.com/rmsportal/jkjgkEfvpUPVyRjUImniVslZfWPnJuuZ.png',
      },
      {
```

## API

服务端上传接口实现可以参考jQuery-File-Upload。

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| accept | 接受上传的文件类型, 详见input accept Attribute | 类型string默认值无 |
| action | 必选参数, 上传的地址 | 类型string默认值无 |
| beforeUpload | 上传文件之前的钩子，参数为上传的文件，若返回false则停止上传。支持返回一个 Promise 对象，Promise 对象 reject 时则停止上传，resolve 时开始上传。注意：IE9 不支持该方法。 | 类型(file, fileList) =>boolean \\| Promise默认值无 |
| beforeUploadFiles(1.5.6) | 上传文件 List 之前的钩子，若返回false则停止上传。支持返回一个 Promise 对象，Promise 对象 reject 时则停止上传，resolve 时开始上传。注意：IE9 不支持该方法。 | 类型(fileList) =>boolean \\| Promise默认值无 |
| customRequest | 通过覆盖默认的上传行为，可以自定义自己的上传实现 | 类型Function默认值无 |
| data | 上传所需参数或返回上传参数的方法 | 类型object\|function(file)默认值无 |
| defaultFileList | 默认已经上传的文件列表 | 类型object[]默认值无 |
| dragUploadList | 是否开启拖拽picture-card | 类型boolean默认值false |
| disabled | 是否禁用 | 类型boolean默认值false |
| fileList | 已经上传的文件列表（受控） | 类型object[]默认值无 |
| headers | 设置上传的请求头部，IE10 以上有效 | 类型object默认值无 |
| listType | 上传列表的内建样式，支持三种基本样式text,picture和picture-card | 类型string默认值'text' |
| multiple | 是否支持多选文件，ie10+支持。开启后按住 ctrl 可选择多个文件。 | 类型boolean默认值true |
| name | 发到后台的文件参数名 | 类型string默认值'file' |
| showUploadList | 是否展示 uploadList, 可设为一个对象，用于单独设定是否显示 预览按钮、移除按钮、下载按钮、重新上传按钮 等 | 类型boolean \|ShowUploadListInterface默认值true |
| supportServerRender | 服务端渲染时需要打开这个 | 类型boolean默认值false |
| withCredentials | 上传请求时是否携带 cookie | 类型boolean默认值false |
| onChange | 上传文件改变时的状态，详见onChange | 类型Function默认值无 |
| onPreview | 点击文件链接或预览图标时的回调 | 类型Function(file)默认值无 |
| onRemove | 点击移除文件时的回调，返回值为 false 时不移除。支持返回一个 Promise 对象，Promise 对象 resolve(false) 或 reject 时不移除。 | 类型Function(file):boolean \\| Promise默认值无 |
| onSuccess | 上传成功事件 | 类型Function(response, file)默认值无 |
| onProgress | 上传进度中事件 | 类型Function({ percent }, file)默认值无 |
| onError | 上传失败事件 | 类型Function(error, response, file)默认值无 |
| onDragEnd | 拖拽picture-card事件 | 类型Function(fileList)默认值无 |
| requestFileKeys | 可以传输文件上面的一些props信息给后台 | 类型string,string[]默认值无 |
| showFileSize(1.5.0-beta.0) | listType为text时是否显示文件大小 | 类型boolean默认值false |
| onStart | 文件上传开始时 | 类型(file: UploadFile) => void |
| onReUpload | 文件重新上传的实现 | 类型(file: UploadFile) => void boolean |
| renderIcon | 文件列表中渲染图标 | 类型(file: UploadFile, listType: UploadListType, prefixCls?: string) => ReactElement |
| popconfirmProps | 删除和重新上传确认弹框的属性 | 类型PopconfirmProps |
| pictureCardShowName | 设置picture-card类型图片是否显示文件名 | 类型boolean版本1.6.5 |

### ShowUploadListInterface

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| showRemoveIcon | 是否显示删除按钮 | 类型boolean\| ((file: UploadFile) => boolean)默认值true |
| showPreviewIcon | 是否显示预览按钮 | 类型boolean ((file: UploadFile) => boolean)默认值picture-card 模式下为 true，其他模式下为 false |
| showDownloadIcon | 是否显示下载按钮 | 类型boolean ((file: UploadFile) => boolean)默认值picture-card 模式下为 true，其他模式下为 false |
| showReUploadIcon | 是否显示重新上传按钮（上传成功状态则重新选择文件上传，上传失败状态则重新上传该文件；当 listType 为 picture-card: true 为 icon, text 为文字形式; 其他 listType 都为文字形式） | 类型boolean 'text' ((file: UploadFile, listType: UploadListType) => (boolean 'text'))默认值uploadShowReUploadIcon |
| removePopConfirmTitle | 删除弹框确认信息 | 类型string |
| reUploadText | 重新上传按钮 title 信息 | 类型string |
| reUploadPopConfirmTitle | 重新上传弹框确认信息 | 类型string |
| getCustomFilenameTitle | 文件名 title 信息 | 类型(file: UploadFile) => string默认值文件名 |

### onChange

上传中、完成、失败都会调用这个函数。

文件状态改变的回调，返回为：

```js
{
  file: { /* ... */ },
  fileList: [ /* ... */ ],
  event: { /* ... */ },
}
```

- file当前操作的文件对象。{uid:'uid',// 文件唯一标识，建议设置为负数，防止和内部产生的 id 冲突name:'xx.png'// 文件名status:'done',// 状态有：uploading done error removedresponse:'{"status": "success"}',// 服务端响应内容linkProps:'{"download": "image"}',// 下载链接额外的 HTML 属性}
- fileList当前的文件列表。
- event上传中的服务端响应内容，包含了上传进度等信息，高级浏览器支持。

## 显示下载链接

请使用 fileList 属性设置数组项的 url 属性进行展示控制。

## customRequest

- https://github.com/react-component/upload#customrequest

## IE note

- https://github.com/react-component/upload#ie89-note
