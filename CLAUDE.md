# CLAUDE.md · 爱心社「爱心足迹」查询系统

> **这份文件是本仓库唯一的工程交接文档。**  
> `README.md` 只面向使用者与评估者，**不写工程口径**、也不重复本文件的内容；  
> 任何工程约定以本文件为准。
> 写给 AI 协作者：读完这一份就该能安全地改这个仓库，不必先读完全部代码。  
> 改动代码后请**同步更新本文件**，尤其是第 3 节的红线与第 6 节的口径。  
> 工程类 skill 的仓库配置（issue tracker / 标签词表 / 领域文档）见文末「Agent skills」一节。

---

## 1. 一句话定位

北京大学学生爱心社的社员活动记录查询系统。社员输入**姓名 + 学号**，得到自己跨两个学年库  
的完整足迹：活动时间轴、部组分布、感想，以及可导出的 CSV 与一张可分享的 PNG 长图。

技术栈：**Streamlit（外壳 + 查数） + 零依赖静态前端（界面本体） + 飞书多维表格 Base（数据源）**。

### 1.1 界面现在长什么样（2026-10 起）

界面**不是** Streamlit 画的。它在 `static/web/` 里，是一套原生 HTML/CSS/JS 的静态站  
（无框架、无构建、无 npm）。Streamlit 只做三件事：**读 URL 参数 → 查飞书 → 把结果交给前端渲染**。

```
浏览器 ──► Streamlit 页面（app.py，只有一层空壳）
              └─ 自定义组件 iframe ──► /component/ui.embed.ax_footprint/index.html
                     │                        └─ style.css / app.js / data/*.js / assets/**
                     │                             （相对路径原样可用，因为它是真实 URL）
                     │
                     ├─ setComponentValue {name, sid} ──► Python 查飞书
                     └─ ◄── render {result: {status, member, degraded, unreadBases}, params}
```

**为什么用自定义组件而不是别的路**

| 方案 | 结论 |
| --- | --- |
| `st.components.v1.html`（srcdoc 内联整站） | srcdoc **没有真实 URL**，相对路径资源全废，得加 `<base>` 或把 654KB 图片全 base64；`location.search` 失效；**否决** |
| 另起一个 HTTP 服务挂静态站 + `POST /api/footprint` | 用户要的是「在 Streamlit 上呈现」，多一个进程就多一个部署面；**否决** |
| **自定义组件 `declare_component(path="static/web")`** | 前端拿到真实 URL，设计一字不改；**采用** |

**顺带解决的安全问题**：交接文档里那条「唯一可能造成真实安全事故」的红线（不要把仓库根目录  
挂成静态目录，否则 `.streamlit/secrets.toml` 可被下载）**在这个架构下不存在** ——  
被 HTTP 公开的只有组件根目录 `static/web/` 一个目录，而且 Streamlit 的组件文件服务会挡住 `..` 越界。  
`/.streamlit/secrets.toml`、`/config.py` 这些路径只会返回 Streamlit 自己的 SPA 外壳页，不是文件内容。

---

## 2. 当前规模（实测值，会随数据增长，用第 8 节的命令重新量）

| 指标 | 值 |
| --- | --- |
| Python 测试 | **246 项**，全绿，不触网、不需密钥 |
| 前端自检 | **156 项**，在真实浏览器里跑（`static/_work/run-selftest.mjs`）；该脚本另做 **7 项独立形态交互回归** |
| Streamlit 端到端验收 | **67 项**（`static/_work/e2e-streamlit.mjs`） |
| 自动发现的活动问卷表 | **171 张**（25-26 学年 125 + 26-27 学年 46） |
| 注册表构建耗时 | 约 13 秒（约 175 次 API 请求） |
| 单次社员查询 | 约 5 秒（**开同行伙伴后约翻倍请求量**，见 3.11） |
| 代码量 | Python 约 4300 行 + 前端约 1500 行（不含测试与资源） |

活动表数量、部组分布、数据库字段都会随时间变化 —— **任何写死的数字都只当参考**，  
以 `scripts/verify_live.py` 的实时输出为准。

---

## 3. 🚩 不可违反的硬约束

按重要性排序。每条都对应某次真实事故或用户的明确指令，**不要凭直觉放宽**。

### 3.1 取数范围 = 只访问「主表里已关联」的活动表

查询某人的参与记录时，**只访问该人主表记录里确实关联了 record_id 的那几张活动表**，  
其余一张都不碰。实现是 `feishu/member_query.py::linked_tables`，  
它是在 `collect_records` 里**唯一**的取数范围来源。

- **不许**扩大到「该人有档案的库里的全部活动表」。
- **不许**扩大到「全部库」。
- **不许**为了「多扫一点更全」而新增按姓名扫描的兜底通道 —— 那种通道曾经存在，已被用户要求删除。

**原因**：活动表访问是整条链路里最贵的一步，而**飞书 API 调用量有月度上限**。  
对只在 26-27 有档案的社员（本届新生多数如此）擅自加扫 25-26，就是每次查询白打 125 张表。  
守卫测试：`tests/test_member_query.py::test_collect_participations_never_widens_scope`，  
以及 `tests/test_partners.py::test_partner_scan_never_widens_scope`（守住 3.11 新开的那条路）。  
（它们不是恒真的：把 `tables_of` 改成返回全库会立刻失败。）

**代价（已知并接受）**：活动记录必须都已建立关联，否则那条记录对该社员不可见。  
这不是 bug，是刻意的取舍 —— 覆盖率情况见第 12 节。

### 3.2 不许硬编码活动表 id 或活动名映射

活动表 100% 靠「遍历 Block 树 + 找有没有指向主表的 link 字段」动态识别  
（`feishu/registry.py`）。主表侧指向活动表的 link 字段用于建立取数索引。  
历史上有一张 80 条的手工映射表，其中两处 id 错位（扫雪与爱心驿站指向同一张表），  
**这是重写的直接动因** —— 不要走回头路。骨干新增活动表后无需改任何代码。

### 3.3 部组只能来自文件夹层级

`resolve_group` 只认 `config.GROUP_COLORS` 里的 **9 个已知部组**（护老部 / 无障碍部 /  
儿童部 / 手语分社 / 资助部 / 组织部 / 宣传部 / 项目组 / 外联部），支持子串匹配  
（如「组织部26春」）。**认不出的一律返回 `None`，归入“其他”** ——  
不要拿最外层文件夹名顶替，否则「1+n第二期」这类专项工作流会伪装成部组。

也**不要**用入社问卷里填的「感兴趣的部组」——那是意愿，不是事实。

**前端不再有第二份部组清单**：`derive.js` 的 `groupOf()` 原样返回后端给的规范名，  
只兜住空值。判定权唯一在后端。**不要**在前端重新加一份「认识的部组」名单 ——  
那会制造「后端认得出、前端却归其他」的静默偏差。

### 3.4 敏感字段永不进入请求投影或结果

唯一黑名单来源是 `config.SENSITIVE_FIELDS`（身份证 / 志愿者编号 / 微信号等）。  
`feishu/client.py` 里有**两道断言**（出站字段名、入站字段字段），命中即抛  
`SensitiveFieldError`。注册表阶段也会把这些字段从 `safe_fields` 里剔掉。  
改了任何字段相关代码，必须让隐私回归用例保持通过（`tests/test_payload.py` 里也有针对  
**接口响应**的泄漏断言）。

### 3.5 主表认人：姓名与学号必须同时命中

`lookup_member` 只认「姓名归一后相等 **且** 学号归一后相等」的记录，只看姓名一律不算。  
查不到时按 `NOT_FOUND_*` 归因（`name` / `sid` / `sid_missing`），交给前端给对应文案。

**注意区分两件事**（历史上混淆过一次）：

- **主表认人** → 姓名 + 学号必须同时命中，不可放宽。
- ~~参与判定~~ → 已随扫表通道一起删除，现在**不存在**任何「仅姓名匹配」的路径。

**归因拿不到时不许编**：`pick_not_found_reason` 返回 `None` 表示「检索压根没成功」，  
这时 `ui/payload.py` 发 `status: "ERROR"`，前端显示「这次没能读到你的档案」。  
**绝不**降级成 `NOT_FOUND_NAME` —— 那会把社员引向补录问卷，而问题在系统这一侧。

### 3.6 学号必须过 `normalize_sid`

25-26 库的「学号」是**数字字段**，26-27 库是**文本字段**。  
`services/identity.normalize_sid` 把它们统一成纯数字字符串（`2024001.0` → `"2024001"`）。  
绕过它做比较会让跨库匹配永远失败。前端 `derive.js` 有一份同口径的实现（用于演示数据）。

### 3.7 演示数据绝不能出现在生产形态里

`static/web/data/mock-db.js` 是假数据库，**只在独立形态**（本地直接打开页面、跑自检）加载。  
生产形态（Streamlit 组件）下它**永远不会被请求**，这是结构上的保证，不是靠「记得删那行 `<script>`」：

1. `index.html` **本来就没有**静态引入它（`tests/test_frontend_contract.py` 守着）；
2. `bridge.js` 只在判定为独立形态时才动态加载它；
3. **第二道保险**：只要真收到过组件协议的 `streamlit:render`，就永久锁死演示数据  
   （`locked`），之后即便形态判据失效也只会显示「查不到」，不会拿假数据冒充。

形态判据本身也踩过坑：**只判 `window.parent !== window` 是错的** ——  
`_work/selftest.html` 就是把页面放进 iframe 里跑的，会被误判成组件，于是永远等不到宿主消息，  
自检第一句就超时。所以判据是「被嵌入」**且**「宿主留下了正标记」（URL 上的 `streamlitUrl`  
参数，或 iframe 上的 `sandbox` 属性）。

### 3.8 组件高度回传必须「去抖 + 高度没变就不发」

组件 iframe 的高度由前端上报（`bridge.js::reportHeight`），因为里面没有滚动条。  
**如果在收到 `streamlit:render` 时改写 DOM 并立刻回传高度，会形成自激回路**：  
render → 撑高 iframe → 宿主重排 → 再 render。实测 18 秒内收到 **1149 次** render。  
两道闸：`setTimeout` 40ms 去抖、`Math.abs(h - lastH) < 2` 就不发。  
改 `bridge.js` 的高度逻辑前先把 `e2e-streamlit.mjs` 的「无内层滚动条」几条断言跑一遍。

高度用 `body` 各子元素底边的最大值，**不要**用 `documentElement.scrollHeight`：  
内容比视口矮时后者等于视口高，会只增不减，切回入口页就留一片空白。

### 3.9 后端只发「原始记录 + 状态」，派生只在前端算一次

载荷**只有** `{status, member, degraded, unreadBases}` —— 后两个是后端的事实
（部组降级、哪些库这次没读到），不是派生数据。`stats` / `groups` / `terms` / `years`  
一律由 `static/web/data/derive.js` 在前端算，全站只有那一份实现。

- **不要**为了「让前端省点事」在后端也算一份 —— 两边各算一套必然出现自相矛盾  
  （历史上正是这样出现过「身份栏写着涉及 9 个部组，下面每个活动却都是『其他』」）。
- 反过来也成立：如果哪天决定挪到后端算，就必须**同时删掉前端的派生**，  
  不能两条路并存。守卫测试：`tests/test_frontend_contract.py`。
- 派生的唯一入口是 `derive.js::build(member, degraded)`，两条数据路径  
  （组件回传 / 演示数据）都必须过它。

### 3.10 不要「丢掉未知字段继续查」

字段被改名或删列后，接口会返回 `FieldNameNotFound`（1254045）。正确动作是抛  
`SchemaChangedError` → 重建注册表 → **只重试一次**（`services/schema_refresh.py`）。  
**绝不**把未知字段悄悄丢掉继续查 —— 学时字段一旦被改名，那样做会让整张表学时**静默变成 0**，  
比报错危险得多。宁可报错，不给错数字。

单表失败要隔离，但 `SchemaChangedError` 必须**穿透**（包括扫姓名列那条路，  
见 `scan_table_names`），否则自动重建触发不了。

### 3.11 同行伙伴：范围不许多、只投影姓名列、统计不到给 `None`

新前端的身份栏默认就显示「同行 N 位伙伴」，所以这项统计**每次查询都要做**，  
不是「用户点按钮才做」。三条边界钉死：

1. **范围**：扫姓名的表集合必须**恰好落在**本来就要取数的那几张关联表里（红线 3.1）。  
   多扫一张都是烧配额。
2. **投影**：只投影**姓名一列**（`scan_table_names`）。绝不能顺带把别人的感想、正文拉进内存。
3. **口径**：一张表都扫不动时返回 `None`（前端显示「—」），**不能退回 `0`** ——  
   0 会谎称「一个同场伙伴都没有」。

成本是**每张相关表 +1 次请求**（上限 `CO_PARTNER_CAP = 30` 张）；因为和取数共用同一个  
线程池、每张表的两次请求在同一个任务里顺序执行，所以**墙钟时间几乎不变**。  
`want_partners=True` 才会做这件事，默认关闭；结果有 10 分钟缓存。

**不要**把姓名花名册缓存下来长期驻留 —— 那意味着其他社员的姓名在服务端内存里留存，  
与「不展示任何其他社员信息」的口径有张力。

### 3.12 「没查成」不许被当成查询结果，也不许被缓存住

`pick_not_found_reason` 返回 `None` ⟺ **每个库的检索都失败了**。  
所以「`found=False` 且归因是 `None`」的含义是「我们根本不知道这个人在不在档案里」，  
**不是**一个查询结果。`ui/embed.py` 用一个专门的异常来表达它：

| 事项 | 做法 | 为什么 |
| --- | --- | --- |
| 表达 | 抛 `QueryUnavailable`，不返回失败值 | 见下一行 |
| **不许缓存** | 必须**抛异常**：`st.cache_data` 只缓存返回值，**不缓存抛异常的调用** | 返回失败值会被冻住 10 分钟，用户「再试一次」拿到的还是同一个失败 —— 实测复现过（2 次调用只真的跑了 1 次）。这正是「一直这样的话」的成因 |
| 重试 | `query_with_retry`：**只对「没查成」**等 1.5 秒重试一次 | 限流与网络抖动都是秒级的。而「查无此人」是确定答案，**不许**重试（白烧配额） |
| 诊断 | 记 `WARNING`，带上脱敏姓名 + 底层错误原文（Feishu 的 code / 表名） | 光回一句「系统取数出了点问题」等于没有信息 —— 排查时完全没法定位 |
| 用户文案 | 仍是前端自带的 `NOTICES.ERROR` | 「稍等一会儿再点一次」对瞬时失败就是正确建议；技术细节不该给社员看 |

守卫测试：`tests/test_query_unavailable.py`（含「失败没被缓存住」那条）。

**另外**：`ui/embed.query_payload` 里 `build_payload` 也必须在 `try` **里面**。  
它是我们自己的翻译代码，真出 bug 时用户该看到一条正常提示、完整栈进服务端日志，  
而不是整页变成 Streamlit 的「启动失败」。

### 3.13 不要碰 Streamlit 滚动容器的 overflow

`[data-testid="stMain"]` **就是**整页唯一的滚动容器 —— 它的父级 `stAppViewContainer` 是  
`overflow: hidden`，而文档本身不滚（实测 `documentElement.scrollHeight == clientHeight`）。  
把它设成 `overflow: visible` 会让**滚轮完全失效**（那个元素仍然可以被程序化滚动，  
所以只测 `scrollTop = N` 是发现不了这个 bug 的）。实测数据：改动前  
`stMain {overflowY: visible, 1623/1074}` → 滚不动；改回默认 `auto` → 手势滚动位移 549px。

外壳 CSS 只做「收干净」：隐藏 header/toolbar/footer、去掉 block-container 的 padding。  
**不要**动任何 `overflow`。守卫：`e2e-streamlit.mjs` 的「宿主滚动」三条。

### 3.14 「Streamlit 重发的 render」不等于「有新数据」

Streamlit 会在**组件元素自身重排**时重发 `streamlit:render` —— 包括我们上报新高度之后。  
前端如果见 render 就重建 DOM，用户在页面里的状态会被全部抹掉。实测症状：  
**「档案里点开一个部组，展开了又立刻自己收回去」**（足迹里展开的感想同理）。  
诊断依据：点击后 `open=1 contentH=955` → 1.2 秒后 `open=0 contentH=781`，  
而 JS 上下文标记不变（iframe 没重载）→ 是 JS 主动重渲染，不是浏览器刷新。

所以 `app.js` 的 `onResult` 必须先判断要不要重建 DOM，**两条判据缺一不可**：

1. 这条载荷是在回答用户刚提交的那次查询吗？—— 由 `bridge.js::claimPending` 按  
   **身份**（归一化「姓名 + 学号」）判断，失败码（没有 member）一律认作回答；
2. 否则，载荷与上一次**完全一样** → 认定为自发重渲染，什么都不做。

只看第 2 条会坏在「同一个人连查两次」：载荷一模一样，但那一次**必须**重新渲染。  
**两种形态都要记**这条「用户刚提交的查询」：只在组件形态记会坏在独立形态 ——  
页面永远停在「正在翻阅你的档案…」（真实发生过，`run-selftest.mjs` 里那 3 项守着）。  
守卫：`e2e-streamlit.mjs` 的「点开部组后保持展开」「展开感想后保持展开」「同一个人再查一次」。

### 3.15 导出 PNG 走 SVG 快照：**必须是 XML，不是 HTML**

导出长图（PNG）是把屏幕上那张卡片原样拍成位图（`app.js::snapshotCard`），
而不是用 canvas 重画一遍 —— 重画等于给版式写第二份实现，改样式时两边必然漂移。
管线：克隆 `.card` → `<img>` 换 data URI → 取样式表里非媒体查询的规则 → SVG foreignObject
→ canvas → `toBlob('image/png')`。

四条不能省（前两条各烧掉半小时，症状都只有一句「快照渲染失败」）：

1. **克隆节点用 `XMLSerializer`，绝不用 `outerHTML`。** SVG 走 `<img>` 加载时按 **XML**
   解析，而 `outerHTML` 是 HTML 序列化：`<img>` 不会自闭合，于是整个 SVG 解析失败，
   回调只有 `img.onerror`，**看不出任何原因**。`XMLSerializer` 还会补上
   `xmlns="http://www.w3.org/1999/xhtml"`，foreignObject 正需要它。
2. **样式文本与内联 `style` 属性都要 XML 转义。** CSS 里可能有 `<` / `&`；而 computed 的
   `font-family` 带**双引号**，直接塞进 `style="…"` 会把属性截断。
3. **`@media` 规则必须丢掉。** 渲染成位图时媒体查询按 SVG 自己的宽度求值，
   540px 会命中手机版样式。所以 `collectCss()` 只收 `rule.type === 1`。
4. **`body` 的继承属性要显式搬到快照根节点。** `<style>` 按 SVG 文档生效，那里没有 `body`，
   卡片就继承不到字体与文字颜色（会变成 Times 黑字）。

另外：克隆节点要加 `.snapping` 把动效钉死在终态，否则可能拍到 `anim-rise` 中途的半透明卡；
canvas 先铺白底（PNG 透明区在相册里会显示成黑块）。

**⑤ 高度：必须在「与快照同一个版式上下文」里量，而且宽度要用设计宽度**

用户报的「手机端和电脑端导出图都有不同程度的截断」是三个错叠在一起，缺一个都还会犯：

| 错 | 症状 | 现在怎么做 |
| --- | --- | --- |
| 宽度取 `card.offsetWidth` | 手机上卡片被压到 354px，还会命中 CSS 的手机断点（`@media max-width:620px`）→ 导出图变成 **648×2140**：又窄又长、活动名挤成三行、还只拍到一半 | 宽度取 **`max-width`（设计宽度 540）**，`cardDesignWidth()`。手机与电脑因此导出**同一张图** |
| 高度在主文档里量（`card.offsetHeight`） | 主文档的媒体查询按**视口**求值，而快照里注入的 CSS 已经把 `@media` 丢掉（固定桌面版式）——两边版式不同，量出来的高度必然对不上 | 在**隐藏 iframe**（宽 900，>620 避开手机断点）里、放一个固定 540 宽的容器量高度 → 与快照逐像素同版式 |
| **`line-height` 按算出来的像素值复制** | body 的 `25.6px` 是「16px×1.6」的结果，写死成 25.6px 之后，卡片标题（30px）与统计数字（27px）的行盒被压扁；而正文行（12.5px）反而变高 → **快照里的卡片与屏幕不一样高**，内容顶出 `foreignObject` 被裁掉 | `line-height` 必须复制成**比例**（`lh / fs`）。实测这份差异：标题块 −19.6px、统计块 −8.6px、正文行 +17px，合计 −11px —— 就是那 20~70px 的截断 |

**⑥ 最终高度由像素说了算**：先按 `量出来的高度 × 1.15 + 60px` 渲染（多留余量），
再用 `trimBottom()` 从下往上找**最后一行不是纯白**的像素 —— 那就是卡片的底边，
按它把画布裁掉。两个方向都不会错：**永远不会切掉内容，也不会留白边**，
导出图的高度就精确等于卡片的内容高度。为此 `snapshotBaseStyle` 的底色刻意用**纯白**
（不是 `--paper`），这样「纯白」≡「卡片之外」，裁剪才有判据。

实测（四种组合，高度全部精确相等，两条路径逐字节相同）：

| 场景 | 屏幕上的卡片 | 导出图 |
| --- | --- | --- |
| 组件形态 · fixture 张三（4 场） | 540×799 | 1080×1598 |
| 组件形态 · 真实高梓凯（14 场）桌面 | 540×1112 | 1080×2224 |
| 组件形态 · 真实高梓凯 手机视口 | 354×1007（手机版式） | 1080×2224（与桌面**逐字节相同**） |
| 独立形态 · 假库林知遥（21 场，最长） | 540×1331 | 1080×2662 |

守卫：`e2e-streamlit.mjs` 四条 —— 导出宽度是 1080（不跟手机缩水）、
导出高度与卡片真实高度一致（≤12px，实测 0）、手机视口下卡片确实被压窄（前提成立）、
手机端与电脑端导出的尺寸完全相同。**只验「有张 PNG」是不够的**：
那三条断言在截断的旧版本上照样全绿。

**不许用 `window.print()` 代替它** —— 打印/存 PDF 那条路已按用户要求删除
（`@media print` 与 `#print` 按钮都已移除），守卫是 `e2e-streamlit.mjs` 里
「不再有打印按钮」那一条。产物真伪由三条断言钉住：MIME、PNG 魔数、能被解码成正尺寸。

### 3.16 「有个库没读到」绝不许说成「你没有活动 / 没有这个人」

用户真实报过两次同一句话：查自己的档案，页面说
**「档案找到了，还没有关联到活动 —— 请联系骨干补上关联」**，而他其实有 14 场活动。
第二次他给出了决定性线索：**在 26-27 库给同一个人补一条关联后，页面正常了，
但只显示 26-27 这一条，25-26 的 14 场全部消失。**
→ 说明 25-26 的关联**从头到尾没被读到**，而不是「没有关联」。

两个成因，机制不同、用户看到的现象一模一样：

| 成因 | 机制 | 现在怎么暴露 |
| --- | --- | --- |
| **A. 该库的主表字段没读到**（`base:field:read` 未授权 / 构建时被限流） | `main_fields=[]` → `main_link_index={}` → 该库每张表的 `main_link_field` 都成了空串 → **关联列一个都不进主表投影** → 拿不到 link record_id → 该库 **0 场活动**，而人还是找得到 | `ActivityRegistry.link_blind` → `bases_unread` → 「这次没能读全」 |
| **B. 该库的 block 树没读到** | 该库的活动表一张都没被发现 → 同样 0 场活动 | 同上 |

⚠️ 两个成因都**不抛异常**：`lookup_member` 一切正常（人找得到、归因也正常）。
所以判据不能是「有没有抛异常」，必须是「这个库的关联是不是根本看不见」。
（A 是最隐蔽的一个：注册表看起来是好的 —— 125 张表都在、部组也对，
只是每张表的 `main_link_field` 是空串。）

**更糟的是它会被缓存 24 小时**：`load_registry` 是全局 `st.cache_data`。
用户报第二次时正是如此 —— 他为了让我的 Python 改动生效而**重启了应用**，
重启触发了一次新的注册表构建，这次恰好主表字段没读到，于是往后 24 小时
所有人的查询都看不到 25-26 的活动，而页面把责任推给了他的数据。
（"改动之前一切正常"就是这么来的：旧进程里缓存着上一份健康的注册表。）

现在的做法：

| 事实 | 载体 | 前端说法 |
| --- | --- | --- |
| 主表有库没读到 / 该库关联看不见 | `bases_unread` → 载荷 `unreadBases` | 0 场 → 「这次没能读全你的档案」（系统侧，稍等重试）<br>有活动 → 照常显示 + 说明条「下面可能少了部分活动」 |
| 读全了，确实没关联 | `unreadBases == []` | 才说「还没有关联到活动」（数据侧，找骨干） |

四条配套的不变量：

1. **不完整的结果不许被缓存。** `query_with_retry` 重试一次后仍不完整就抛
   `QueryIncomplete`（异常里**带着数据** —— 不完整 ≠ 不可用），
   `query_payload` 接住它照常渲染。用异常是因为 `st.cache_data` 不缓存抛异常的调用；
   返回它就会被冻住 10 分钟，用户重试多少次都是同一份残缺（与红线 3.12 同源）。
2. **有库没读到 ⇒「查无此人」这个结论不成立。** 那个人可能就在没读到的库里，
   所以这时 `not_found_reason` 一律给 `None`（＝「没查成」），
   绝不拿另一个库的归因当结论 —— 那会把人引向补录问卷。方向相反，错法一样。
3. **只认「整个库没读到」。** 单张活动表失败**不算**不完整：那种残缺只少一两场活动，
   为它把整份结果判死，用户会因为 172 张表里的一张打嗝而什么都看不到（见 §12）。
4. **读主表字段失败要先重试一次**（`REGISTRY_FIELD_RETRY_PAUSE`）。这是「关联全瞎」的
   唯一触发点，而限流是这里最常见的成因 —— 重建一份注册表要 170+ 次请求，
   不重试就可能把一份关联全瞎的注册表缓存 24 小时。

守卫：`tests/test_query_unavailable.py`（判据 / 重试 / 不许缓存 / 载荷带 unreadBases）、
`tests/test_member_query.py` 的两条（**主表字段读不到** → 标成没读到；
主表检索失败 → 标成没读到）、
`tests/test_frontend_contract.py`（前端必须真的读 unreadBases 且有 INCOMPLETE 文案）、
`run-selftest.mjs` 那 4 项（`?incomplete=1` 造出这一态，验两句话没有混）。
另有 `scripts/verify_live.py` 打出「认得活动关联列的表：N / M 张」—— 这一行就能一眼看出
是否发生了成因 A。

---

## 4. 数据流与分层

```
飞书 Block 树（含文件夹）
  └─ 逐表探测：有 link 字段指回主表？ → 是活动问卷表
       └─ 文件夹层级 → 部组；文件夹名/表名 → 学期
       └─ 字段名正则 → 学时字段 / 时间字段
                    ↓  产出 ActivityRegistry（可缓存快照）
主表记录（姓名+学号命中）
  └─ 主表 link 字段 → 活动表 record_id 列表
       └─ 每张表两个请求（同一个线程池任务内）：
            batch_get_records → 本人参与记录
            search_records(仅姓名列) → 同场伙伴姓名（可选）
            └─ collect_records() → CollectedRecords
                 └─ ui/payload.build_payload() → 前端契约 JSON
                      └─ 组件 render 消息 → derive.js 派生 → 渲染
```

**严格四层，依赖单向**：

| 层 | 目录 | 允许做什么 |
| --- | --- | --- |
| 数据层 | `feishu/` | **唯一**发网络请求的地方；把两种接口形态归一化 |
| 业务层 | `services/` | **纯函数**：无网络、无 Streamlit，便于单测 |
| 适配层 | `ui/payload.py` | 后端模型 → 前端契约 JSON。**纯函数**，不 import streamlit |
| 宿主层 | `ui/embed.py` + `app.py` + `static/web/` | 组件声明、缓存装配、前端渲染 |

**唯一缝（seam）**：`feishu/protocol.BitableClient`。上层只依赖这个 Protocol，  
真实实现走飞书 HTTP（`feishu/client.py`），测试与演示实现读本地 fixture  
（`feishu/fake.py`，**同一份**，避免两套假实现漂移）。

---

## 5. 文件地图

```
app.py                      Streamlit 入口；只调用 ui.embed.render() + 页面级异常兜底（避免白屏）
config.py                   纯常量 + 容错配置加载器。字段白名单/敏感黑名单、部组清单与配色、
                            学期归一、活动名清洗、字段探测正则、TTL/并发默认值
CLAUDE.md                   本文件（唯一交接文档）

feishu/  ── 数据层（唯一网络出口）
  protocol.py               BitableClient 协议 —— 测试与真实的唯一缝
  client.py                 HTTP 客户端：token 单例复用、退避重试、v3→v1 回退、字段投影守卫
  schema.py                 把 base/v3 与 bitable/v1 两种 JSON 归一成同一种形状；单元格取值工具
  registry.py               活动注册表：遍历 Block 树 + 探测 link 字段 + 文件夹推导部组 + 字段探测
  member_query.py           单成员跨库查询：认人、归因、只按关联取数、汇总参与记录、
                            scan_table_names / collect_records（同行伙伴）
  models.py                 不可变 dataclass：ActivityTable / ActivityRegistry / MemberRecord /
                            Participation / Footprint / MembershipDate / TimelineItem / CollectedRecords
  fake.py                   内存版客户端，测试与演示共用

services/  ── 业务层（纯函数）
  identity.py               学号/姓名归一化、跨库合并（MergedMember）
  membership_date.py        入社日期口径、日期格式化、入社天数
  footprint.py              时间轴排序、学时汇总、部组聚合、count_co_partners
  schema_refresh.py         with_schema_refresh：命中 SchemaChangedError 时重建并只重试一次

ui/  ── 表现层
  payload.py                后端模型 → 前端契约 JSON（纯函数，唯一翻译点）
  embed.py                  组件声明（declare_component(path=static/web)）、缓存装配、编排；
                            QueryUnavailable / is_unavailable / query_with_retry（见 3.12）

static/web/  ── 组件根目录（**会被 HTTP 公开**，只放运行期文件）
  index.html                入口骨架：品牌栏、入口表单、加载/提示区、三个视图面板
  style.css                 全部样式：设计令牌、三视图、导出快照、动效
  app.js                    全部渲染逻辑：视图、时间轴曲线、交互、导出 PNG 长图与 CSV
  data/derive.js            **唯一**一份派生实现（stats/groups/terms/years）+ 徽记路径
  data/bridge.js            **唯一**数据通道：组件形态 / 独立形态、高度上报、形态判据
  data/mock-db.js           演示用假数据库。**只在独立形态动态加载**（见 3.7）
  assets/**                 10 枚部组徽记、小径插画、纸纹、社徽、卡片栏图与二维码

static/前端契约.md           更细的前端契约与实现说明（时间轴数学、动效、可访问性、踩过的坑）
                            ← 放在组件目录**同级**，因为组件目录里的东西会被 HTTP 公开

static/_work/  ── 开发与验证工具（同样不会被公开）
  run-selftest.mjs          一键跑前端自检（自带静态服务器 + 一次性浏览器 profile）
  e2e-streamlit.mjs         Streamlit 端到端验收 + 逐视图截图
  selftest.html             156 项前端回归断言（在真实浏览器里驱动 web/index.html）
  serve.py                  静态服务器（对所有响应发 no-store）
  shot.ps1 / phone-shot.ps1 / measure*.html                 截图与量高工具

docs/                       设计源文件、飞书结构分析报告，以及工程类 skill 的仓库配置
  ├ 爱心社社员档案_飞书多维表格结构分析.md   ← 想了解 Base 的真实结构看这份
  └ agents/                 工程类 skill 的仓库配置（见文末「Agent skills」）
      ├ issue-tracker.md    任务/bug 记在哪、怎么用 gh 操作
      ├ triage-labels.md    五个 triage 角色 ↔ 实际标签字符串
      └ domain.md           领域文档放哪、怎么用它的词汇
scripts/verify_live.py      真实接口联调自检（用真实密钥，只打印结论不做断言）
tests/                      246 项单元测试 + 录制的 JSON fixture（blocks/fields/records）
.github/workflows/ci.yml    跑测试 + 密钥泄漏扫描
```

---

## 6. 领域口径（改数据相关代码前必读）

| 项目 | 口径 |
| --- | --- |
| 主键 | 归一化后的「姓名 + 学号」；学号统一成纯数字字符串 |
| 活动表识别 | Block 树里的 table 且**有 link 字段指回主表**；排除主表自身、`FORBIDDEN_TABLE_IDS`、模板/反馈渠道类表名 |
| 活动名 | 剥掉「反馈、学时问卷」「问卷」「副本」「-结果分析」等后缀（`config.ACTIVITY_NAME_SUFFIXES`） |
| 部组 | 表格在 Base 里的**文件夹归属**；只认 9 个已知部组，其余归「其他」；前端不再二次判定 |
| 学期 | **三级**：① 文件夹名或表名里的「2025秋 / 26春 / 暑假」（骨干维护的事实，优先）；② 两者都给不出时，按**活动日期**归入 —— 9–12 月＝当年秋、1–2 月＝**上一年**秋（秋季学期跨年）、3–8 月＝当年春（`config.term_from_date`）；③ 连活动日期都没有 → `未标注学期`。统一成四位年份 + 季节，**永远不编**年份（见 `tests/test_term_from_date.py` 的分界表） |
| 入社日期 | 两库全部记录取最早：优先「入社日期」字段真实值（25-26 库有）→ `joinDateSource = "filled"`；缺该字段则回退 **Base 记录 `created_time`** → `"created"`；都没有 → `joinDate = null` / `"none"`（前端显示「—」）。⚠️ 批量导入的行 created_time 是导入时刻，可能晚于实际入社时间 |
| 志愿学时 | 字段名不统一（志愿时长 / 志愿学时 / 工时），按 `HOURS_RE` 正则探测；同条记录多个学时字段则**求和** |
| 参与时间 | 字段名更野（参与时间 / 填写日期 / 签到时间），`TIME_RE` 同时认「时间」与「日期」；`TIME_STRONG_HINTS` 排序 |
| 时间轴排序 | 参与时间 → 学期标签 → 记录创建时间，三级回退 |
| 感想（前端 `note`） | **只取 `reflection`（感想类字段），不取 `content`（核心内容/环节）**。实心圆点的语义是「这一场留下了你的感想」，把活动描述塞进去等于替社员编造语气。取不到就留空 → 前端画空心圆点 |
| 置信度 | 取数只走关联后**恒为 high**；`medium` / `low` 是历史遗留。前端 CSV **已不再输出**「置信度」列（恒定的列没有信息量） |
| 同行伙伴 | 每张相关表扫一次姓名列，上限 `CO_PARTNER_CAP = 30` 张；人数按姓名去重、排除本人；**只出人数不出姓名**；统计不到发 `null` |
| 缓存 | 注册表 24 小时（**全局共用**）；单次查询结果 10 分钟 |
| 导出物 | 前端 HTML 卡片 → **PNG 长图**（浏览器内快照，见红线 3.15）+ CSV。服务端海报（`services/poster.py` / Pillow）**已删除**；**打印/存 PDF 那条路也已删除** |

---

## 7. 飞书接口的坑（每条都是一次真实事故）

代码里都已处理。**改数据层之前先看这张表**，否则很容易把已修好的东西改坏。

| 现象 | 根因 | 现在的处理 |
| --- | --- | --- |
| **部分活动表凭空消失**，且每次消失的还不一样 | 旧版接口把**限流**报成 `HTTP 400` + `code 99991400`（**不是 429**）。只按状态码判断会把请求直接判死，被限流的那张表被丢掉，而注册表要缓存 24 小时。修复前连跑三次得到 169 / 165 / 171 张 | `99991400 / 99991404 / 1254290` 纳入可重试判定 + 退避重试 |
| **整张表的数据一条都拿不到** | 请求投影 `field_names` 里带**超过 50 字**的字段名，飞书会拒掉**整个请求**（`field validation failed`，`99992402`），而不是忽略那一个字段。触发源是有人把问卷题干当成了列名（最长 78 字） | API 边界 `client.usable_names()` 统一剔除；注册表侧 `safe_fields` / 学时 / 时间 / 主表投影同步过滤。投影被剔空则**宁可报错**，也不退化成「不带 field_names」（那会拉回全部字段、越过隐私边界） |
| 骨干改个列名，那张表就整体报错 | 缓存 24 小时的旧字段名触发 `FieldNameNotFound`（`1254045`） | 抛 `SchemaChangedError`，穿透单表隔离，重建注册表后**只重试一次** |
| 关联取不到任何数据 | link 单元格的键名是 `link_record_ids`（不是旧文档里的 `record_ids`） | 两种键名都兼容（`schema.cell_link_record_ids`） |
| 按姓名筛选失效、返回整表 | 旧版 `records/search` **不认 `keyword`**（传了也返回整表） | 翻译成 `filter` 条件下推到服务端；再不行退化为全量拉取 + 客户端筛 |
| 新版接口整体不可用 | 新版 v3 需要 4 个独立 scope（`base:block:read` / `base:table:read` / `base:field:read` / `base:record:read`） | 自动回退到旧版 `bitable/v1`。**只有 `base:block:read` 没有旧版对应**（文件夹树只存在于新版），缺它会降级为「扁平表列表」、部组退化为「其他」并在页面提示（`degraded: true`） |
| 读不到某个库的数据 | 该库没把应用加为**协作者**（`1254302 RolePermNotAllow`） | 见第 8.4 节的飞书后台配置 |
| **档案找到了，却一场活动都没有** | 该库的**主表字段没读到**（`base:field:read` 未授权 / 构建时被限流）→ 关联列一个都不进主表投影 → 该库的关联**全部看不见**，而人还是找得到、**全程不报错**。用户报过：25-26 有 14 场，页面却说「还没有关联到活动」 | 注册表记 `ActivityRegistry.link_blind` → 查询侧当成「没读到」（红线 3.16）；`load_registry` 记 WARNING；`verify_live.py` 打出「认得活动关联列的表：0/N」。读主表字段失败会**先重试一次**。恢复：修好权限后调 `ui.embed.refresh()` |

---

## 8. 环境、命令与调试

### 8.1 跑测试（**固定用系统 Python 3.9**）

```bash
"C:/Users/gzk16/AppData/Local/Programs/Python/Python39/python.exe" -m pytest
```

系统 Python 3.9 已装齐 pytest / streamlit / requests。  
**本机 pip 装包被沙箱拦**（curl 通但 pip 报 no versions）—— 不要折腾新建 venv。  
前端**不需要**任何 Python 依赖（`pillow` 已随海报一起删掉）。

### 8.2 本地看界面

```bash
# 演示模式：用 tests/fixtures 里录制的真实响应形状，不需要密钥
AX_DEMO=1 "C:/Users/gzk16/AppData/Local/Programs/Python/Python39/python.exe" -m streamlit run app.py

# 真实模式（需要 .streamlit/secrets.toml）
"C:/Users/gzk16/AppData/Local/Programs/Python/Python39/python.exe" -m streamlit run app.py
```

带参进入（便于分享与截图）：`http://localhost:8501/?name=张三&sid=2300017473`  
（组件形态下这些开关由 **Python 从 `st.query_params` 读出来再透传**给前端；  
前端自己读的是 `document.referrer`，因为组件 iframe 的 search 里只有 Streamlit 附加的 `streamlitUrl`。）

**演示账号有两套，别混**：

| 场景 | 可用账号 |
| --- | --- |
| `AX_DEMO=1`（真实后端代码路径 + 录制 fixture） | 张三 / 2300017473、李四 / 2500018888、钱只二五 / 2300018888、赵无号 / 任意（缺学号） |
| 独立打开 `static/web/index.html`（假数据库） | 林知遥 / 2300015108（21 场主演示）、陈屿、苏晚（边界）、沈砚（空记录）、周叙白（缺学号）、张三 / 1234567890（查不到姓名） |

### 8.3 前端自检与端到端验收（**别靠肉眼**）

```bash
# 前端回归：156 项断言 + 7 项独立形态交互回归，自带静态服务器与一次性浏览器 profile
node static/_work/run-selftest.mjs

# Streamlit 端到端：先起 Streamlit，再跑（67 项 + 逐视图截图）
AX_DEMO=1 python -m streamlit run app.py --server.headless true --server.port 8602
node static/_work/e2e-streamlit.mjs http://127.0.0.1:8602 static/_work/e2e-shots
```

> 别照抄老文档里那条 `msedge --headless=new --virtual-time-budget=… --dump-dom`：  
> `index.html` 会在运行时**动态加载** `mock-db.js`，虚拟时间预算会在动态脚本到位之前  
> 就把页面判定为「没有待办任务」而收工，于是拿到一个还没出结果的页面，报  
> `EXCEPTION timeout` —— 是跑法的假阴性，不是前端坏了。`run-selftest.mjs` 改成等  
> `#report` 里真的出现 `RESULT` 再收，并打开 `Emulation.setFocusEmulationEnabled`  
> （不开的话 `el.focus()` 不派发 focus 事件，「键盘聚焦圆点等价于悬停」那条会在  
> **完全未改动的原版前端上同样失败**）。

**写前端回归时最容易骗到自己的六件事**（都真实踩过，脚本里都有对应处理）：

1. **抓到隐藏的旧组件框。** Streamlit 重跑时会短暂留下一个隐藏 iframe，里面 DOM 齐全但  
   没有布局盒，`el.click()` 与真实交互都不生效。选择器必须挑 `clientHeight > 0` 的那个。
2. **测试把要验的东西自己 stub 掉了。** 想验「点下载链接会不会生成 Blob」，就不能把  
   `HTMLAnchorElement.prototype.click` 整个换掉 —— 那样被点的元素根本不派发事件。  
   用 `dispatchEvent` 绕开自己装的桩。
3. **拿竞态当 bug。** 高度上报是去抖 40ms + postMessage + React 重排，导出卡还要等  
   161KB 栏图加载完才长到最终高度。断言前要**轮询等它贴合**。
4. **在没有溢出的页面上测「能不能滚」。** 档案视图只有 781px 高，在它上面测只会得到  
   「没东西可滚」的假阴性 —— 要在足迹视图（1600+px）上测。
5. **用 `Input.dispatchMouseEvent('mouseWheel')` 测滚轮。** 无头下它**派发不到任何元素**  
   （位移恒为 0）；改用 `Input.synthesizeScrollGesture`，它真的走 Chrome 的滚动链  
   （实测位移 549px）。
6. **拿粗糙的像素统计下结论。** 我按「暗红像素 > 20 的行就是红带」扫导出图，
   扫出一条「不存在的全宽红带」并差点去改样式 —— 实际那几行是**红色标语文字**被算进去了。
   要判定视觉异常就裁剪放大**看一眼**，别只看自己写的统计量。

浏览器扩展也会往控制台吐 `Could not establish connection` 之类的错，那是扩展的噪音、  
不是页面的问题 —— 两个脚本都用 `--disable-extensions` 关掉了。

### 8.4 真实接口联调自检

改了数据层代码后必跑（**需要真实密钥，只读不写**）：

```bash
python scripts/verify_live.py              # 全量自检
python scripts/verify_live.py --skip-query # 只建注册表，不查具体社员
```

它会打印：接口版本、是否降级、两个库各发现多少张活动表、部组分布、字段探测抽样、  
敏感字段泄漏检查、一次真实社员查询结果。打印姓名时做脱敏。  
**判断改动是否无损，就看这里的活动表数量与命中数是否与改前一致。**

新版前端已在线上真实库上跑通并**正式部署**（10 个社员、两库各 5 个，10/10 出结果；
172 张活动表、无敏感字段泄漏），也完成了一次真人全流程走查。仍值得核对：  
`院系` 是否为空、`想对爱心社说的话` 是否取到、活动条数是否与骨干手工数的一致。

### 8.4.1 社员报「这次没能读到你的档案」时怎么查

那个提示就是 `status: "ERROR"`，含义是「**我们没查成**」，不是「查无此人」。  
现在它在服务端控制台一定会留下可执行的原因（在**应用日志**里搜 `ui.embed`）：

```
WARNING ui.embed: 取数失败（非查无此人）｜高＊＊｜[25-26 学年] 检索主表失败：<飞书返回的原文>
```

* 带 `WARNING` 的是**基础设施失败**（限流 / 网络 / 权限）—— 会**自动重试一次**，  
  且**不会被缓存**，所以「稍等再点一次」真的会重新查（见红线 3.12）。
* 带 `Traceback` 的是**我们自己的代码出错**（翻译层 / 编排）—— 按栈去改代码。
* 一条日志都没有？那说明前端根本没把请求发出来（看浏览器控制台），与数据层无关。

Streamlit Community Cloud 上在 **Manage app → Logs** 里看同一份日志。

### 8.4.2 社员报「档案找到了，但一场活动都没有」时怎么查

先分清**两件完全不同的事**，它们的处理办法正好相反：

| 页面上的话 | 含义 | 怎么办 |
| --- | --- | --- |
| 「档案找到了，还没有关联到活动」 | 三个库**都读到了**，那份档案确实没建关联 | 数据补录：让骨干在飞书里把活动记录关联到这条档案 |
| 「这次没能读全你的档案」 | **有库没读到**（限流 / 权限 / 网络），结果可能偏少 | 系统问题：稍等重试；一直这样就看下面的日志 |

日志里搜 `ui.embed`：

```
WARNING ui.embed: 取数不完整（有库没读到，结果可能偏少）｜高＊＊｜未读到：25-26 学年
```

* **有这条 WARNING** → 就是读不全。已经在 `query_with_retry` 里自动重试过一次，
  且**不完整的结果不进缓存**，所以「稍等再点一次」真的会重新查（红线 3.16）。
  反复出现的话，按 `未读到` 后面的库名去查那个库的协作者权限（§8.5）或当时的限流。
* **没有这条 WARNING，且页面说「还没有关联到活动」** → 这是**数据侧**的结论，可信。
  用 `python scripts/verify_live.py` 看那位社员主表记录里的 link 字段数：
  0 个就是真的没建关联。

⚠️ 查这条之前先确认**跑的是最新代码**：这个提示是 2026-10 之后才有的。
旧版本遇到同样的情况会直接说「还没有关联到活动」，从而把系统故障说成数据问题 ——
那正是用户报过的那一次。

### 8.5 飞书后台配置（新克隆仓库必做，最容易漏）

1. **开通权限并创建版本发布**（不发布不生效）：`bitable:app` 必需；  
   `base:block:read` 强烈建议（**这是部组标签的唯一来源**，缺了部组全变「其他」）。
2. **把应用加为每个库的协作者**。⚠️ 入口**不在「分享」面板**（那里只搜成员和用户组，  
   搜不到应用）：
   > 打开多维表格 → 右上角 **「···」→「···更多」→「添加文档应用」** → 搜应用名 →  
   > 权限选 **「可管理」**。
   两个库都要做。**这两个库都开了高级权限，必须给「可管理」**，给「可编辑」仍报 `1254302`。  
   若「添加文档应用」里也搜不到：① 发布版本的「可用范围」需包含该库所有者；  
   ② 应用至少开通任意一个云文档 API 权限。

   **API 加协作者走不通，别再试**：`member_type: "appid"` 被无条件拒绝（`1063001`）；  
   用应用 open_id 需要机器人能力，本应用没开（`bot/v3/info` 返回 `11205`）。**只能走 UI。**

### 8.6 密钥与配置

`.streamlit/secrets.toml` **不在仓库里**（`.gitignore` 排除，CI 还有一道扫描）。  
新克隆需自建：

```toml
[feishu]
app_id = "cli_你的应用ID"
app_secret = "你的应用密钥"

[base_25_26]
base_token = "第一个多维表格的 base_token"
main_table_id = "「社员档案」主表的 table_id"

[base_26_27]
base_token = "第二个多维表格的 base_token"
main_table_id = "「社员档案」主表的 table_id"
```

`base_token` / `main_table_id` 从 URL 里取：`https://<租户>.feishu.cn/base/<base_token>?table=<table_id>`。  
也可用环境变量：`APP_ID` / `APP_SECRET` / `BASE_25_26_TOKEN` / `BASE_25_26_TABLE_ID` /  
`BASE_26_27_TOKEN` / `BASE_26_27_TABLE_ID` / `REGISTRY_TTL` / `MEMBER_TTL` / `MAX_WORKERS`。

**配置缺失时，报错必须说清「到底读到了什么」**（`config.describe_source`）：它会列出实际  
读到的**段名与字段名**，从而把三种完全不同的情况区分开 —— ① 只粘了 `key = "value"` 而没写  
`[feishu]` 段头（报错里会显示「顶层」）；② 段名拼错或大小写不对（会显示 `[Feishu]`）；  
③ TOML 语法错（会带出解析器异常）。**绝不要把配置的值打进报错**，并在渲染处转义。  
`tests/test_config.py` 守着这些。`app.py` 最外层还有一道兜底，异常文本用 `html.escape` 转义。

### 8.7 Windows 上的坑

- **没有 watchdog**：Streamlit 不监听被导入模块的改动。**改完 Python 代码必须手动重启服务**。  
  （改 `static/web/**` 不用重启：组件文件是每次请求现读的，但**浏览器会缓存非 HTML 资源**，  
  所以要推进 `?v=` 版本号或强制刷新。）
- **旧进程占端口**：旧进程还占着端口时，新起的会**静默失败**（Windows 的 `SO_REUSEADDR`  
  允许两个进程绑同一端口），你看到的仍是旧页面。实测踩过：8777 上蹲着一个几小时前启动、  
  根目录还挂在别处的服务器，新服务器打印了「serving …」却收不到任何请求。  
  用 `netstat -ano | findstr :<port>` 找 PID 再 `taskkill /F /PID <pid>`，**或者干脆换个端口**。
- 界面验收必须走 `static/_work/` 里那两个脚本：它们是「无头 Edge + CDP + 一次性 profile」，  
  `--screenshot` 只能拍到骨架屏。

---

## 9. 改代码时的契约

- **要发网络请求 → 只加在 `feishu/`**。业务层与视图层不许直接 import `requests`。
- **新数据源 → 实现 `feishu/protocol.BitableClient`**，不要改上层调用。
- **所有新字段名先进 `config.MEMBER_READ_WHITELIST`**，否则不会被请求；  
  同步隐私清单与测试。想让它进入接口响应，再在 `ui/payload.py` 里翻译一下。
- **前端契约只有一处翻译点**：`ui/payload.py`。改载荷键名必须同时改  
  `tests/test_frontend_contract.py` 里的键集合。
- **派生逻辑只加在 `static/web/data/derive.js`**（红线 3.9）。
- **改 `static/web/**` 的任何图片或样式 → 必须推进版本号**（红线：`derive.js` 的 `ASSET_V`、  
  `index.html` 的 `?v=`、`app.js`/`style.css` 里的图片引用，四处必须一致，  
  `tests/test_frontend_contract.py` 会检查）。
- **不要往组件目录 `static/web/` 里放开发工具**：那个目录会被 HTTP 公开。
- **单表失败要隔离**，但 `SchemaChangedError` 必须**穿透**（`raise`），否则自动重建触发不了。
- **新错误码 → 先判断它属于哪一类**：可重试（限流）/ 走 v1 回退（新版不可用）/ 语义化（结构变更）。  
  分错类会造成静默丢数据。
- **`load_registry` 的签名里不许有任何参数**（红线见下）。缓存键里一旦掺进会话级的东西  
  （如 nonce），每个新访客都会重建一次注册表（约 175 次请求）。所有会话共用同一份（TTL 24 小时）。  
  **代价（有意接受）**：点「刷新数据」对所有人都生效。  
  （`ui/embed.py::refresh()` 是那个入口，新前端没有按钮，需要时从代码或 REPL 调。）

---

## 10. 常见任务 → 改哪里

| 想做的事 | 动哪里 |
| --- | --- |
| 骨干新增了活动表，让它出现 | 不用改代码；调 `ui.embed.refresh()`（注册表 TTL 24h，且**全局生效**） |
| 调整学时/时间字段的识别规则 | `config.HOURS_RE` / `TIME_RE` / `TIME_STRONG_HINTS` + `registry.detect_*` |
| 改部组清单或配色 | `config.GROUP_COLORS` / `GROUP_FALLBACK_COLOR` |
| 改前端样式/版式 | `static/web/style.css`（记得推进 `?v=`） |
| 改前端某个视图的渲染 | `static/web/app.js` |
| 改派生口径（场次/部组汇总/学年分组） | `static/web/data/derive.js` |
| 改数据来源或形态判据 | `static/web/data/bridge.js` |
| 改接口载荷 | `ui/payload.py` + `tests/test_frontend_contract.py` |
| 改入社寄语取哪个字段 | `ui/payload.JOIN_MESSAGE_FIELDS`（已在白名单内，不需要改 config） |
| 改「查不到」时的文案 | `static/web/app.js` 的 `NOTICES`（**后端不传文案**） |
| 改补录问卷链接 | `config.SUPPLEMENT_FORM_URL`（当前前端文案里未使用，属待办） |
| 改活动名清洗规则 | `config.clean_activity_name` + `ACTIVITY_NAME_SUFFIXES` |
| 改同行伙伴逻辑 | `feishu/member_query.py` 的 `scan_table_names` / `collect_records` |
| 改学期回退口径（哪几个月算秋/春） | `config.term_from_date` + `tests/test_term_from_date.py` 的分界表 |
| 改导出长图的外观 | `static/web/app.js` 的 `renderCard`（版式只有一份，PNG 是它的快照） |
| 改收录时间范围（起点/终点） | `static/web/data/derive.js` 的 `SCOPE_FROM` / `scopeText` |
| 改缓存时长 | `config.DEFAULT_REGISTRY_TTL` / `DEFAULT_MEMBER_TTL`（或 secrets） |
| 新增可查询字段 | `config.MEMBER_READ_WHITELIST`（记得同步隐私清单与测试） |

---

## 11. 隐私

- 只查询用户本人输入的那一条记录，**不展示任何其他社员的信息**。
- 身份证号、志愿者编号、微信号等敏感字段，在代码层就被排除在请求投影之外 ——  
  既不读取，也不进入内存、页面或导出文件。唯一黑名单来源是 `config.SENSITIVE_FIELDS`，  
  `feishu/client.py` 有两道断言，并有单元测试守着（含对**接口响应**的泄漏断言）。
- 「与 N 位伙伴同行」只输出**人数**，不含任何姓名。为此只投影活动表的**姓名一列**，  
  绝不把别人的感想/正文拉进内存，也**不把姓名集合缓存下来长期驻留**。
- 导出卡片上**只出现姓名**，不含院系、年级、学号。
- 社员档案导出件（`docs/*.xlsx`）含姓名/学号/院系，**已被 `.gitignore` 挡住，绝不入库**。
- `docs/平面设计常用素材/`（约 41 MB）仅供本地参考，不入库。
- 中文字体不再随仓库提交（原本 17MB，只被已删除的服务端海报使用）。前端按名引用  
  华文中宋 / Times New Roman，回退到系统自带的宋体族。

---

## 12. 已知限制与待办

**数据侧（需人工在飞书里做，不是代码问题）**

- 活动记录必须都已建立双向关联，否则那条记录对该社员不可见（见 3.1）。  
  当前覆盖率约：25-26 学年 92%、26-27 学年 96%。补完关联即 100%。
- 25-26 主表里有一批历史记录**没有填学号**。这批人拿真学号来查会落到  
  `sid_missing` 归因 → 引导补录。**系统刻意不做姓名兜底匹配**（那会拿同名误判换覆盖率）。

**代码侧（已知、待决定）**

- **同行伙伴的截断没有在界面上说明**：参与过的活动表超过 30 张时，人数是**下界**  
  （`co_partners_truncated = True`），但新设计里没有放这句话的位置。  
  旧 UI 会写「（仅统计了最近若干场活动）」。要不要在导出卡片或身份栏补一句，需用户拍板。
- `confidence` 恒为 `high`；前端 CSV 已撤掉「置信度」列，但 `MemberQueryResult` 上  
  `low_confidence_count` 等历史遗留字段还没删（牵动测试，属产品决定）。
- `ActivityRegistry.errors` 里的失败只会提示「数据可能不完整」，不会自动重试到底 ——  
  限流重试耗尽后仍有极小概率丢表，但**不会无声无息**。
- 活动名清洗还能更好（如「9月20日无障碍部迎新会反馈」尾部「反馈」未剥净，  
  与「2025星空」类命名风格不一致）。
- `search_records` 的 `limit` 在旧版回退路径被忽略（会全量返回），不影响正确性，只影响速度。
- 导出 PNG 用的是 SVG foreignObject 快照：**只在 Chromium 内核上验证过**（含逐张人眼复核）。  
  Safari / 微信内置浏览器没试过（foreignObject 在非 Chromium 内核上的表现未验证）。
- `?degraded=1` / `?delay=` / `?incomplete=1` 只在**独立形态**有意义（组件形态下这些事实都由后端如实给出）。

**未完成**

- **第一次报的「这次没能读到你的档案」没有复现出来**（2026-10）。排查记录：
  · 冷启动 + 表单提交 + 深链，两条路径都走通；
  · 10 个真实社员（两个库各 5 个）逐一走完整路径，**10/10 成功**，服务端日志无异常、无限流；
  · 现场没有留下日志（当时 ERROR 不写日志），所以**根因未知**。
  已按「瞬时失败」把这类故障做成可自愈 + 可诊断（红线 3.12）：自动重试一次、
  失败不入缓存、并把飞书返回的原文写进日志。**若再次出现，请先按 8.4.1 抓那条 WARNING。**
- **第二次报的「档案找到了却没有活动」机制已经查清**（见红线 3.16）：
  某个库的**主表字段没读到** → 该库的关联列全都不进投影 → 该库 0 场活动、全程不报错。
  用户给出的关键线索是「在另一个库补一条关联后，只显示那一条，原来的全没了」——
  说明另一个库的关联从来没被读到。
  · **本机复现不了**：同样用真实密钥，25-26 的关联列 **125/125** 全部认得，高梓凯正常返回 14 场；
  · 所以触发条件是**他那个环境的注册表构建当时没读到主表字段**（权限或限流），
    而这份残缺注册表被缓存了 24 小时 —— 他为了让 Python 改动生效而重启应用，
    重启正好触发了一次新的构建。
  · 已修：注册表记 `link_blind`、查询侧当成「没读到」、读主表字段失败先重试一次、
    日志与 `verify_live.py` 都会打出来。**恢复办法：修好权限后调 `ui.embed.refresh()`。**
  · **还没做**：`link_blind` 的注册表仍然会按 24 小时缓存 —— 也就是说权限修好之前
    用户会一直看到「没能读全」，需要人工 refresh。要不要让残缺注册表自动短周期重试
    （代价是每个周期多打 170+ 次请求）值得再权衡。
- 线上真实库已跑通并**正式部署**（172 张活动表 / 命中 14–29 条记录 / 无敏感字段泄漏），  
  且已完成一次真人全流程走查。生产地址（Streamlit Community Cloud）：  
  <https://loveheart-documents2-ac7sa9oqzajxx63bazaajg.streamlit.app/>

---

## Agent skills

工程类 skill（`to-issues` / `triage` / `to-prd` / `diagnose` / `tdd` /
`improve-codebase-architecture` 等）的仓库配置。三份细则都在 `docs/agents/` 下。

### Issue tracker

任务与 bug 记在 **GitHub Issues**（`kezizizi/loveheart-documents2`），用 `gh` CLI 操作。
⚠️ 本机 `gh` **尚未登录**，首次使用前先跑 `gh auth login`。见 `docs/agents/issue-tracker.md`。

### Triage labels

五个规范角色用**默认英文标签**（`needs-triage` / `needs-info` / `ready-for-agent` /
`ready-for-human` / `wontfix`），左右两列相同、未改名。见 `docs/agents/triage-labels.md`。

### Domain docs

**单上下文（single-context）**，但领域语言**不放在 `CONTEXT.md`** —— 它就是本文件
第 6 节「领域口径」，架构决策的「为什么」在本文件第 3 节。`docs/adr/` 目前不存在。
见 `docs/agents/domain.md`。

---

## 附：许可

本项目采用 [MIT License](LICENSE)。代码最初为北京大学学生爱心社的社员记录场景而写，采用 MIT 后任何社团都可以直接搬用。
