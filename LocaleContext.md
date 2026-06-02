---
source: hzero-dev-skill/references/llms.txt
file: LocaleContext.md
originalPath: doc\LocaleContext.md
---

# LocaleContext 国际化

为组件内建文案提供统一的国际化支持。

## 使用

```jsx
import { localeContext } from 'choerodon-ui/pro';
import zh_CN from 'choerodon-ui/pro/lib/locale-context/zh_CN';
import 'moment/locale/zh-cn';

localeContext.setLocale(zh_CN);
```

我们提供了英语，英语(美)，中文，日语支持，所有语言包可以在这里找到。

注意：如果你需要使用 UMD 版的 dist 文件，应该引入choerodon-ui/pro/dist/choerodon-ui/pro-with-locales.js，同时引入 moment 对应的 locale，然后按以下方式使用：

```jsx
const { localeContext, locales } = window['choerodon-ui/pro'];

...

localeContext.setLocale(zh_CN);
```

注意：设置 IntlField 多语言输入。注意一般是在整个项目外层设置语言支持，不推荐在业务组件中使用，因为会修改全局的支持情况。

```jsx
import { localeContext } from 'choerodon-ui/pro';

...

localeContext.setSupport({zh_CN: '简体中文',en_GB: 'English',en_US: 'English(US)',ja_JP:'日本語');
```

### 增加语言包

如果你找不到你需要的语言包，欢迎你在简体中文语言包的基础上创建一个新的语言包，并给我们 Pull Request。

## API Methods

| 方法 | 说明 | 参数类型/默认值/版本 |
| --- | --- | --- |
| setLocale(locale) | 语言包可以在此找到 choerodon-ui/pro/lib/locale-context/ | 参数类型object默认值choerodon-ui/pro/lib/locale-context/zh_CN |
| setNumberFormatLanguage(lang) | 数字格式化使用的国际化语言编码，若未设置则使用locale.lang。数字格式化详见Intl.NumberFormat | 参数类型string版本1.1.0 |
| setSupports(supports) | IntlField 支持语言，默认 jaJP,enGB,enUS,zhCNchoerodon-ui/pro/lib/locale-context/supports | 参数类型object默认值{ zhCN: '简体中文', enGB: 'English', en_US: 'English(US)' |
