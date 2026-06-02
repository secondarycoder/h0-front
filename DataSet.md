---
source: hzero-dev-skill/references/llms.txt
file: DataSet.md
originalPath: doc\DataSet.md
---

# DataSet

初次使用该组件库建议阅读引导教程。

## API

### DataSet Props

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| name | 对应后台 ds 的 name，自动生成约定的 submitUrl, queryUrl, tlsUrl, validateUrl | 类型Array<string> |
| data | 初始化数据 | 类型Array<object> |
| autoCount | 查询时通知后端是否自动统计总数， 用于分页。当设为 false 时， 查询的参数默认会带上count=N的参数，参数名和值可以通过全局配置 generatePageQuery 设置。当查询结果中 countKey 对应的值是 Y 时，会发起计数查询的请求，请求地址同 read 的地址， 请求参数会带上 onlyCount=Y 的参数，参数名和值可以通过全局配置 generatePageQuery 设置 | 类型boolean默认值autoCount版本1.5.5 |
| autoQuery | 初始化后自动查询 | 类型boolean默认值false |
| autoQueryAfterSubmit | 提交成功后响应的数据不符合回写条件时自动查询。注：回写条件是指响应数据中含有提交时的数据时，数据将按数据状态分组进行顺序回写，如果要更准确的回写，响应数据要含有提交时的__id 字段值。 | 类型boolean默认值true |
| autoCreate | 初始化时，如果没有记录且 autoQuery 为 false，则自动创建记录 | 类型boolean默认值false |
| autoLocateFirst | 数据加载后自动定位到第一条记录 | 类型boolean默认值true |
| autoLocateAfterCreate | 自动定位到新建记录 | 类型boolean默认值true |
| autoLocateAfterRemove | 当前数据被删除后自动定位到其他记录 | 类型boolean默认值true |
| validateBeforeQuery | 查询时是否校验查询字段或查询数据集 | 类型boolean默认值true版本1.0.0 |
| selection | 选择的模式, 可选值: false 'multiple' 'single' | 类型boolean string默认值multiple |
| selectionStrategy | 树形选择记录策略， SHOW_ALL \| SHOW_CHILD \| SHOW_PARENT | 类型string默认值'SHOW_ALL'版本1.4.2 |
| modifiedCheck | 翻页查询前，当有记录更改过时，是否警告提示。 | 类型boolean默认值true |
| modifiedCheckMessage | 翻页查询前，当有记录更改过时，警告提示。 | 类型ReactNode ModalProps |
| pageSize | 分页大小 | 类型number默认值10 |
| strictPageSize | 严格分页大小, 前端将截断超出 pageSize 的数据 | 类型boolean默认值true版本1.5.1 |
| paging | 是否分页，server 主要为 Table 的 Tree 模式服务，约定 total 为根节点数目，index 的定位都是基于根节点，为 server 时候保证同时存在 idField 和 parentField (根节点为空或者 undefined) 不然表现和原有版本一致; noCount用于无总数分页查询 | 类型boolean 'server'\| 'noCount'默认值true |
| dataKey | 查询返回的 json 中对应的数据的 key, 当为 null 时对应整个 json 数据, json 不是数组时自动作为新数组的第一条数据 | 类型string null默认值dataKey |
| totalKey | 查询返回的 json 中对应的总数的 key | 类型string默认值totalKey |
| countKey | 查询返回的 json 中对应的是否需要异步计数的 key | 类型string默认值countKey版本1.5.5 |
| queryDataSet | 查询条件数据源 | 类型DataSet |
| queryUrl | 查询请求的 url。 当设定 name 时，默认 /dataset/{name}/queries | 类型string |
| queryParameter | 查询请求的初始参数 | 类型object |
| submitUrl | 记录提交请求的 url。 当设定 name 时，默认 /dataset/{name}/mutations | 类型string |
| tlsUrl | 多语言查询请求的 url。 当设定 name 时， 默认 /dataset/{name}/languages | 类型string |
| validateUrl | 远程校验查询请求的 url。 当设定 name 时， 默认 /dataset/{name}/validate | 类型string |
| exportUrl | 导出请求的 url。 当设定 name 时， 默认 /dataset/{name}/export | 类型string |
| transport | 自定义 CRUD 请求配置, 详见Transport及AxiosRequestConfig | 类型Transport |
| feedback | 查询和提交数据的反馈配置, 详见Feedback | 类型Feedback |
| children | 级联行数据集, 例： { name1: dataSet1, name2: dataSet2 } | 类型{ name: DataSet |
| primaryKey | 主键字段名，一般用作级联行表的查询字段 | 类型string |
| idField | 树形数据当前节点 id 字段名，与 parentField 组合使用。 适用于平铺数据；变更节点层级可直接修改 idField 和 parentField 对应的值 | 类型string |
| parentField | 树形数据当前父节点 id 字段名，与 idField 组合使用。适用于平铺数据；变更节点层级可直接修改 idField 和 parentField 对应的值 | 类型string |
| childrenField | 树形数据子数据集字段名， 如果要异步加载子节点需设置 idField 和 parentField 或者使用 appendData 方法。适用于树形数据；变更节点层级需要操作 record.parent 和 record.children | 类型string版本1.4.5 |
| expandField | 树形数据标记节点是否展开的字段名 | 类型string |
| treeCheckStrictly | 树形数据节点选中状态是否独自控制（父子节点选中状态不再关联） | 类型boolean版本1.5.3 |
| checkField | 树形数据标记节点是否为选中的字段名，在展开按钮后面会显示 checkbox | 类型string |
| fields | 字段属性数组，详见Field Props | 类型object[] |
| record | 记录属性，详见Record Props | 类型object |
| queryFields | 查询字段属性数组，在内部生成 queryDataSet，优先级高于 queryDataSet 属性，详见Field Props | 类型object[] |
| cacheSelection | 缓存选中记录，使切换分页时仍保留选中状态。当设置了 primaryKey 或有字段设置了 unique 才起作用。 | 类型boolean默认值false |
| cacheModified | 缓存变更记录，使切换分页时仍保留变更的记录。当设置了 primaryKey 或有字段设置了 unique 才起作用。 | 类型boolean默认值false版本1.5.0-beta.0 |
| axios | 覆盖默认 axios | 类型AxiosInstance |
| dataToJSON | 数据转为 json 的方式，详见DataToJSON | 类型DataToJSON默认值dirty |
| cascadeParams | 级联查询参数 | 类型(record, primaryKey) => object默认值(record, primaryKey record.get(primaryKey) record.toData() |
| exportMode | 导出模式选择：前端导出，后端导出 | 类型client server默认值server |
| combineSort | 是否开启组件列排序传参; 前端排序和后端排序具体配置参考 Table API | 类型boolean默认值false版本1.4.2 |
| forceValidate | 始终校验全部数据 | 类型boolean默认值false版本1.4.5 |
| validationRules | 针对 dataSet 主体的校验规则，详见ValidationRule | 类型ValidationRule[]版本1.5.1 |

### DataSet Values

| 名称 | 说明 | 类型/版本 |
| --- | --- | --- |
| current | 获取或者设置当前记录 | 类型observable<Record> |
| currentPage | 当前页码 | 类型readonly observable<number> |
| currentIndex | 当前游标索引 | 类型observable<number> |
| totalCount | 总记录数 | 类型observable<number> |
| totalPage | 总页数 | 类型readonly observable<number> |
| pageSize | 分页大小 | 类型observable<number> |
| paging | 是否分页 | 类型observable<boolean> |
| counting | 是否在异步计数查询 | 类型observable<boolean>版本1.5.5 |
| status | 状态，loading submitting ready | 类型observable<string> |
| selection | 选择的模式, 可选值: false 'multiple' 'single' | 类型observable<string\|boolean> |
| selectionStrategy | 树形选择记录策略， SHOWALL \| SHOWCHILD \| SHOW_PARENT | 类型observable<string[]> |
| records | 所有记录 | 类型observable<Record[]> |
| fields | 所有字段 | 类型ObservableMap<string, Field>版本1.5.0-beta.0 |
| all | 所有记录, 包括缓存的记录 | 类型observable<Record[]> |
| data | 数据, 不包括删除状态的 Record | 类型observable<Record[]> |
| created | 新建的数据 | 类型readonly observable<Record[]> |
| updated | 更新的数据 | 类型readonly observable<Record[]> |
| destroyed | 暂时销毁的数据 | 类型readonly observable<Record[]> |
| selected | 选中记录，包括 isAllPageSelection 为 false 时缓存的选中记录 | 类型readonly observable<Record[]> |
| unSelected | 未选中记录，包括 isAllPageSelection 为 true 时缓存的未选中记录 | 类型readonly observable<Record[]> |
| currentSelected | 当前页选中记录 | 类型readonly observable<Record[]>版本1.4.0 |
| currentUnSelected | 当前页未选中记录 | 类型readonly observable<Record[]>版本1.4.0 |
| cachedSelected | isAllPageSelection 为 false 时缓存的选中记录 或 isAllPageSelection 为 true 时缓存的未选中记录 | 类型readonly observable<Record[]> |
| cachedModified | 缓存的变更记录 | 类型observable<Record[]>版本1.5.0-beta.0 |
| cachedRecords | 缓存的记录, 包括 cachedSelected 和 cachedModified | 类型observable<Record[]>版本1.5.0-beta.0 |
| treeSelected | 树形选中记录， 受 selectionStrategy 影响 | 类型readonly observable<Record[]>版本1.4.2 |
| length | 数据量 | 类型readonly observable<number> |
| queryDataSet | 查询数据源 | 类型observable<DataSet> |
| parent | 级联头数据源 | 类型readonly observable<DataSet> |
| children | 所有级联行数据源 | 类型readonly [key:string]: DataSet} |
| dirty | 含有状态不是 sync 的记录及 dirty 为 true 的记录 | 类型readonly observable<boolean>} |
| isAllPageSelection | 是否是跨页全选状态， 请配合 unSelected 一起做跨页选择数据提交， 需要接口支持 | 类型readonly observable<boolean>}版本1.4.0 |

### DataSet Methods

| 名称 | 说明 | 属性名/返回值类型/版本 |
| --- | --- | --- |
| ready() | 判断数据源是否准备就绪 | 返回值类型Promise |
| query(page, params, cache) | 查询 | 属性名page<optional,default:1> 指定页码params<optional> 临时查询参数cache<optional>(1.5.0-beta.0) 是否保留缓存的变更记录返回值类型Promise<any> |
| queryMore(page, params) | 查询更多， 保留原数据 | 属性名page<optional,default:1> 指定页码 params<optional> 临时查询参数返回值类型Promise<any>版本1.1.0 |
| submit() | 将数据集中的增删改的记录先进行校验再进行远程提交。submit 会抛出请求的异常，请用 promise.catch 或 try-await-catch 来处理异常。 | 返回值类型Promise<any> false 校验失败，undefined 无数据提交或提交相关配置不全，如没有 submitUrl。 |
| submitRecord(record, strictPageSize = false) | 将单条记录先进行校验再进行远程提交。submit 会抛出请求的异常，请用 promise.catch 或 try-await-catch 来处理异常。 | 返回值类型Promise<any>false- 校验失败，undefined- 无数据提交或提交相关配置不全，如没有 submitUrl。版本1.6.5 |
| forceSubmit() | 强制提交，绕过校验。 | 返回值类型Promise<any> undefined 无数据提交或提交相关配置不全，如没有 submitUrl。版本1.5.2 |
| reset() | 重置更改, 并清除校验状态 |  |
| locate(index) | 定位到指定记录, 如果paging 为 true和server，则做远程查询 为server指代的是根节点节点的index坐标 | 属性名index 记录索引返回值类型Promise<Record> |
| page(page) | 定位到指定页码，如果paging 为 true和server，则做远程查询 | 属性名page 页码返回值类型Promise<any> |
| first() | 定位到第一条记录，如果paging 为 true和server，则做远程查询 为server指代的第一个根节点 | 返回值类型Promise<Record> |
| last() | 定位到最后一条记录，如果paging 为 true和server，则做远程查询 为server指代的是最后的根节点 | 返回值类型Promise<Record> |
| pre() | 定位到上一条记录，如果paging 为 true和server，则做远程查询 为server指代的当前根节点的上一个根节点 | 返回值类型Promise<Record> |
| next() | 定位到下一条记录，如果paging 为 true和server，则做远程查询 为server指代的当前根节点的下一个根节点 | 返回值类型Promise<Record> |
| firstPage() | 定位到第一页，如果paging 为 true和server，则做远程查询 | 返回值类型Promise<any> |
| lastPage() | 定位到最后一页，如果paging 为 true和server，则做远程查询 | 返回值类型Promise<any> |
| prePage() | 定位到上一页，如果paging 为 true和server，则做远程查询 | 返回值类型Promise<any> |
| nextPage() | 定位到下一页，如果paging 为 true和server，则做远程查询 | 返回值类型Promise<any> |
| create(data, index) | 创建一条记录 | 属性名data 记录数据对象；index<optional,default:dataSet.records.length> 记录所在的索引返回值类型Record |
| delete(records, confirmMessage: ReactNode \| ModalProps) | 立即删除记录 | 属性名records 删除的记录或记录组 confirmMessage 自定义提示信息或弹窗的属性, 设为false时不弹确认直接删除 |
| remove(records, forceRemove) | 临时删除记录 | 属性名records 删除的记录或记录组; forceRemove(1.5.1) 是否强制删除 |
| deleteAll(confirmMessage: ReactNode \| ModalProps) | 立即删除所有记录 | 属性名confirmMessage 自定义提示信息或弹窗的属性, 设为false时不弹确认直接删除 |
| removeAll(forceRemove) | 临时删除所有记录 | 属性名forceRemove(1.5.1) 是否强制删除 |
| push(...records) | 将若干数据记录插入记录堆栈顶部 | 属性名records 插入的记录列表返回值类型number |
| unshift(...records) | 将若干数据记录插入记录堆栈底部 | 属性名records 插入的记录列表返回值类型number |
| pop() | 从记录堆栈顶部获取记录 | 返回值类型Record |
| shift() | 从记录堆栈底部获取记录 | 返回值类型Record |
| splice(from, deleteCount, ...records) | 删除指定索引的若干记录，并可插入若干新记录 | 属性名from<optional,default:0> 索引开始的位置；deleteCount<optional,default:0> 删除的数量； records 插入的若干新记录返回值类型Record[] |
| slice(start, end) | 截取指定索引范围的记录集，不改变原记录堆栈 | 属性名start<optional,default:0> 开始索引；end<optional,default:记录堆栈长度> 结束索引返回值类型Record[] |
| find(fn) | 根据函数查找并返回第一条记录 | 属性名fn 查询函数(record, index, array) => boolean返回值类型Record |
| findIndex(fn) | 根据函数查找记录所在的索引 | 属性名fn 查询函数(record, index, array) => boolean返回值类型number |
| forEach(fn, thisArg) | 根据函数遍历 | 属性名fn 遍历函数(record, index, array) => void |
| map(fn, thisArg) | 根据函数遍历并输出新数组 | 属性名fn 遍历函数(record, index, array) => any返回值类型any[] |
| some(fn, thisArg) | 根据函数遍历，当有返回值为 true 时，输出 true | 属性名fn 遍历函数(record, index, array) => boolean返回值类型boolean |
| every(fn, thisArg) | 根据函数遍历，当有返回值为 false 时，输出 false | 属性名fn 遍历函数(record, index, array) => boolean返回值类型boolean |
| filter(fn, thisArg) | 根据函数过滤并返回记录集 | 属性名fn 过滤函数(record, index, array) => boolean返回值类型Record[] |
| reduce(fn, initialValue) | 为数组中的所有元素调用指定的回调函数。 回调函数的返回值是累计结果，并在下次调用回调函数时作为参数提供 | 属性名fn 过滤函数(previousValue, record, index, array) => value initialValue 初始值返回值类型typeof |
| reduceRight(fn, initialValue) | 按降序调用数组中所有元素的指定回调函数。 回调函数的返回值是累计结果，并在下次调用回调函数时作为参数提供 | 属性名fn 过滤函数(previousValue, record, index, array) => value initialValue 初始值返回值类型typeof |
| indexOf(record, fromIndex) | 获取记录所在索引 | 属性名record 记录；fromIndex<optional> 开始检索的索引返回值类型number |
| reverse() | 反转记录的顺序 | 返回值类型Record[] |
| select(recordOrIndex) | 选中记录 | 属性名recordOrIndex 记录对象或记录的索引 |
| unSelect(recordOrIndex) | 取消选中记录 | 属性名recordOrIndex 记录对象或记录的索引 |
| selectAll() | 全选当前页 |  |
| unSelectAll() | 取消全选当前页 |  |
| batchSelect(recordOrId) | 批量选择记录 | 属性名recordOrId 记录对象或记录的id集 |
| batchUnSelect(recordOrId) | 取消批量选择记录 | 属性名recordOrId 记录对象或记录的id集 |
| treeSelect(record) | 选择记录和其子记录 | 属性名record 记录对象版本1.4.2 |
| treeUnSelect(record) | 取消选择记录和其子记录 | 属性名record 记录对象 |
| clearCachedSelected() | 清除缓存的选中记录 |  |
| clearCachedModified() | 清除缓存的变更记录 | 版本1.5.0-beta.0 |
| clearCachedRecords() | 清除所有缓存的记录 | 版本1.5.0-beta.0 |
| get(index) | 获取指定索引的记录 | 属性名index 记录索引返回值类型Record |
| getFromTree(index) | 从树形数据中获取指定索引的根节点记录 | 属性名index 记录索引返回值类型Record |
| validate() | 校验数据记录是否有效 | 返回值类型Promise<boolean> |
| getField(fieldName) | 根据字段名获取字段 | 属性名fieldName 字段名返回值类型Field |
| addField(fieldName, fieldProps) | 增加新字段 | 属性名fieldName 字段名，fieldProps 字段属性返回值类型Field |
| toJSONData() | 转换成用于提交的 json 数据 | 返回值类型object[] |
| toData() | 转换成普通数据，不包含删除的数据 | 返回值类型object[] |
| bind(ds, name) | 绑定头 DataSet | 属性名ds DataSet 对象或 id name 绑定名 |
| setQueryParameter(para, value) | 设置查询参数 | 属性名para 参数名 value 参数值 |
| getQueryParameter(para) | 获取查询参数 | 属性名para 参数名版本1.4.0 |
| loadData(data, total, cache) | 加载数据 | 属性名data- 数据数组total- 总数，可选，用于分页cache(1.5.0-beat.0) 是否保留缓存的变更记录 |
| appendData(data, parentRecord) | 附加数据 | 属性名data- 数据数组parentRecord- 父节点，可选， 用于 childrenField 模式的树形数据 |
| setState(key, value) | 设置自定义状态值。 | 属性名key 键名或者键值对对象；value 值版本1.3.1 |
| getState(key) | 获取自定义状态值。 | 属性名key 键名版本1.3.1 |
| modifiedCheck(message) | 变更检查 | 属性名message modifiedCheckMessage， 优先级高于 modifiedCheckMessage版本1.3.1 |
| setAllPageSelection(enabled) | 切换是否跨页全选。 | 属性名enabled 是否开启版本1.4.0 |
| getValidationErrors() | 获取校验错误信息 | 版本1.4.0 |
| generateOrderQueryString() | 获取排序信息。设置 combineSort 属性为 true 时，返回字符串数组，数组形如：['age,desc', 'name,asc']；否则返回 object | 返回值类型{ sortname?: string; sortorder?: string[]版本1.6.4 |

### DataSet Events

| 事件名 | 说明 | 钩子参数/参数说明/是否可异步/版本 |
| --- | --- | --- |
| update | 值更新事件 | 钩子参数({ dataSet, record, name, value, oldValue }) => void参数说明dataSet 数据集 record 更新的记录 name 更新的字段 value 新值 旧值是否可异步是 |
| query | 查询事件，返回值为 false 将阻止查询 | 钩子参数({ dataSet, params, data }) => boolean参数说明dataSet 数据集 params 查询参数 查询参数是否可异步是 |
| beforeLoad | 数据加载前的事件， 用于处理请求数据 | 钩子参数({ dataSet, data }) => void参数说明dataSet 数据集 请求数据是否可异步是 |
| load | 数据加载完后事件 | 钩子参数({ dataSet }) => void参数说明dataSet 数据集是否可异步是 |
| beforeAppend | 数据附加前的事件， 用于处理请求数据 | 钩子参数({ dataSet, data }) => void参数说明dataSet 数据集 请求数据是否可异步是 |
| append | 数据附加完后事件 | 钩子参数({ dataSet }) => void参数说明dataSet 数据集是否可异步是版本1.1.0 |
| loadFailed | 数据加载失败事件 | 钩子参数({ dataSet }) => void参数说明dataSet 数据集是否可异步是 |
| submit | 提交事件，返回值为 false 将阻止提交 | 钩子参数({ dataSet, data }) => boolean参数说明dataSet 数据集 json 数据是否可异步是 |
| submitSuccess | 提交成功事件 | 钩子参数({ dataSet, data }) => void参数说明dataSet 数据集 响应数据是否可异步是 |
| submitFailed | 提交失败事件 | 钩子参数({ dataSet }) => void参数说明dataSet 数据集是否可异步是 |
| select | 选择记录事件 | 钩子参数({ dataSet, record, previous }) => void参数说明dataSet 数据集 record 选择的记录 之前选择的记录，单选模式下有效是否可异步是 |
| unSelect | 撤销选择记录事件 | 钩子参数({ dataSet, record }) => void参数说明dataSet 数据集 撤销选择的记录是否可异步是 |
| selectAll | <废弃>全选记录事件 | 钩子参数({ dataSet }) => void参数说明dataSet 数据集是否可异步是 |
| unSelectAll | <废弃>撤销全选记录事件 | 钩子参数({ dataSet }) => void参数说明dataSet 数据集是否可异步是 |
| batchSelect | 批量选择记录事件, 由 select, selectAll, batchSelect 和 treeSelect 方法触发 | 钩子参数({ dataSet, records }) => void参数说明dataSet 数据集 选择的记录集是否可异步是 |
| batchUnSelect | 批量取消选择记录事件, 由 unSelect, unSelectAll, batchUnSelect 和 treeUnSelect 方法触发 | 钩子参数({ dataSet, records }) => void参数说明dataSet 数据集 选择的记录集是否可异步是版本1.4.2 |
| selectAllPage | 跨页全选事件 | 钩子参数({ dataSet }) => void参数说明dataSet 数据集是否可异步是版本1.5.3 |
| unSelectAllPage | 取消跨页全选事件 | 钩子参数({ dataSet }) => void参数说明dataSet 数据集是否可异步是版本1.5.3 |
| indexChange | 当前记录变更事件 | 钩子参数({ dataSet, record, previous }) => void参数说明dataSet 数据集 record 新当前记录 旧当前记录是否可异步是 |
| fieldChange | 字段属性变更事件 | 钩子参数({ dataSet, record, name, propsName, value, oldValue }) => void参数说明dataSet 数据集 record 字段所属记录，dataSet 的字段无 name 字段名 propsName 属性名 value 新值 旧值是否可异步是 |
| create | 记录创建事件 | 钩子参数({ dataSet, record }) => void参数说明dataSet 数据集 创建的记录是否可异步是 |
| remove | 记录移除事件 | 钩子参数({ dataSet, records }) => void参数说明dataSet 数据集 移除的记录是否可异步是 |
| export | 导出事件，返回值为 false 将阻止导出 | 钩子参数({ dataSet, params, data }) => boolean参数说明dataSet 数据集 params 查询参数 查询参数是否可异步是 |
| beforeRemove | 数据临时删除前的事件， 返回值为 false 将阻止临时删除 | 钩子参数({ dataSet, records }) => boolean参数说明dataSet 数据集 记录集是否可异步否 |
| beforeDelete | 数据删除前的事件， 返回值为 false 将阻止删除 | 钩子参数({ dataSet, records }) => boolean参数说明dataSet 数据集 记录集是否可异步是版本1.0.0 |
| reset | 数据重置事件 | 钩子参数({ dataSet, records }) => void参数说明dataSet 数据集 记录集是否可异步是 |
| validate | 校验事件，针对DS数据，区别于 validateSelf | 钩子参数({ dataSet, result }) => void参数说明dataSet 数据集 校验结果集是否可异步是 |
| validateSelf | 校验dataSet事件,校验只针对DS主体，参考ValidationRule | 钩子参数({ dataSet, result }) => void参数说明dataSet- 数据集result- 校验结果是否可异步是版本1.5.1 |

### Record Props

1.5.0 版本新增属性，更多案例参考Form&Table。

| 属性名 | 说明 | 类型/默认值 |
| --- | --- | --- |
| disabled | 是否禁用 | 类型boolean默认值false |
| selectable | 是否可选 | 类型boolean默认值true |
| defaultSelected | 是否默认选中 | 类型boolean默认值false |
| defaultExpanded | 是否默认展开 | 类型boolean默认值false |
| dynamicProps | 动态属性对象。对象为记录属性和返回该记录属性值的钩子的键值对。 | 类型{ recordProp: (record) => value |

### Record Values

详细介绍：Record

| 名称 | 说明 | 类型 |
| --- | --- | --- |
| id | 唯一 ID，自增长的数字 | 类型number |
| key | 唯一键，主键字段或唯一索引键字段的值，默认同 id | 类型string number |
| status | 状态， 可选值 add \| update \| delete \| sync | 类型observable<string> |
| disabled(1.5.0) | 禁用 | 类型observable<boolean> |
| selectable | 可选 | 类型observable<boolean> |
| selectedTimestamp（1.5.3） | 选中时间戳, 可用于排序 | 类型observable<number> |
| isSelected | 是否选中 | 类型observable<boolean> |
| isCurrent | 是否当前记录 | 类型observable<boolean> |
| isExpanded | 树形节点是否展开 | 类型observable<boolean> |
| children | 树形子数据集 | 类型Record[] undefined |
| parent | 树形父数据 | 类型Record undefined |
| previousRecord | 树形中前一条数据 | 类型Record undefined |
| nextRecord | 树形中后一条数据 | 类型Record undefined |
| level | 树形层级 | 类型number |
| dirty | 数据是否发生变更， 包含级联数据源是否变更 | 类型boolean |
| cascadeParent | 级联父数据 | 类型Record undefined |
| index | 在数据源中的索引 | 类型number |
| editing | 编辑中状态 | 类型boolean |
| pending | 等待中状态， 包括树形子数据异步加载 | 类型boolean |

### Record Methods

详细介绍：Record

| 名称 | 说明 | 属性名/返回值类型/版本 |
| --- | --- | --- |
| get(fieldName) | 根据字段名获取字段值或根据字段名数组获取字段名与字段值的对象。注意：禁止通过 record.data[fieldName]的方式获取字段值。 | 属性名fieldName 字段名 字段名数组返回值类型any |
| getPristineValue(fieldName) | 根据字段名获取字段的原始值。 | 属性名fieldName 字段名返回值类型any |
| set(fieldName, value) | 给指定字段赋值 | 属性名fieldName 字段名或者键值对对象；value |
| init(fieldName, value) | 给指定字段初始化值。字段变为净值。 | 属性名fieldName 字段名或者键值对对象；value |
| setState(key, value) | 设置自定义状态值。 | 属性名key 键名或者键值对对象；value |
| getState(key) | 获取自定义状态值。 | 属性名key 键名 |
| toJSONData() | 转换成用于提交的 json 数据, 受 DataSet 的 dataToJSON 属性影响。 | 返回值类型object |
| toData() | 转换成普通数据, 包括所有级联数据。 注意：禁止通过此方法获取的 data 来获取值，请用更高性能的 get 方法来获取值。 | 返回值类型object |
| validate(all, noCascade) | 校验记录 | 属性名all 校验所有字段，默认为 false，只校验修改或新增字段 noCascade true 时，不校验级联数据返回值类型Promise<boolean> |
| getCascadeRecords(childName) | 根据级联名获取子级联数据 | 属性名childName 级联名返回值类型Record[] |
| getField(fieldName) | 根据字段名获取字段，注意：1.5.0-beta.0 版本后尽量使用 dataSet.getField 来提高性能, 如果要获取 recordField 的属性， 可以使用 dsField.get(name, record) | 属性名fieldName- 字段名返回值类型Field |
| addField(fieldName, fieldProps) | 增加新字段, 1.5.0-beta.0 版本后如果该字段非 record 独有的话，请选择使用 dataSet.addField | 属性名fieldName- 字段名，fieldProps- 字段属性返回值类型Field |
| clone() | 克隆记录，自动剔除主键值 | 返回值类型Record |
| ready() | 判断记录是否准备就绪 | 返回值类型Promise |
| reset() | 重置更改 |  |
| save() | 保存当前数据至缓存 |  |
| restore() | 从缓存恢复保存的数据 |  |
| clear() | 清除所有数据 |  |
| getValidationErrors() | 获取校验错误信息 | 版本1.4.0 |

### Field Props

详细介绍：Field

| 属性名 | 说明 | 类型/默认值/版本 |
| --- | --- | --- |
| name | 字段名 | 类型string |
| type | 字段类型，可选值：boolean \| number \| string \| date \| dateTime \| time \| week \| month \| year \| email \| url \| intl \| object \| attachment \| json \| bigNumber(1.5.1) | 类型string默认值auto |
| order | 排序类型，只支持单 field 排序， 如果多个 field 设置了 order，取第一个有 order 的 field，可选值: asc \| desc | 类型string |
| label | 字段标签 | 类型string ReactNode |
| labelWidth | 字段标签宽度 | 类型number |
| format | 字符串类型和日期类型字段值格式化。 字符串类型格式化可选值: 'uppercase' 'lowercase' 'capitalize' | 类型string |
| pattern | 正则校验 | 类型string RegExp |
| maxLength | 最大长度 | 类型number |
| minLength | 最小长度 | 类型number |
| max | 最大值。 fieldName 指向当前记录的 fieldName 值作为最大值。 | 类型BigNumber.Value MomentInput fieldName默认值Infinity |
| min | 最小值。 fieldName 指向当前记录的 fieldName 值作为最小值。 | 类型BigNumber.Value MomentInput fieldName默认值-Infinity |
| maxExcl | 严格最大值。 fieldName 指向当前记录的 fieldName 值作为最大值。 | 类型BigNumber.Value MomentInput fieldName默认值Infinity版本1.6.6 |
| minExcl | 严格最小值。 fieldName 指向当前记录的 fieldName 值作为最小值。 | 类型BigNumber.Value MomentInput fieldName默认值-Infinity版本1.6.6 |
| step | 步距。 | 类型BigNumber.Value number hour: number, minute: second: string |
| nonStrictStep | 非严格步距，在非严格步距下，允许输入值不为步距的倍数加上最小值，也允许在设置整数步距的情况下输入小数 | 类型boolean默认值false |
| precision | 小数点精度, 提交时会截断 | 类型number版本1.3.0 |
| numberGrouping | 千分位分组显示 | 类型boolean默认值true版本1.3.0 |
| formatterOptions | 数字和货币格式化配置 | 类型FormatNumberFuncOptions: lang?: string, options?:Intl.NumberFormatOptions}版本1.5.1 |
| validator | 校验器，当返回值为 false 或 涵盖错误信息的字符串，则为校验失败 | 类型(value, name, record) => boolean string undefined |
| required | 是否必选 | 类型boolean默认值false |
| readOnly | 是否只读 | 类型boolean默认值false |
| disabled | 是否禁用 | 类型boolean默认值false |
| textField | 值列表的文本字段 | 类型string默认值meaning |
| valueField | 值列表的值字段 | 类型string默认值value |
| trueValue | 类型为 boolean 时，true 对应的值 | 类型boolean \|string \|number默认值true |
| falseValue | 类型为 boolean 时，false 对应的值 | 类型boolean \|string \|number默认值false |
| options | 下拉框组件的菜单数据集 | 类型DataSet |
| optionsProps | 值集组件的数据集配置 | 类型DataSetProps (DataSetProps) => DataSetProps |
| group | 是否分组，如果是 number，则为分组的顺序 | 类型boolean \|number |
| defaultValue | 默认值 | 类型any |
| multiple | 是否为值数组。 当为字符串时，作为数据分隔符，查询时会将字符串分割成数组，提交时会将数组拼接成字符串 | 类型boolean string默认值false |
| range | 是否为范围值。 当为 true 时，则值为[startValue, endValue]；当为数组时，例如['start', 'end']时，则值为{ start: startValue, end: endValue } | 类型boolean [string, string]默认值false |
| unique | 唯一索引或联合唯一索引组名。multiple 和 range 字段不适用。当 column 的 editor 设为 true 时，编辑器只会在新增的记录显示，如果要对已有数据进行编辑，请自定义 editor | 类型boolean string默认值false |
| lovCode | LOV 配置代码 | 类型string |
| lovPara | LOV 或 Lookup 查询参数对象 | 类型object |
| lookupCode | 值列表代码 | 类型string |
| lookupUrl | 值列表请求地址 | 类型string (code) => string |
| lovDefineUrl | lov 配置请求地址 | 类型string (code) => string |
| lovQueryUrl | lov 查询请求地址 | 类型string (code: string, lovConfig?: LovConfig, dataSet, params, data, lovQueryDetail }) => string |
| lookupAxiosConfig | 值列表请求配置或返回配置的钩子，详见AxiosRequestConfig。配置中默认 url 为 lookupUrl， method 为 post。 | 类型AxiosRequestConfig\| ({ dataSet, record, params, lookupCode }) => AxiosRequestConfig |
| lovDefineAxiosConfig | lov 配置的请求配置或返回配置的钩子，详见AxiosRequestConfig。 配置中默认 url 为 lovDefineUrl， method 为 post。 | 类型AxiosRequestConfig\| (code: string, field?: Field) => AxiosRequestConfig |
| lovDefineBatchAxiosConfig | 返回 lov 配置批量查询配置的钩子，优先级高于全局配置的 lovDefineBatchAxiosConfig ，根据返回配置的url的不同分别做批量查询，详见AxiosRequestConfig。 | 类型(codes: string[]) => AxiosRequestConfig默认值-版本1.6.3 |
| lovQueryAxiosConfig | lov 查询的请求配置或返回配置的钩子，详见AxiosRequestConfig。 配置中默认 url 为 lovQueryUrl， method 为 post。 | 类型AxiosRequestConfig\| (code, config, dataSet, params, data, lovQueryDetail }) => AxiosRequestConfig |
| lookupBatchAxiosConfig | 返回 lookup 批量查询配置的钩子，优先级高于全局配置的lookupBatchAxiosConfig，根据返回配置的url的不同分别做批量查询，详见AxiosRequestConfig。 | 类型(codes: string[]) => AxiosRequestConfig默认值-版本1.0.0 |
| bind | 内部字段别名绑定 | 类型string |
| dynamicProps | 动态属性对象。对象为字段属性和返回该字段值的钩子的键值对。 | 类型{ fieldProp: ({ dataSet, record, name }) => value |
| computedProps | 计算属性对象。功能和用法同 dynamicProps，具有 mobx computed 的缓存功能，一般用于计算量大的场景，避免重复计算，提高性能。请确保计算依赖的值是可观察的。 | 类型{ fieldProp: ({ dataSet, record, name }) => value }版本1.4.0 |
| cascadeMap | 快码和 LOV 查询时的级联参数映射，详见级联。 | 类型object |
| currency | 货币代码，详见Current currency & funds code list. | 类型string |
| ignore | 忽略提交, 可选值: always - 总是忽略 clean - 值未变化时忽略 never - 从不忽略 | 类型string |
| transformRequest | 在发送请求之前对数据进行处理 | 类型(value: any, record: Record) => any |
| transformResponse | 在获得响应之后对数据进行处理 | 类型(value: any, object: any) => any |
| trim | 字符串值是否去掉首尾空格，可选值: both \| left \| right \| none | 类型string默认值both |
| defaultValidationMessages | 默认校验信息，详见ValidationMessages | 类型ValidationMessages |
| highlight | 高亮, 如是字符串或 ReactElement, 则会显示 Tooltip | 类型boolean ReactNode版本1.4.0 |
| showCheckedStrategy | 树形多选时定义选中项回填的方式。SHOWCHILD: 只显示子节点. SHOWPARENT: 只显示父节点(当父节点下所有子节点都选中时). 默认显示所有选中节点(包括父节点). | 类型string默认值SHOW_ALL版本1.4.4 |
| bucketName | 附件上传的桶名 | 类型string版本1.4.4 |
| bucketDirectory | 附件上传的桶目录 | 类型string版本1.4.4 |
| storageCode | 附件存储编码 | 类型string版本1.4.4 |
| template | 附件模板 | 类型{ bucketName?: string, bucketDirectory?: storageCode?:string, attachmentUUID: isPublic?: boolean }版本1.5.5 |
| attachmentCount | 附件数量， 一般使用 dynamicProps 来获取 record 中某个字段值作为附件数量， 优先级低于attachments.length | 类型string版本1.4.4 |
| fileKey | 附件上传属性名 | 类型string默认值AttachmentConfig.defaultFileKey版本1.5.2 |
| fileSize | 附件大小限制 | 类型number默认值AttachmentConfig.defaultFileSize版本1.5.2 |
| useChunk | 附件开启分片上传 | 类型string版本1.5.2 |
| chunkSize | 附件分片大小 | 类型number默认值AttachmentConfig.defaultChunkSize版本1.5.2 |
| chunkThreads | 附件分片上传并发数 | 类型number默认值AttachmentConfig.defaultChunkThreads版本1.5.2 |
| processValue | 值变更时，拦截并返回一个新的值 | 类型(value: any, range?: 1) => any版本1.4.4 |
| help | 额外信息，常用于提示 | 类型ReactNode |
| dateMode | 日期组件显示模式,可选值:datedateTimetimeyearmonthweek | 类型string默认值date版本1.5.6 |
| accept | Attachment 接受上传的文件类型input accept Attribute | 类型string[]版本1.5.7 |
| useLookupBatch | 是否使用批量查询快码 | 类型(code: string, field?: Field) => boolean版本1.6.5 |
| useLovDefineBatch | 是否使用批量查询 lov 配置 | 类型(code: string, field?: Field) => boolean版本1.6.5 |

### Field Values

详细介绍：Field

| 名称 | 说明 | 类型/版本 |
| --- | --- | --- |
| name | 字段名 | 类型readonly string |
| type | 类型 | 类型observable<string> |

### Field Methods

详细介绍：Field

- 当 field 是通过 ds.getField 获取的字段时， 以上传了 record 参数的方法等同于调用了通过 record.getField 得到的 field 对应的方法。版本：1.5.0-beta.0+

| 名称 | 说明 | 属性名/返回值类型/版本 |
| --- | --- | --- |
| get(propsName, record) | 根据属性名获取属性值 | 属性名propsName- 属性名record- 记录返回值类型any |
| set(propsName, value) | 设置属性值 | 属性名propsName 属性名；value 属性值 |
| reset() | 重置设置的属性 |  |
| checkValidity(record) | 校验字段值 | 属性名record- 记录返回值类型boolean |
| setLovPara(para, value, record) | 设置 Lov 的查询参数 | 属性名para- 参数名；value- 参数值record- 记录返回值类型- |
| getOptions(record) | 获取选项数据集， 设置了 lookupCode 和 lovCode 的字段也适用 | 属性名record- 记录返回值类型DataSet |
| getValue(record) | 获取当前记录的本字段值 | 属性名record- 记录返回值类型any |
| getText(lookupValue, showValueIfNotFound, record) | 根据 lookup 值获取 lookup 描述 | 属性名lookupValue- lookup 值，默认本字段值showValueIfNotFound- 当未找到文本时显示值record- 记录返回值类型string |
| getLookupData(lookupValue, record) | 根据 lookup 值获取 lookup 数据对象 | 属性名lookupValue- lookup 值，默认本字段值record- 记录返回值类型object |
| fetchLookup(noCache, record) | 请求 lookup 数据，若有缓存直接返回缓存数据。 | 属性名noCache- 是否禁用缓存record- 记录返回值类型Promise<object[]> |
| isValid(record) | 是否校验通过 | 属性名record- 记录返回值类型boolean |
| isDirty(record) | 值是否变更 | 属性名record- 记录返回值类型boolean |
| getValidationMessage(record) | 获取校验信息 | 属性名record- 记录返回值类型string |
| getValidationErrorValues(record) | 获取校验结果 | 属性名record- 记录返回值类型ValidationResult[]版本1.5.0-beta.0 |
| getAttachments(record) | 获取附件列表 | 属性名record- 记录返回值类型AttachmentFile[]版本1.5.0-beta.0 |
| getAttachmentCount(record) | 获取附件数量 | 属性名record- 记录返回值类型number版本1.5.0-beta.0 |

### Group Values

1.5.1 版本新增属性

| 名称 | 说明 | 类型 |
| --- | --- | --- |
| name | 分组名， 对应字段名 | 类型readonly string |
| value | 分组值， 对应字段值 | 类型readonly any |
| records | 分组数据集，若有子分组则为空数组 | 类型Record[] |
| totalRecords | 总数据集，涵盖所有子分组的数据集 | 类型Record[] |
| subGroups | 非同组子分组 | 类型Group[] |
| parentGroup | 非同组父分组 | 类型Group |
| children | 同组树形子分组 | 类型Group[] |
| parent | 同组树形父分组 | 类型Group |
| index | 索引 | 类型number |

### Group Methods

1.5.1 版本新增属性

| 名称 | 说明 | 属性名/返回值类型 |
| --- | --- | --- |
| setState(key, value) | 设置自定义状态值。 | 属性名key 键名或者键值对对象；value |
| getState(key) | 获取自定义状态值。 | 属性名key 键名 |

### Transport

详细介绍：Transport

| 属性 | 说明 | 类型 |
| --- | --- | --- |
| create | 新建请求的 axios 配置或 url 字符串 | 类型AxiosRequestConfig ({ data, params, dataSet }) => AxiosRequestConfig string |
| read | 查询请求的 axios 配置或 url 字符串 | 类型AxiosRequestConfig ({ data, params, dataSet }) => AxiosRequestConfig string |
| update | 更新请求的 axios 配置或 url 字符串 | 类型AxiosRequestConfig ({ data, params, dataSet }) => AxiosRequestConfig string |
| destroy | 删除请求的 axios 配置或 url 字符串 | 类型AxiosRequestConfig ({ data, params, dataSet }) => AxiosRequestConfig string |
| validate | 唯一性校验请求的 axios 配置或 url 字符串。当字段配了 unique 属性时，在当前数据集中没有重复数据的情况下，则会发起远程唯一性校验。校验的请求 data 格式为 { unique: [{fieldName1: fieldValue1,fieldName2: fieldValue2...}] }，响应格式为 boolean \| boolean[]。 | 类型AxiosRequestConfig ({ data, params, dataSet }) => AxiosRequestConfig string |
| submit | create, update, destroy 的默认配置或 url 字符串。 | 类型AxiosRequestConfig ({ data, params, dataSet }) => AxiosRequestConfig string |
| tls | 多语言数据请求的 axios 配置或 url 字符串。UI 接收的接口返回值格式为：[{ name: { zhCN: '简体中文', enUS: '美式英语', ... }}]， 其中 name 是字段名。请使用全局配置 transport 的 tls 钩子统一处理。 | 类型AxiosRequestConfig ({ data, params, dataSet, record, name }) => AxiosRequestConfig string |
| exports | 导出的配置或 url 字符串 | 类型AxiosRequestConfig ({ data, params, dataSet }) => AxiosRequestConfig string |
| adapter | CRUD 配置适配器 | 类型(config: AxiosRequestConfig, type: string) => AxiosRequestConfig |

### Feedback

| 属性 | 说明 | 类型 |
| --- | --- | --- |
| loadSuccess(resp) | DataSet 查询成功的反馈, resp - 响应值 | 类型Function |
| loadFailed(error) | DataSet 查询失败的反馈, error - 异常对象 | 类型Function |
| submitSuccess(resp) | DataSet 提交成功的反馈, resp - 响应值 | 类型Function |
| submitFailed(error) | DataSet 提交失败的反馈, error - 异常对象 | 类型Function |

### DataToJSON

详细介绍：DataToJSON

| 枚举值 | 说明 | 版本 |
| --- | --- | --- |
| dirty | 只转换变更的数据，包括本身无变更但级联有变更的数据 |  |
| dirty-field | 只转数据中变更了的字段（包括主键和unique以及ignore为never的字段），包括本身无变更但级联有变更的数据 | 版本1.4.2 |
| selected | 只转换选中的数据，无关数据的变更状态 |  |
| all | 转换所有数据 |  |
| normal | 转换所有数据为普通 json，不会带上__status, __id 等附加字段，也不会出现临时删除的数据， 一般用于大 JSON 字段 |  |
| dirty-self | 同 dirty， 但不转换级联数据 |  |
| dirty-field-self | 同 dirty-field， 但不转换级联数据 | 版本1.4.2 |
| selected-self | 同 selected， 但不转换级联数据 |  |
| all-self | 同 all， 但不转换级联数据 |  |
| normal-self | 同 normal， 但不转换级联数据 |  |

### AttachmentFile

1.4.4 版本新增属性

| 属性 | 说明 | 类型 |
| --- | --- | --- |
| name | 文件全名 | 类型string |
| size | 文件大小 | 类型number |
| type | 文件类型 | 类型string |
| lastModified | 文件最后修改时间戳 | 类型number |
| creationDate | 上传时间 | 类型Date |
| uid | 唯一标识 | 类型string |
| url | url地址 | 类型string |
| filename | 文件名（不包含后缀） | 类型string |
| ext | 文件后缀 | 类型string |
| status | 状态 error \| success \| uploading \| deleting \| done | 类型string |
| percent | 上传进度, 0 至 100 | 类型number |
| error | 上传错误对象 | 类型AxiosError |
| errorMessage | 错误消息 | 类型string |
| invalid | 检验失败，如果为true, 则无法重新上传 | 类型boolean |
| originFileObj | 原始文件对象，只有通过上传按钮选择的附件才有该对象 | 类型File |

### AttachmentFileChunk

1.5.2 版本新增属性

| 属性 | 说明 | 类型 |
| --- | --- | --- |
| file | AttachmentFile对象 | 类型AttachmentFile |
| total | 文件总大小 | 类型number |
| start | 分片起始位置 | 类型number |
| end | 分片结束位置 | 类型number |
| index | 分片索引 | 类型number |
| status | 状态 error \| success \| uploading | 类型string |
| percent | 上传进度, 0 至 100 | 类型number |

### ValidationRule

1.5.1 版本新增属性

| 属性 | 说明 | 类型 |
| --- | --- | --- |
| name | 校验的名称，可选值：minLength \| maxLength | 类型string |
| value | 校验值 | 类型number |
| message | 校验提示内容 | 类型string |
| disabled(1.5.2) | 禁用 | 类型boolean ({ dataSet }) => boolean |
