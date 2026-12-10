<div align="center">

<img src="static/web/assets/club-logo.png" width="128" alt="北京大学学生爱心社">

# 爱心足迹 · 志愿记录查询系统

**面向学生社团的志愿记录自查工具，让每个社员 30 秒内看到自己累积的付出。**

[![GitHub Stars](https://img.shields.io/github/stars/kezizizi/loveheart-documents2?style=flat-square)](https://github.com/kezizizi/loveheart-documents2/stargazers)
[![CI](https://img.shields.io/github/actions/workflow/status/kezizizi/loveheart-documents2/ci.yml?style=flat-square&label=CI)](https://github.com/kezizizi/loveheart-documents2/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=flat-square)](https://www.python.org/)
[![生产依赖](https://img.shields.io/badge/%E7%94%9F%E4%BA%A7%E4%BE%9D%E8%B5%96-2%20%E4%B8%AA-2ea44f?style=flat-square)](requirements.txt)

[快速开始](#30-秒快速开始) · [在线体验](https://loveheart-documents2-ac7sa9oqzajxx63bazaajg.streamlit.app/) · [演示站](https://loveheart-footprint-demo.pages.dev/) · [它怎么工作](#它怎么工作) · [为什么用它](#为什么用它) · [贡献](#贡献)

</div>

---

社团的记录通常长这样：**一场活动一张问卷表，一年下来一百多张**。骨干自己都拼不出某个人参加过什么，社员更看不到自己累积了多少小时。

爱心足迹把这件事翻转过来：社员输入**姓名 + 学号**，拿到跨两个学年库的活动时间轴、部组分布与感想，还能导出一张带二维码的长图发朋友圈。

它已经**正式部署**并在北大爱心社内部使用，完成了真人全流程走查：**181 张活动问卷表、9 个部组、两个学年库**。

> 只想看界面？[演示站](https://loveheart-footprint-demo.pages.dev/)（虚构数据，无需账号，打开即用）；[正式环境](https://loveheart-documents2-ac7sa9oqzajxx63bazaajg.streamlit.app/)需要社员本人的姓名与学号。也可以照下面的演示模式在本地起来。

---

## 它怎么工作

```mermaid
graph LR
    U[社员手机浏览器] --> S[Streamlit 外壳<br/>app.py]
    S --> C[自定义组件 iframe<br/>static/web 原生静态站]
    C -- setComponentValue<br/>name + sid --> P[Python 查数<br/>services/]
    P --> F[飞书多维表格<br/>主表「社员档案」]
    F --> L[link 关联列]
    L --> A[各活动问卷表<br/>一场活动一张]
    P -- render --> C
    C --> E[导出 CSV / 1080 宽长图]
```

三层各管一件事：**Streamlit 只负责读参数和查数**（`app.py` 只有 44 行），**界面是 `static/web/` 里的原生 HTML/CSS/JS**（无框架、无构建、无 npm），**数据来自飞书多维表格**。主表一人一行管「人」，每场活动独立成表管「事」，靠关联列打通成参与矩阵。

---

## 为什么用它

- **加活动表不用改代码。** 系统遍历 Base 的文件夹层级、探测指回主表的关联字段来自动发现活动表，**零硬编码 `table_id`**。社团骨干新开一张问卷，下次查询自动带上。
- **把「查不到」和「不存在」分开。** 5 种失败状态里单列一个错误档——系统故障不会被说成「你没有活动」，社员不会白跑一趟去补问卷。
- **隐私在取数那一刻就生效。** 身份证、志愿者编号、微信号在**请求投影层**被剔除，从不进入进程内存；另有断言与泄漏回归守着。
- **不给你加运维负担。** 生产依赖只有 `streamlit` 和 `requests` 两个；前端零构建，改完直接刷新。

### 和其他做法比

| 方案 | 新增一场活动 | 越权读隐私字段 | 社员拿到什么 | 自托管成本 |
| --- | --- | --- | --- | --- |
| 飞书多维表格原生视图 / 仪表盘 | 手动配一张视图 | 受表权限约束 | 要骨干代查或截图 | 无 |
| 通用问卷平台 | 每场活动单建问卷 | 不涉及 | 看得到报名，看不到累计 | 无 |
| 自建管理后台 | 改代码、发版 | 取决于实现 | 通常面向骨干，不面向社员 | 较高 |
| **爱心足迹** | **自动发现，零改码** | **投影层剔除** | **自己的时间轴 + 可分享长图** | **一条命令起本地** |

飞书原生视图适合骨干内部看，本项目补的是「社员自己看自己」这一层，两者不冲突。

---

## 30 秒快速开始

### Step 1 · 装

```bash
git clone https://github.com/kezizizi/loveheart-documents2.git
cd loveheart-documents2
pip install -r requirements.txt
```

### Step 2 · 跑（演示模式，不需要任何飞书密钥）

```bash
AX_DEMO=1 streamlit run app.py          # macOS / Linux
set AX_DEMO=1 && streamlit run app.py   # Windows cmd
```

浏览器打开 `http://localhost:8501`，用页面上的**演示账号**一键体验。演示数据来自 `tests/fixtures/` 里录制的真实响应形状，不是编的。

### Step 3 · 接你自己的飞书库

<details>
<summary>展开：<code>.streamlit/secrets.toml</code> 需要哪些字段</summary>

```toml
[feishu]
app_id = "cli_xxxxxxxx"
app_secret = "xxxxxxxx"

[base_25_26]              # 段名固定，对应 config.py 的 BASE_LABELS
base_token = "xxxxxxxx"
main_table_id = "tblxxxxxxxx"

[base_26_27]
base_token = "xxxxxxxx"
main_table_id = "tblxxxxxxxx"
```

应用需要飞书自建应用的 `bitable:app` 权限；另强烈建议开通 `base:block:read`——**它是部组标签的唯一来源**，缺了部组会全变「其他」。字段名与主表结构见 [`docs/爱心社社员档案_飞书多维表格结构分析.md`](docs/爱心社社员档案_飞书多维表格结构分析.md)，后台配置的坑（尤其是「添加文档应用」那个入口）见 [`CLAUDE.md` §8.5](CLAUDE.md)。

</details>

<details>
<summary>展开：常用运行参数</summary>

| 用途 | 做法 |
| --- | --- |
| 带参直达（便于分享与截图） | `http://localhost:8501/?name=张三&sid=2300017473` |
| 只建注册表、不查人 | `python scripts/verify_live.py --skip-query` |
| 全量离线测试（不触网、不需密钥） | `python -m pytest` |

</details>

---

## 可复现的数字

下表的数字都能用仓库里的脚本重跑，不是宣传值。跑法：`python scripts/verify_live.py`（需要飞书密钥）与 `python -m pytest`。

| 指标 | 实测值 |
| --- | --- |
| 自动发现的活动问卷表 | 181 张（25-26 学年 125 + 26-27 学年 56） |
| 注册表构建耗时 | 约 15 秒（约 175 次 API 请求，全局缓存 24 小时） |
| 单次社员查询 | 约 5 秒 |
| 离线测试 | 246 项，约 4 秒，**不触网、不需要密钥** |
| 生产依赖 | 2 个 |
| 前端构建步骤 | 0 |

> 活动表数量与部组分布会随社团新增活动而变。以 `scripts/verify_live.py` 的实时输出为准，任何写死的数字都只当参考。

---

## Roadmap

- [x] 跨两个学年库查询，学号归一化
- [x] 活动表自动发现（零硬编码 `table_id`）
- [x] 5 种失败状态与可归因的错误档
- [x] 导出 CSV 与 1080 宽分享长图
- [x] 隐私字段在请求投影层剔除 + 泄漏回归
- [x] 正式部署，并完成一次真人全流程走查
- [x] 学时口径与社团现行的认定标准对齐
- [x] 采用 MIT License
- [ ] 拆分「骨干抽查」视图（当前产品只服务社员自查）

想推这一条，开个 Issue 说一声。

---

## 贡献

改代码前**先读 [`CLAUDE.md`](CLAUDE.md)** —— 它是本仓库唯一的交接文档，831 行里写着 16 条红线（每条都对应一次真实事故）和前端/后端契约。

```bash
git clone https://github.com/kezizizi/loveheart-documents2.git
pip install -r requirements.txt -r requirements-dev.txt
python -m pytest          # 246 项，应全绿
```

- 提交前请确保 `python -m pytest` 全绿，CI 会跑同一套。
- 密钥、真实社员个人信息、`secrets.toml` **一律不要进仓库**，CI 有专门的密钥扫描 job。
- Issue 与 PR 的分流规则见 [`docs/agents/`](docs/agents/)；不确定归哪类就先开 Issue。
- 前端改动看 [`static/前端契约.md`](static/前端契约.md)（载荷契约、5 种失败状态、导出管线的坑）。

本项目由北京大学学生爱心社的数据场景驱动，欢迎其他社团把同一套做法搬走。

---

## License

[MIT](LICENSE) © 2026 高梓凯

你可以自由地把这套做法（数据建模、组件架构、导出管线）搬去自己的社团或项目，保留版权声明即可。同类场景的复用我们乐意讨论——开个 Issue 说一声。

<div align="center"><sub>北京大学学生爱心社 · 爱心足迹</sub></div>
