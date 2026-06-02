---
source: hzero-dev-skill/references/llms.txt
file: Menu.md
originalPath: doc\Menu.md
---

# Menu 导航菜单

为页面和功能提供导航的菜单列表。

## 何时使用

导航菜单是一个网站的灵魂，用户依赖导航在各个页面中进行跳转。一般分为顶部导航和侧边导航，顶部导航提供全局性的类目和功能，侧边导航提供多级结构来收纳和排列网站架构。

更多布局和导航的使用可以参考：通用布局。

## 代码演示

## 顶部导航

水平的顶部导航菜单。

- Navigation One
- Navigation Two
- Navigation Three - Submenu
- Navigation Four - Link

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Menu, Icon } from 'choerodon-ui';

const SubMenu = Menu.SubMenu;
const MenuItemGroup = Menu.ItemGroup;

class App extends React.Component {
  state = {
    current: 'mail',
  };

  handleClick = (e) => {
    console.log('click ', e);
    this.setState({
      current: e.key,
    });
  };

  render() {
    return (
      <Menu
        onClick={this.handleClick}
        selectedKeys={[this.state.current]}
        mode="horizontal"
      >
        <Menu.Item key="mail">
          <Icon type="mail_outline" />
          Navigation One
```

## 内嵌菜单

垂直菜单，子菜单内嵌在菜单区域。

- Navigation OneItem 1Option 1Option 2Item 2Option 3Option 4
- Navigation Two
- Navigation Three

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Menu, Icon } from 'choerodon-ui';

const SubMenu = Menu.SubMenu;
const MenuItemGroup = Menu.ItemGroup;

class Sider extends React.Component {
  handleClick = e => {
    console.log('click ', e);
  };

  render() {
    return (
      <Menu
        onClick={this.handleClick}
        style={{ width: 256 }}
        defaultSelectedKeys={['1']}
        defaultOpenKeys={['sub1']}
        mode="inline"
      >
        <SubMenu
          key="sub1"
          title={
            <span>
              <Icon type="mail_outline" />
              <span>Navigation One</span>
            </span>
          }
        >
          <MenuItemGroup key="g1" title="Item 1">
            <Menu.Item key="1">Option 1</Menu.Item>
            <Menu.Item key="2">Option 2</Menu.Item>
          </MenuItemGroup>
          <MenuItemGroup key="g2" title="Item 2">
            <Menu.Item key="3">Option 3</Menu.Item>
            <Menu.Item key="4">Option 4</Menu.Item>
          </MenuItemGroup>
        </SubMenu>
        <SubMenu
          key="sub2"
          title={
            <span>
              <Icon type="apps" />
```

## 缩起内嵌菜单

内嵌菜单可以被缩起/展开。

你可以在Layout里查看侧边布局结合的完整示例。

- Option 1
- Option 2
- Option 3
- Navigation OneOption 5Option 6Option 7Option 8
- Navigation Two

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Menu, Icon, Button } from 'choerodon-ui';

const SubMenu = Menu.SubMenu;

class App extends React.Component {
  state = {
    collapsed: false,
  };

  toggleCollapsed = () => {
    this.setState({
      collapsed: !this.state.collapsed,
    });
  };

  render() {
    return (
      <div style={{ width: 256 }}>
        <Button type="primary" onClick={this.toggleCollapsed} style={{ marginBottom: 16 }}>
          <Icon type={this.state.collapsed ? 'folder_open' : 'folder'} />
        </Button>
        <Menu
          defaultSelectedKeys={['1']}
          defaultOpenKeys={['sub1']}
          mode="inline"
          inlineCollapsed={this.state.collapsed}
        >
          <Menu.Item key="1">
            <Icon type="pie_chart_outlined" />
            <span>Option 1</span>
          </Menu.Item>
          <Menu.Item key="2">
            <Icon type="desktop_windows" />
            <span>Option 2</span>
          </Menu.Item>
          <Menu.Item key="3">
            <Icon type="inbox" />
            <span>Option 3</span>
          </Menu.Item>
          <SubMenu
            key="sub1"
            title={
              <span>
                <Icon type="mail_outline" />
```

## 垂直菜单

子菜单是弹出的形式。

- Navigation One
- Navigation Two
- Navigation Three

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Menu, Icon } from 'choerodon-ui';

const SubMenu = Menu.SubMenu;
const MenuItemGroup = Menu.ItemGroup;

function handleClick(e) {
  console.log('click', e);
}

ReactDOM.render(
  <Menu onClick={handleClick} style={{ width: 256 }} mode="vertical">
    <SubMenu
      key="sub1"
      title={
        <span>
          <Icon type="mail_outline" />
          <span>Navigation One</span>
        </span>
      }
    >
      <MenuItemGroup title="Item 1">
        <Menu.Item key="1">Option 1</Menu.Item>
        <Menu.Item key="2">Option 2</Menu.Item>
      </MenuItemGroup>
      <MenuItemGroup title="Iteom 2">
        <Menu.Item key="3">Option 3</Menu.Item>
        <Menu.Item key="4">Option 4</Menu.Item>
      </MenuItemGroup>
    </SubMenu>
    <SubMenu
```

## 主题

内建了两套主题light|dark，默认light。

- Navigation OneOption 1Option 2Option 3Option 4
- Navigtion Two
- Navigation Three

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Menu, Icon, Switch } from 'choerodon-ui';

const SubMenu = Menu.SubMenu;

class Sider extends React.Component {
  state = {
    theme: 'dark',
    current: '1',
  }

  changeTheme = (value) => {
    this.setState({
      theme: value ? 'dark' : 'light',
    });
  }

  handleClick = (e) => {
    console.log('click ', e);
    this.setState({
      current: e.key,
    });
  }

  render() {
    return (
      <div>
        <Switch
          checked={this.state.theme === 'dark'}
          onChange={this.changeTheme}
          checkedChildren="Dark"
          unCheckedChildren="Light"
        />
        <br />
        <br />
        <Menu
          theme={this.state.theme}
          onClick={this.handleClick}
          style={{ width: 256 }}
          defaultOpenKeys={['sub1']}
          selectedKeys={[this.state.current]}
```

## 切换菜单类型

展示动态切换模式。

- Navigation One
- Navigation Two
- Navigation ThreeOption 3Option 4Submenu
- Navigation Four

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Menu, Icon, Switch } from 'choerodon-ui';

const { SubMenu } = Menu;

class Sider extends React.Component {
  state = {
    mode: 'inline',
  };

  changeMode = value => {
    this.setState({
      mode: value ? 'vertical' : 'inline',
    });
  };

  render() {
    return (
      <div>
        <Switch onChange={this.changeMode} /> Change Mode
        <span className="c7n-divider" style={{ margin: '0 1em' }} />
        <br />
        <br />
        <Menu
          style={{ width: 256 }}
          defaultSelectedKeys={['1']}
          defaultOpenKeys={['sub1']}
          mode={this.state.mode}
        >
          <Menu.Item key="1">
            <Icon type="mail_outline" />
            Navigation One
          </Menu.Item>
          <Menu.Item key="2">
            <Icon type="perm_contact_calendar" />
            Navigation Two
          </Menu.Item>
          <SubMenu
            key="sub1"
            title={
              <span>
```

## 只展开当前父级菜单

点击菜单，收起其他展开的所有菜单，保持菜单聚焦简洁。

- Navigation OneOption 1Option 2Option 3Option 4
- Navigation Two
- Navigation Three

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Menu, Icon } from 'choerodon-ui';

const SubMenu = Menu.SubMenu;

class Sider extends React.Component {
  // submenu keys of first level
  rootSubmenuKeys = ['sub1', 'sub2', 'sub4'];

  state = {
    openKeys: ['sub1'],
  };

  onOpenChange = openKeys => {
    const latestOpenKey = openKeys.find(key => this.state.openKeys.indexOf(key) === -1);
    if (this.rootSubmenuKeys.indexOf(latestOpenKey) === -1) {
      this.setState({ openKeys });
    } else {
      this.setState({
        openKeys: latestOpenKey ? [latestOpenKey] : [],
      });
    }
  };

  render() {
    return (
      <Menu
        mode="inline"
        openKeys={this.state.openKeys}
        onOpenChange={this.onOpenChange}
        style={{ width: 256 }}
      >
        <SubMenu
          key="sub1"
          title={
            <span>
              <Icon type="mail_outline" />
              <span>Navigation One</span>
            </span>
```

## API

```html
<Menu>
  <Menu.Item>菜单项</Menu.Item>
  <SubMenu title="子菜单">
    <Menu.Item>子菜单项</Menu.Item>
  </SubMenu>
</Menu>
```

### Menu

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| defaultOpenKeys | 初始展开的 SubMenu 菜单项 key 数组 |  |
| defaultSelectedKeys | 初始选中的菜单项 key 数组 | 类型string[] |
| forceSubMenuRender | 在子菜单展示之前就渲染进 DOM | 类型boolean默认值false |
| inlineCollapsed | inline 时菜单是否收起状态 | 类型boolean默认值- |
| inlineIndent | inline 模式的菜单缩进宽度 | 类型number默认值24 |
| mode | 菜单类型，现在支持垂直、水平、和内嵌模式三种 | 类型string:verticalvertical-righthorizontalinline默认值vertical |
| multiple | 是否允许多选 | 类型boolean默认值false |
| openKeys | 当前展开的 SubMenu 菜单项 key 数组 | 类型string[] |
| selectable | 是否允许选中 | 类型boolean默认值true |
| selectedKeys | 当前选中的菜单项 key 数组 | 类型string[] |
| style | 根节点样式 | 类型object |
| subMenuCloseDelay | 用户鼠标离开子菜单后关闭延时，单位：秒 | 类型number默认值0.1 |
| subMenuOpenDelay | 用户鼠标进入子菜单后开启延时，单位：秒 | 类型number默认值0 |
| theme | 主题颜色 | 类型string:lightdark默认值light |
| onClick | 点击 MenuItem 调用此函数 | 类型function({ item, key, keyPath })默认值- |
| onDeselect | 取消选中时调用，仅在 multiple 生效 | 类型function({ item, key, selectedKeys })默认值- |
| onOpenChange | SubMenu 展开/关闭的回调 | 类型function(openKeys: string[])默认值noop |
| onSelect | 被选中时调用 | 类型function({ item, key, selectedKeys })默认值无 |

More options inrc-menu

### Menu.Item

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| disabled | 是否禁用 | 类型boolean默认值false |
| key | item 的唯一标志 | 类型string |

### Menu.SubMenu

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| children | 子菜单的菜单项 | 类型Array<MenuItem\|SubMenu> |
| disabled | 是否禁用 | 类型boolean默认值false |
| key | 唯一标志 | 类型string |
| title | 子菜单项值 | 类型string\|ReactNode |
| onTitleClick | 点击子菜单标题 | 类型function({ key, domEvent }) |

### Menu.ItemGroup

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| children | 分组的菜单项 | 类型MenuItem[] |
| title | 分组标题 | 类型string\|ReactNode |

### Menu.Divider

菜单项分割线，只用在弹出菜单内。
