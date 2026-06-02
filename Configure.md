---
source: hzero-dev-skill/references/llms.txt
file: Configure.md
originalPath: doc\Configure.md
---

# Configure 全局化配置

为组件提供统一的全局化配置。

## 使用

```jsx
import { configure, getConfig } from 'choerodon-ui';

configure({ prefixCls: 'c7n' });

const prefixCls = getConfig('prefixCls');
```

## API

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| prefixCls | 设置统一样式前缀 | 类型string默认值c7n |
| proPrefixCls | 设置统一样式前缀(pro 组件) | 类型string默认值c7n-pro |
| iconfontPrefix | 图标样式前缀 | 类型string默认值icon |
| icons | 图标列表，用于 IconPicker。 | 类型string[] [categoryName: string]: string[] }默认值import categories from 'choerodon-ui-font' |
| ripple | 是否开启波纹效果 | 类型boolean默认值true |
| cacheRecords | 默认缓存选中和变更的记录 | 类型boolean版本1.5.6 |
| lookupCache | lookup 缓存配置。maxAge - 缓存时长 max - 缓存数量上限 | 类型object默认值{ maxAge: 1000 60 10, max: 100 |
| lookupUrl | lookup 取值的地址或返回地址的钩子 | 类型string ((code: string) => string)默认值code /common/code/${code}/\ |
| lookupAxiosConfig | 值列表请求的配置或钩子，详见AxiosRequestConfig。 配置中默认 url 为 lookupUrl， method 为 post。 | 类型AxiosRequestConfig ({ dataSet: DataSet, record: Record, params?: any, lookupCode: string }) => AxiosRequestConfig |
| lookupAxiosMethod | 值列表请求的类型 | 类型Http method默认值'post' |
| lovDefineUrl | Lov 取配置的地址或返回地址的钩子 | 类型string ((code: string) => string)默认值code /sys/lov/lov_define?code=${code}\ |
| lovDefineAxiosConfig | 返回 Lov 配置的请求的配置或钩子，详见AxiosRequestConfig。 配置中默认 url 为 lovDefineUrl， method 为 post。 | 类型AxiosRequestConfig (code: string, field?: Field) => AxiosRequestConfig |
| lovDefineBatchAxiosConfig | 返回 lov 配置批量查询配置的钩子，详见AxiosRequestConfig。 | 类型(codes: string[]) => AxiosRequestConfig版本1.6.3 |
| useLovDefineBatch | 是否使用批量查询 lov 配置 | 类型(code: string, field: Field) => boolean默认值noop版本1.6.3 |
| lovQueryUrl | Lov 取值的地址或返回地址的钩子 | 类型string ((code: string, lovConfig?: LovConfig, dataSet, params, data, lovQueryDetail }) => string)默认值code /common/lov/dataset/${code}\ |
| lovQueryAxiosConfig | Lov 查询数据请求的配置或钩子，详见AxiosRequestConfig。 配置中默认 url 为 lovQueryUrl， method 为 post。 | 类型AxiosRequestConfig (code: string, lovConfig?: LovConfig, dataSet, params, data, lovQueryDetail }) => AxiosRequestConfig |
| lovTableProps | 全局配置lov的tableProps,当同时存在lovTableProps以及的时候会进行一层合并 | 类型TableProps\| (multiple?: boolean) =>TableProps默认值{} |
| lovModalProps | Lov 弹窗属性，详见ModalProps | 类型ModalProps |
| lovAutoSelectSingle | Lov 点击查询仅存在一条数据时自动选中且不弹窗 | 类型boolean默认值false版本1.3.2 |
| lovTableCustomizable | Lov 弹窗中 Table 是否显示个性化设置入口按钮 | 类型boolean默认值false版本1.3.2 1.4.5 |
| lovNoCache | 默认 Lov noCache | 类型boolean版本1.5.6 |
| lovQueryBar | 默认 Lov Table 的 queryBar | 类型string默认值normal版本1.4.4 |
| lovQueryBarProps | 默认 Lov Table queryBar 的 queryBarProps | 类型object版本1.4.4 |
| lovQueryCachedSelected | lov 查询缓存已勾选记录 | 类型(code: string, cachedSelected: Map<string, Record>) => Promise<object[]>版本1.4.4 |
| lookupBatchAxiosConfig | 返回 lookup 批量查询配置的钩子，详见AxiosRequestConfig。 | 类型(codes: string[]) => AxiosRequestConfig |
| useLookupBatch | 是否使用批量查询快码 | 类型(code: string, field: Field) => boolean默认值noop版本1.6.0 |
| selectReverse | 是否开启下拉多选反向功能。 | 类型boolean默认值true版本1.0.0 |
| selectOptionsFilter | select & treeSelet 全局选项过滤。 | 类型(record: Record) => boolean版本1.6.4 |
| selectSearchable | 是否开启下拉搜索功能。 | 类型boolean默认值false版本1.3.1 |
| selectBoxSearchable | 是否开启勾选框搜索功能。 | 类型boolean默认值false版本1.5.7 |
| selectReserveParam | 多选下拉搜索时，是否保留查询参数。 | 类型boolean默认值true版本1.5.7 |
| selectPagingOptionContent | 渲染分页 option | 类型ReactNode默认值···版本1.3.1 |
| selectTrigger | 下拉弹出触发方式 | 类型Action[]默认值['focus', 'click']版本1.4.4 |
| axios | 替换内置的 axios 实例 | 类型AxiosInstance |
| autoCount | 默认 DataSet 的 autoCount | 类型boolean默认值true版本1.5.5 |
| dataKey | 默认 DataSet 的 dataKey | 类型string默认值rows |
| totalKey | 默认 DataSet 的 totalKey | 类型string默认值total |
| countKey | 默认 DataSet 的 countKey | 类型string默认值needCountFlag版本1.5.5 |
| statusKey | 默认 DataSet 提交的数据中标识状态的 key | 类型string默认值__status |
| tlsKey | 默认 DataSet 数据中标识多语言的 key | 类型string默认值__tls |
| status | 默认 DataSet 提交的数据的状态映射 | 类型{ add: string, update: delete: string }默认值{ 'add', 'update', 'delete' |
| labelLayout | 默认 Form 的 labelLayout | 类型string默认值horizontal |
| labelAlign | Form 标签文字对齐方式, 只在 labelLayout 为horizontal时起作用，可选值：leftcenterright | 类型string默认值right版本1.6.2 |
| queryBar | 默认 Table 的 queryBar | 类型string默认值normal |
| queryBarProps | 默认 Table queryBar 的 queryBarProps | 类型object版本1.4.4 |
| tableVirtual | 默认 Table 的 virtual, 可根据行列单元格粒度判断是否开始虚拟滚动 | 类型boolean (rows: number, columns: number) => boolean版本1.4.3 |
| tableVirtualCell | 默认 Table 的 virtualCell | 类型boolean版本1.4.2 |
| tableVirtualBuffer | 虚拟滚动列虚拟化配置项。columnBuffer 的值需大于等于 columnThreshold 的值 | 类型{ columnBuffer?: number, columnThreshold?: number }默认值{ columnBuffer: 3, columnThreshold: }版本1.6.2 |
| tableBorder | 默认 Table 的 border | 类型boolean默认值true |
| tableColumnEditorBorder | 默认 Table 的 columnEditorBorder | 类型boolean默认值tableBorder |
| tableHighLightRow | 默认 Table 当前行高亮, 可选值: boolean \| focus \| click, true - 始终显示高亮行, 'click' - 点击行后始终显示高亮行， 'focus' - 表格获焦时显示高亮行 | 类型boolean默认值true |
| tableSelectedHighLightRow | 默认 Table 当前勾选行高亮 | 类型boolean默认值false |
| tableRowHeight | 默认 Table 行高 | 类型auto number ({ size }) => auto默认值30 |
| tableHeaderRowHeight | 默认 Table 头行高 | 类型auto number ({ size }) => auto默认值tableRowHeight版本1.5.2 |
| tableFooterRowHeight | 默认 Table 脚行高 | 类型auto number ({ size }) => auto默认值tableRowHeight版本1.5.2 |
| tableExpandIcon | 默认 Table 自定义展开图标 | 类型({ prefixCls, expanded, expandable, needIndentSpaced, record, onExpand }) => ReactNode |
| tableSpinProps | 默认 Table spin 的属性 | 类型SpinProps默认值{ size: Size.default, wrapperClassName: '' |
| tableButtonProps | 默认 TableButton 的属性 | 类型ButtonProps默认值{ color: 'primary', funcType: 'flat' |
| tableButtonsLimit | 默认 Table 头部显示功能按钮的数量，超出限制放入更多下拉 | 类型number版本1.4.5 |
| tableCommandProps | 默认 TableCommand 的属性 | 类型ButtonProps默认值{ color: 'primary', funcType: 'flat' |
| tableAlwaysShowRowBox | Table 是否一直显示 rowbox,开启后在其他模式下也会显示 rowbox | 类型boolean默认值false |
| tableShowSelectionTips | Table 默认显示选中记录提示 | 类型boolean默认值false版本1.3.0 |
| tableShowCachedTips | Table默认显示缓存记录提示， 优先级高于 tableShowSelectionTips | 类型boolean默认值false版本1.5.6 |
| tableShowSortIcon | Table默认显示可排序icon | 类型boolean默认值false版本1.6.0 |
| tableUseMouseBatchChoose | Table 是否使用鼠标批量选择,开启后在 rowbox 的情况下可以进行鼠标拖动批量选择,在起始的 rowbox 处按下,在结束位置松开 | 类型boolean默认值false |
| tableEditorNextKeyEnterDown | Table 是否开启可编辑行回车编辑下一行 | 类型boolean默认值true |
| tableColumnResizable | 默认 Table 列可调整列宽 | 类型boolean默认值true |
| tableColumnResizeTrigger | 表格列宽拖拽分割线触发方式 | 类型mouseDown hover默认值mouseDown版本1.5.1 |
| tableColumnHideable | 默认 Table 列可调整显示 | 类型boolean默认值true版本1.2.0 |
| performanceTableColumnHideable | 默认 performanceTable 列可调整显示 | 类型boolean默认值true版本1.4.3 |
| tableColumnTitleEditable | 默认 Table 列可编辑标题 | 类型boolean默认值false版本1.2.0 |
| performanceTableColumnTitleEditable | 默认 performanceTable 列可编辑标题 | 类型boolean默认值false版本1.4.3 |
| tableColumnDraggable | Table是否开启列拖拽 | 类型boolean默认值false版本1.2.0 |
| tableColumnResizeTransition | 列拖拽的过度效果 | 类型boolean默认值true版本1.5.7 |
| tableHeightChangeable | 默认 Table 个性化是否开启高度设置 | 类型boolean默认值true版本1.5.1 |
| tablePageSizeChangeable | 默认 Table 个性化是否开启分页大小设置 | 类型boolean默认值false版本1.6.3 |
| performanceTableColumnDraggable | performanceTable 是否开启列拖拽 | 类型boolean默认值false版本1.4.3 |
| performanceTableAutoHeight | performanceTable 是否开启自动高度，传入对象则自适应父节点高度，为 true 则由内容撑开高度 | 类型boolean {type: 'minHeight' 'maxHeight', diff: number}默认值false版本1.5.6 |
| tableRowDraggable | Table是否开启行拖拽; multiDrag 支持多行拖拽选中记录(树形不支持多拖) | 类型boolean 'multiDrag'默认值1.2.0 |
| tableDragColumnAlign | Table行拖拽的模式 | 类型left\|right |
| tableAutoFocus | Table 新增行自动聚焦至第一个可编辑字段 | 类型boolean默认值false |
| tableColumnOnCell | 自定义单元格属性配置 | 类型(dataSet, record, column) => object版本1.3.2 |
| tableColumnAlign | 默认表格列对齐方式 | 类型(column, field) => 'left' 'center' 'right' undefined默认值Function版本1.4.4 |
| tableColumnDefaultWidth | 默认表格列宽度, 只在出横向滚动条时起作用 | 类型number默认值100版本1.5.0 |
| tableColumnDefaultMinWidth | 默认表格列最小宽度 | 类型number默认值50版本1.5.0 |
| tableColumnFilterPopover | 默认表格渲染不同前端筛选组件 | 类型(props: FilterPopoverProps) => ReactNode版本1.6.0 |
| tableAggregationColumnDefaultWidth | 默认表格聚合列宽度, 只在出横向滚动条时起作用 | 类型number默认值250版本1.5.0 |
| tableAggregationColumnDefaultMinWidth | 默认表格聚合列最小宽度 | 类型number默认值50版本1.5.0 |
| tableKeyboard | Table 开启或关闭新增的快捷按钮事件 | 类型boolean默认值false |
| tableFilterAdapter | Table 筛选条请求适配器 | 类型({ type, config, searchCode, queryDataSet} )=>AxiosRequestConfig版本1.4.4 |
| tableFilterSuffix | Table 筛选条按钮预留区 | 类型ReactNode |
| tableFilterSearchText | Table 筛选条快速搜索参数名 | 类型string默认值params |
| tableAutoHeightDiff | Table 自动高度误差值配置 | 类型number默认值80版本1.0.0 |
| tableParityRow | 默认 Table 奇偶行 | 类型boolean版本1.1.0 |
| tableCustomizedSave | Table 个性化保存的钩子 | 类型(code, customized) => void默认值(code, localStorage.setItem(table.customized.${code}, JSON.stringify(customized))版本1.2.0 1.4.5 |
| tableCustomizedLoad | Table 个性化加载的钩子 | 类型(code) => Promise默认值(code) Promise.resolve(JSON.parse(localStorage.getItem(table.customized.${code}) \|\| 'null'))版本1.2.0 1.4.5 |
| tableCustomizable | Table 是否显示个性化设置入口按钮 | 类型boolean默认值false版本1.3.0 1.4.5 |
| confirm | 变更检查行为自定义，可与modifiedCheckMessage关联使用(source - 修改提示信息来源 查询条：'query' 翻页： undefined) | 类型(message: any, dataSet?: DataSet, source?: string) => Promise默认值async (message) (await confirm(message)) !== 'cancel' |
| customizable | 是否开启个性化 | 类型boolean \|Customizable默认值false版本1.4.5 |
| customizedSave | 个性化保存的钩子 | 类型(code, customized, component: keyofCustomizable, otherInfo?: columnDataSet?: DataSet }) => void默认值(code, customized) localStorage.setItem(table.customized.${code}, JSON.stringify(customized))版本1.4.5 |
| customizedLoad | 个性化加载的钩子 | 类型(code, component: keyofCustomizable) => Promise默认值(code) Promise.resolve(JSON.parse(localStorage.getItem(table.customized.${code}) \|\| 'null'))版本1.4.5 |
| tableShowRemovedRow | 默认 Table 是否显示临时移除的行，默认置灰显示 | 类型boolean默认值true版本1.4.4 |
| performanceTableCustomizable | performanceTable 是否显示个性化设置入口按钮 | 类型boolean默认值false |
| pagination | 默认 pagination 的属性 | 类型TablePaginationConfig false默认值详见Pagination |
| defaultActiveFirstOption | 默认 Select 高亮第一个选项 | 类型boolean默认值true版本1.5.0-beta.0 |
| dropdownMatchSelectWidth | 默认下拉框匹配输入框宽度 | 类型boolean默认值true |
| modalSectionBorder | 默认 Modal 的头和脚有边框线 | 类型boolean默认值true |
| modalOkFirst | 默认 Modal 的 ok 按钮排在第一个 | 类型boolean默认值true |
| modalKeyboard | Modal 是否支持键盘 esc 关闭 | 类型boolean默认值true |
| modalAutoCenter | Modal 是否默认居中 | 类型boolean默认值false |
| modalMaskClosable | 点击蒙层是否允许关闭，可选 boolean \| click \| dblclick | 类型boolean string默认值false版本1.2.0 |
| modalResizable | modal是否可调整大小 | 类型boolean版本1.5.2 |
| modalMovable | modal是否可移动 | 类型boolean版本1.5.3 |
| modalClosable | modal关闭按钮 | 类型boolean版本1.5.6 |
| modalButtonTrigger | ok 和 cancel 按钮的触发方式 | 类型'click' 'mouseDown'默认值'click'版本1.6.5 |
| modalAutoFocus | 打开 modal 自动聚焦 | 类型boolean默认值true版本1.6.5 |
| drawerOkFirst | 默认 Modal drawer 的 ok 按钮排在第一个，优先级高于 modalOkFirst | 类型boolean undefined默认值undefined |
| drawerSectionBorder | 默认 Drawer 的头和脚有边框线 | 类型boolean默认值true版本1.3.0 |
| drawerTransitionName | 抽屉模式使用的动画， 可选值： 'slide-right' 'slide-left' 'slide-up' 'slide-down' | 类型string默认值'slide-right'版本1.3.0 |
| drawerHeaderFooterCombined | 抽屉模式头脚组合展示 | 类型boolean默认值false版本1.5.5 |
| buttonFuncType | 默认 Button 的功能类型 | 类型string默认值raised |
| buttonColor | 默认 Button 的颜色 | 类型string默认值default |
| autoInsertSpaceInButton | 设置为 true 时，添加按钮中 2 个汉字之间的空格 | 类型boolean默认值false版本1.5.5 |
| renderEmpty | 自定义组件空状态。componentName会接收到的值为 Table Select,在实现函数的时候需要对这两个输入进行处理,注意需要同时处理Table以及Select,默认值参考源代码的defaultRenderEmpty | 类型(componentName: string) => ReactNode |
| defaultValidationMessages | 自定义校验信息, 详见ValidationMessages | 类型ValitionMessages |
| validationMessageFormatter | 校验信息格式器 | 类型ValidationMessageFormatter: (message?: string, injectOptons?: any) => Promise\| any默认值(message, injectOptions) message && injectOptions formatReactTemplate(message, |
| validationMessageReportFormatter | 校验报告信息格式器 | 类型ValidationMessageReportFormatter: (message: any) => Promise<string undefined> string undefined默认值(message) getReactNodeText(<span>{message}</span>) |
| generatePageQuery | 分页参数转换的钩子 | 类型({ page?: number, pageSize?: totalCount?: count?: 'Y' 'N', defaultCount?: onlyCount?: sortName?: string, sortOrder?: sort?: string[] }) => object默认值- |
| feedback | DataSet 查询和提交数据的反馈配置, 详见Feedback | 类型Feedback |
| transport | DataSet 默认 transport, 详见Transport | 类型Transport |
| formatter | 日期格式化。其中 jsonDate 是数据请求和响应时的格式，为空时日期会转化为 timestamp。详见Formatter | 类型Formatter |
| useColon | 是否使用冒号当开启时会在所有的label后面加上冒号, 在没有label时不显示。 | 类型boolean默认值false |
| requiredMarkAlign | 控制必输星号位置 | 类型left right默认值left版本1.6.3 |
| collapseExpandIconPosition | 全局配置 collapse 图标位置 | 类型left right默认值left |
| collapseExpandIcon | 全局配置 collapse 自定义切换图标 | 类型(panelProps) => ReactNode text(预置icon 展开收起文字) |
| collapseTrigger | 全局配置切换面板的触发位置 | 类型header |
| textFieldAutoComplete | 全局配置textField的autoComplete属性 | 类型可选值: on off |
| resultStatusRenderer | 自定义状态展示,可以覆盖现有状态展示，也可以增加状态展示，支持全局配置 | 类型object -> {string:react.ReactNode} |
| numberFieldNonStrictStep | 全局配置 NumberField 的 nonStrictStep 属性 | 类型boolean默认值false |
| numberFieldFormatter | NumberField格式器 | 类型FormatNumberFunc: (value: string, lang: options:Intl.NumberFormatOptions) => string |
| numberFieldFormatterOptions | NumberField格式器参数,可以与组件值进行合并 | 类型FormatNumberFuncOptions: lang?: string, options?:Intl.NumberFormatOptions} |
| currencyFormatter | Currency格式器 | 类型FormatNumberFunc: (value: string, lang: options:Intl.NumberFormatOptions) => string |
| currencyFormatterOptions | Currency格式器参数,可以与组件值进行合并 | 类型FormatNumberFuncOptions: lang?: string, options?:Intl.NumberFormatOptions} |
| exportMode | 导出模式选择：前端导出，后端导出 | 类型client server默认值client |
| showLengthInfo | 全局配置是否展示长度信息 | 类型boolean版本1.4.0 |
| showInvalidDate | 显示无效日期 | 类型boolean版本1.4.0 |
| showRequiredColorsOnlyEmpty | 只有在空值时显示必填背景色和边框色 | 类型boolean版本1.4.0 |
| showValidation | 校验信息提示方式 | 类型tooltip newLine默认值tooltip版本1.4.4 |
| showHelp | 显示提示信息的方式 | 类型tooltip newLine label none默认值newline版本1.5.0 |
| highlightRenderer | 高亮渲染器 | 类型({ title, content, dataSet, record, name, className, style }, element) => ReactNode版本1.4.0 |
| performanceEnabled | 开启性能监控 | 类型{ Table: boolean }默认值{ false }版本1.4.1 |
| tooltip | 是否开启提示, 参数 target 详见TooltipTarget | 类型Tooltip.always Tooltip.overflow Tooltip.none function(target)版本1.4.4 |
| tooltipTheme | Tooltip 主题 或 返回主题的钩子, 参数 target 详见TooltipTarget | 类型dark light function(target)默认值(target) => target === 'validation' 'light' 'dark'版本1.4.4 |
| tooltipPlacement | Tooltip 位置 或 返回位置的钩子, 参数 placement 详见TooltipPlacement | 类型placement\| function(target)默认值TooltipPlacement版本1.5.0 |
| attachment | 附件上传配置 | 类型AttachmentConfig版本1.4.4 |
| tabsInkBarStyle | Tabs 墨条样式 | 类型CSSProperties版本1.4.5 |
| tabsDefaultChangeable | 默认 Tabs 个性化是否可配置默认页签 | 类型boolean默认值true版本1.6.3 |
| numberFieldKeyboard | NumberField 组件是否启用 UP DOWN 键盘事件 | 类型boolean默认值true版本1.5.0 |
| dateTimePickerOkButton | 日期时间控件是否显示确定按钮 | 类型boolean默认值false版本1.5.4 |
| lovShowSelectedInView | Lov 多选时，viewMode 为 modal 或 drawer，在对话框中显示已选记录 | 类型boolean (viewMode) => boolean默认值(viewMode) viewMode === 'drawer'版本1.5.0 |
| lovSelectionProps | Lov 显示已选记录时的参数 | 类型SelectionProps版本1.5.2 |
| onPerformance | 性能监控埋点函数 | 类型(type, event) => void版本1.4.1 |
| onTabsChange | Tabs 变更事件， 初始化时也会触发， 可用于监控埋点 | 类型(props: activeKey:string, activeGroupKey?:string, title: string, groupTitle?:string, code?:string }) => void版本1.5.2 |
| onButtonClick | 按钮点击事件， 可用于监控埋点 | 类型(props: title:string, }) => void版本1.5.2 |
| onComponentValidationReport | 组件触发校验报告事件 | 类型(props: showInvalid: boolean; component: object }) => void版本1.5.4 |
| min | 最小值 | 类型min: (FieldType) => value版本1.5.2 |
| max | 最大值 | 类型max: (FieldType) => value版本1.5.2 |
| xlsx | 异步获取 xlsx 库 | 类型() => import('xlsx')版本1.5.2 |
| uploadShowReUploadIcon | 基础 Upload 组件文件上传失败后是否显示重新上传按钮。当 listType 为 picture-card: true 为 icon, text 为文字形式; 其他 listType 都为文字形式 | 类型boolean 'text' (file: UploadFile, listType: UploadListType) => (boolean 'text')版本1.5.6 |
| uploadSecretLevelFlag | 是否开启上传密级 | 类型boolean版本1.6.6 |
| uploadSecretLevelOptions | 上传密级配置项, fields: 密级数据源字段配置, 必传; formProps: 密级表单配置; modalProps: 密级弹框配置; | 类型options: fields: FieldProps[], formProps?: FormProps, modalProps?: ModalProps }版本1.6.6 |
| fieldMaxTagCount | 默认 FormField 的 maxTagCount 属性 | 类型boolean版本1.5.6 |
| fieldMaxTagPlaceholder | 默认 FormField 的 maxTagPlaceholder 属性 | 类型ReactNode (omittedValues: any[]) => ReactNode版本1.5.6 |
| fieldFocusMode | 字段聚焦模式 | 类型checked\|focus默认值checked版本1.5.7 |
| formAutoFocus | Form 表单内自动聚焦第一个可编辑组件，表单在 Modal 弹窗内需要手动将 Modal 的 autoFocus 设置为 false | 类型boolean默认值false版本1.6.0 |
| useZeroFilledDecimal | NumberField和Currency组件的值是否在输入和显示时开启根据precision补零，真实值不受影响 | 类型boolean版本1.6.3 |
| rangeSeparator | 自定义组件 range 模式的分隔符 | 类型string默认值~版本1.6.4 |
| strictPageSize | 严格分页 | 类型boolean默认值true版本1.6.5 |
| noPagingParams | 不分页查询时需要携带的参数 | 类型(config: AxiosRequestConfig) => object版本1.6.5 |
| separateSpacing | Form 组件切分单元格间隔，当label布局为默认值 horizontal 时候使用 padding 修改单元格横向间距可能需要结合 labelWidth 效果会更好 | 类型number [number, number {width:number,height:number}版本1.6.5 |
| labelWidth | Form 内部控件的标签宽度。如果为数组则分别对应每列的标签宽度。数组长度不够列数，以默认值补全, 如果为auto，则根据内部label最大长度来对齐所有label。设置 minWidth 或 maxWidth 时，table 布局样式为 auto | 类型(number 'auto' ('auto' number)[] ({ minWidth?: number; maxWidth?: number })) ((lang, columns) => (number\| })))默认值100版本1.6.5 |
| labelWordBreak | From 设置标签是否换行显示 | 类型boolean版本1.6.5 |
| pictureCardShowName | 设置Upload的picture-card类型图片是否显示文件名 | 类型boolean版本1.6.5 |
| datePickerComboRangeMode | 设置DatePicker组件在range模式时，选择弹窗是否组合显示（time和dateTime模式不支持） | 类型boolean版本1.6.5 |
| treeCheckboxPosition | Tree 组件 checkbox 显示位置：默认显示在折叠 icon 后面；设置 left 显示在最前面左对齐 | 类型'default' 'left'默认值'default'版本1.6.5 |
| tabsShowInvalidTips | Tabs 是否开启 DataSet 校验 | 类型boolean默认值true版本1.6.5 |
| separateSpacing | Form 组件切分单元格间隔，当label布局为默认值 horizontal 时候使用 padding 修改单元格横向间距可能需要结合labelwidth效果会更好 | 类型number [number, number {width:number,height:number}版本1.6.6 |
| showValueIfNotFound | 对应值集内未请求时或值不存在显示值时，是否显示 value | 类型boolean默认值true版本1.6.6 |
| modalOkAndCancelIcon | Modal 确认和取消按钮是否展示icon。true 展示默认icon，false不展示，对象类型可以分别设置确认和取消icon | 类型boolean okIconType?: string boolean, cancelIconType?: boolean }版本1.6.6 |
| tableFilterBarButtonIcon | Table 动态筛选条按钮是否展示icon。true 展示默认icon，false不展示，对象类型可以分别设置具体icon | 类型boolean saveIconType?: string boolean; saveAsIconType?: resetIconType?: }版本1.6.6 |
| valueChangeAction | 触发值变更的动作, 可选值：blurinput | 类型blur版本1.6.6 |

### Customizable

1.4.5 版本支持

| 属性 | 默认值 | 类型 |
| --- | --- | --- |
| Table | false | 类型boolean |
| PerformanceTable | false | 类型boolean |
| Tabs | false | 类型boolean |
| Modal(1.5.2) | false | 类型boolean |

### Formatter

| 属性 | 默认值 | 类型/版本 |
| --- | --- | --- |
| jsonDate | YYYY-MM-DD HH:mm:ss 数据请求和响应时的格式 | 类型string |
| date | YYYY-MM-DD | 类型string |
| dateTime | YYYY-MM-DD HH:mm:ss | 类型string |
| time | HH:mm:ss | 类型string |
| week | YYYY-Wo | 类型string |
| month | YYYY-MM | 类型string |
| year | YYYY | 类型string |
| timeZone |  | 类型string (moment) => string版本1.4.2 |

### ValidationMessages

| 属性 | 默认值 | 类型/版本 |
| --- | --- | --- |
| badInput | 请输入一个数字。 | 类型ReactNode |
| patternMismatch | 请输入有效的值。 | 类型ReactNode |
| rangeOverflow | {label}必须小于或等于{max}。 | 类型ReactNode |
| rangeUnderflow | {label}必须大于或等于{min}。 | 类型ReactNode |
| stepMismatch | 请输入有效值。最接近的有效值为{0}。 | 类型ReactNode |
| stepMismatchBetween | 请输入有效值。两个最接近的有效值分别为{0}和{1}。 | 类型ReactNode |
| tooLong | 请将该内容减少到{maxLength}个或更少字符（目前您使用了{length}个字符）。 | 类型ReactNode |
| tooShort | 请将该内容增加到{minLength}个或更多字符（目前您使用了{length}个字符）。 | 类型ReactNode |
| typeMismatch | 请输入与类型匹配的有效值。 | 类型ReactNode |
| valueMissing | 请输入{label}。 | 类型ReactNode |
| valueMissingNoLabel | 请填写此字段。 | 类型ReactNode |
| uniqueError | 该字段值重复，请重新填写。 | 类型ReactNode |
| unknown | 未知错误。 | 类型ReactNode |

### TooltipTarget

1.4.4 版本支持, text-field-disabled 1.5.0 支持。

| 属性 | 说明 |
| --- | --- |
| table-cell | 表格单元格 |
| button | 按钮 |
| label | 表单控件标签 |
| select-option | 表单控件标签 |
| output | Output |
| validation | 校验信息 |
| help | 帮助信息 |
| text-field-disabled | 输入类组件禁用状态 |
| undefined | 默认 |

### TooltipPlacement

1.5.0 版本支持

| 属性 | 说明 | 默认 |
| --- | --- | --- |
| table-cell | 表格单元格 | 默认'right' |
| button | 按钮 |  |
| label | 表单控件标签 |  |
| select-option | 表单控件标签 |  |
| output | Output | 默认'right' |
| validation | 校验信息 | 默认'bottomLeft' |
| help | 帮助信息 |  |
| text-field-disabled | 输入类组件禁用状态 |  |

### AttachmentConfig

1.4.4 版本支持, 参数 isPublic 1.5.0 支持。

| 属性 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| defaultFileKey | 上传文件的参数名 | 类型string默认值file |
| defaultFileSize | 上传文件的大小限制, 单位B | 类型number默认值0 |
| defaultChunkSize | 上传分片文件的大小, 单位B | 类型number默认值5 1024 1024版本1.5.2 |
| defaultChunkThreads | 上传分片文件的并发数 | 类型number默认值3版本1.5.2 |
| downloadAllMode | 显示全部下载按钮模式，支持 readOnly \| always | 类型string默认值readOnly版本1.6.0 |
| action | 上传的 axios 请求配置或返回 axios 请求配置的钩子 | 类型AxiosConfig ({ attachment:AttachmentFile, chunk:AttachmentFileChunk, bucketName?: string, bucketDirectory?: storageCode?:string, attachmentUUID: isPublic?: boolean }) => AxiosRequestConfig |
| batchFetchCount | 批量获取附件数量 | 类型(attachmentUUIDs: string[], isPublic?: boolean }) => Promise<{[key as string]: number}> |
| fetchList | 查询附件列表 | 类型({ bucketName?: string, bucketDirectory?: storageCode?:string, attachmentUUID: isPublic?: boolean }) => Promise<FileLike[]> |
| fetchFileSize | 查询附件大小限制 | 类型({ bucketName?: string, bucketDirectory?: storageCode?:string, isPublic?: boolean }) => Promise |
| getPreviewUrl | 获取预览地址，默认使用 AttachmentFile.url，返回空则不可预览。其中函数的返回值为 (() => string \| Promise< string>) 时，仅支持 listType 为 text 的情况 | 类型({ attachment: AttachmentFile, bucketName?: string, bucketDirectory?: storageCode?:string, attachmentUUID: isPublic?: boolean }) => (string (() string Promise< string>) undefined) |
| getDownloadUrl | 获取下载地址，返回值类型为函数时作为按钮的点击事件，默认使用 AttachmentFile.url | 类型({ attachment: AttachmentFile, bucketName?: string, bucketDirectory?: storageCode?:string, attachmentUUID: isPublic?: boolean }) => string Function默认值({ attahment attachment.url |
| getDownloadAllUrl | 获取全部下载地址，返回值类型为函数时作为按钮的点击事件 | 类型({ bucketName?: string, bucketDirectory?: storageCode?:string, attachmentUUID: isPublic?: boolean }) => string Function |
| getTemplateDownloadUrl | 获取模板下载地址 | 类型({ bucketName?: string, bucketDirectory?: storageCode?:string, attachmentUUID: isPublic?: boolean }) => string Function Promise<string Function>版本1.5.5 |
| getAttachmentUUID | 获取附件的UUID | 类型({ isPublic?: boolean }) => Promise\| string |
| renderIcon | 附件列表项的前缀图标渲染函数 | 类型(attachment: AttachmentFile, listType: 'text'\| 'picture' 'picture-card', defaultIcon: ReactNode) => ReactNode |
| renderHistory | 渲染操作历史 | 类型({ attachment: AttachmentFile, bucketName?: string, bucketDirectory?: storageCode?:string, attachmentUUID: string }) => ReactNode |
| onBeforeUpload | 上传前的回调 | 类型(attachment: AttachmentFile, attachments: AttachmentFile[], props: useChunk?: boolean, bucketName?: string, bucketDirectory?: storageCode?: isPublic?: boolean }) => undefined PromiseLike<boolean ... |
| onBeforeUploadChunk | 上传分片前的回调 | 类型({ chunk: AttachmentFileChunk, attachment: AttachmentFile, bucketName?: string, bucketDirectory?: storageCode?: isPublic?: boolean }) => undefined PromiseLike<boolean undefined>版本1.5.2 |
| onUploadSuccess | 上传成功的回调 | 类型(response: any, attachment: AttachmentFile, props: useChunk?: boolean, bucketName?: string, bucketDirectory?: storageCode?: isPublic?: boolean }) => void |
| onUploadError | 上传出错的回调 | 类型(error: Error, attachment: AttachmentFile) => void |
| onOrderChange | 排序变化回调，用于发送排序请求 | 类型(attachments: AttachmentFile[], isPublic?: boolean }) => void |
| onRemove | 删除文件回调，用于发送删除请求, 返回 false 或抛出异常将中止删除 | 类型({ attachment: AttachmentFile, bucketName?: string, bucketDirectory?: storageCode?:string, attachmentUUID: isPublic?: boolean }, multiple: boolean) => |
| orderField | 附件排序字段名，初始化或自定义排序时会以该字段值升序排序 | 类型string版本1.6.5 |

### SecretFieldConfig

1.5.0 版本支持

| 属性 | 说明 | 类型 |
| --- | --- | --- |
| secretFieldEnable | 获取是否开启数据操作保护 | 类型() => boolean |
| secretFieldTypes | 获取验证方式以及验证号码 | 类型() => object[] |
| secretFieldFetchVerifyCode | 校验验证码 | 类型(type: string) => Promise< object> |
| secretFieldQueryData | 获取真实数据 | 类型({type: string, _token: fieldName: captchaKey: captcha: action: string }) => Promise |
| secretFieldSaveData | 保存编辑后的数据 | 类型({ _token: string, fieldName: value: string }) => Promise |

### AxiosRequestConfig

| 属性 | 说明 | 类型 |
| --- | --- | --- |
| url | 地址 | 类型string |
| method | 方法 | 类型string |
| baseURL | 基础地址 | 类型string |
| headers | 请求头 | 类型object |
| params | url 参数 | 类型object |
| data | 请求体数据 | 类型object |
| timeout | 请求超时时间 | 类型number |
| withCredentials | 用于跨域传递 cookie | 类型boolean |
| transformRequest | 转变提交的数据 | 类型(data: any, headers: any) => string |
| transformResponse | 转变响应的数据 | 类型(data: any, headers: any) => any |

更多配置请参考 Axios 官方文档，或参考 typescript 文件/node_modules/axios/index.d.ts
