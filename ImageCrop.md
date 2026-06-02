---
source: hzero-dev-skill/references/llms.txt
file: ImageCrop.md
originalPath: doc\ImageCrop.md
---

# ImageCrop 图片裁剪

## 何时使用

## 代码演示

## 基本

最简单的用法。

```javascript
import ReactDOM from 'react-dom';
import { ImageCrop, Button } from 'choerodon-ui';
import React, { useState, useCallback } from 'react';

const Demo = () => {
  const [visable, setVisiable] = useState(false);

  const hanleClick = useCallback(() => {
    setVisiable(true);
  }, []);

  const hanleOk = useCallback(({ url, blob, area }) => {
    console.log(url, blob, area);
    setVisiable(false);
  }, []);

  const hanleCancel = useCallback(() => {
    setVisiable(false);
    console.log('close');
  }, []);

  return (
    <>
      <Button onClick={hanleClick} funcType="raised">
        查看
      </Button>
      <ImageCrop
        modalVisible={visable}
```

## 图片裁剪下载

图片裁剪下载。

```javascript
import ReactDOM from 'react-dom';
import { ImageCrop, Button } from 'choerodon-ui';
import React, { useState, useCallback } from 'react';

const Demo = () => {
  const [visable, setVisiable] = useState(false);

  const hanleClick = useCallback(() => {
    setVisiable(true);
  }, []);

  const hanleOk = useCallback(({ url, blob, area }) => {
    console.log(url, blob, area);
    setVisiable(false);
    // 这里是获取到的图片base64编码,这里只是个例子哈，要自行编码图片替换这里才能测试看到效果
    const imgUrl = url;
    // 如果浏览器支持msSaveOrOpenBlob方法（也就是使用IE浏览器的时候），那么调用该方法去下载图片
    if (window.navigator.msSaveOrOpenBlob) {
      const bstr = atob(imgUrl.split(',')[1]);
      let n = bstr.length;
      const u8arr = new Uint8Array(n);
      // eslint-disable-next-line no-plusplus
      while (n--) {
        u8arr[n] = bstr.charCodeAt(n);
      }
      // eslint-disable-next-line no-shadow
      const blob = new Blob([u8arr]);
      window.navigator.msSaveOrOpenBlob(blob, 'chart-download.png');
```

## 头像展示

```javascript
import ReactDOM from 'react-dom';
import { ImageCrop, Avatar } from 'choerodon-ui';
import React, { useState, useCallback } from 'react';

const { AvatarUploader } = ImageCrop;

const Demo = () => {
  const [visable, setVisiable] = useState(false);

  const hanleClick = useCallback(() => {
    setVisiable(true);
  }, []);

  const hanleOk = useCallback(() => {
    setVisiable(false);
  }, []);

  const hanleCancel = useCallback(() => {
    setVisiable(false);
    console.log('close');
  }, []);

  return (
    <>
      <Avatar onClick={hanleClick} style={{ backgroundColor: '#87d068' }}>
        我绿了
      </Avatar>
      <AvatarUploader
```

## 图片裁剪并上传

图片裁剪并上传，不可以使用upload上传类型和上传前的钩子其他upload的配置可以正常使用。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Icon, Modal, ImageCrop, Upload } from 'choerodon-ui';

class PicturesWall extends React.Component {
  state = {
    previewVisible: false,
    previewImage: '',
    fileList: [
      {
        uid: -1,
        name: 'xxx.png',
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
    });
  };
```

## 图片服务端裁剪

图片服务端裁剪，把完整的裁剪信息和原图传输到服务器。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Icon, Modal, ImageCrop, Upload } from 'choerodon-ui';

class PicturesWall extends React.Component {
  state = {
    previewVisible: false,
    previewImage: '',
    fileList: [
      {
        uid: -1,
        name: 'xxx.png',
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
    });
  };
```

## 裁剪区域自定义渲染

支持在裁剪区域设置想要的渲染样式。

```javascript
import ReactDOM from 'react-dom';
import { ImageCrop, Button, Row, Col, Avatar } from 'choerodon-ui';
import React, { useState, useCallback } from 'react';

const avatarRender = (src) => {
  const prefix = `c7n-image-crop`;
  const avatarList = [
    {
      src,
      size: 80,
      icon: 'person',
      text: '80×80',
    },
    {
      src,
      size: 40,
      icon: 'person',
      text: '40×40',
    },
    {
      src,
      size: 20,
      icon: 'person',
      text: '20×20',
    },
  ];
  return src
    ? avatarList.map(
        // eslint-disable-next-line react/jsx-key
        (itemProps) => (
          <Row
            key={itemProps.text}
```

## API

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| aspect | 裁切区域宽高比， width / height | 类型number默认值1 |
| shape | 裁切区域形状， 'rect' 或 'round' | 类型string默认值'rect' |
| grid | 显示裁切区域网格（九宫格） | 类型boolean默认值false |
| zoom | 启用图片缩放 | 类型boolean默认值true |
| rotate | 启用图片旋转 | 类型boolean默认值false |
| rotateStep | 每次旋转角度 | 类型number默认值90 |
| beforeCrop | 弹窗打开前调用，若返回 false ，弹框将不会打开 | 类型function |
| modalTitle | 弹窗标题 | 类型string默认值'编辑图片' |
| modalWidth | 弹窗宽度，像素值或百分比 | 类型number string默认值520 |
| modalOk | 弹窗确定按钮文字 | 类型string默认值'确定' |
| modalCancel | 弹窗取消按钮文字 | 类型string默认值'取消' |
| onCancel | 取消模态框触发 | 类型onCancel?: () => void |
| onOk | 点击模态框确定触发 | 类型{ url: string, blob: Blob,area:Area }=> void |
| modalVisible | 控制模态框的展示 | 类型boolean默认值ture |
| serverCrop | 服务端裁剪 | 类型boolean默认值false |
| onCropComplete | 裁剪完毕触发方法 | 类型({ url: string, blob: Blob, area: Area }) => void |
| cropContent | 修改裁剪编辑位置的渲染 | 类型(crop: ReactElement) => React.ReactElement |
| modalProps | modal 的属性配置不可以更改onOk，onCancel | 类型ModalProps |

### ImgCrop.AvatarUploader

这个组件可以完成对于头像上传的裁剪的场景需求，主要是增加预览效果集成

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| visible | 上传图片模态框的显示状态 | 类型boolean默认值false |
| onClose | 模态框关闭时的回调 | 类型(visible: boolean) => void; |
| onUploadOk | 成功上传时的回调 | 类型(res: any) => void; |
| uploadUrl | 上传链接 | 类型string |
| uploadFaild | 上传失败 | 类型() => void; |
| uploadError | 上传服务器错误 | 类型(error: any) => void; |
| handleUpload | 点击上传 | 类型(area: AvatarArea) => void; |
| cropComplete | 裁剪完成 | 类型(imageState: any) => void; |
| title | 上传头像标题 | 类型string React.ReactElement; |
| previewTitle | 头像预览标题 | 类型string React.ReactElement; |
| reloadTitle | 重新上传标题 | 类型string React.ReactElement; |
| uploadProps | 上传配置 | 类型UploadProps |
| modalProps | 模态框的配置 | 类型ModalProps |
| limit | 限制内容 | 类型boolean默认值{type: 'jpeg,png,jpg',size: 1024,} |
| previewList | 定义预览的大小 | 类型number[]默认值[80, 48, 34] |
| editorWidth | 裁剪容器宽度 | 类型number默认值380 |
| editorHeight | 裁剪容器高度 | 类型number默认值380 |
| rectSize | 裁剪区域大小 | 类型number默认值280 |
| axiosConfig | axios 上传配置 | 类型AxiosRequestConfig |
