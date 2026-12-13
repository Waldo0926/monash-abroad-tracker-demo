# Monash Exchange Tracker：公开演示版

[![在线演示](https://img.shields.io/badge/%E5%9C%A8%E7%BA%BF%E6%BC%94%E7%A4%BA-waldo0926.github.io-2563eb?style=for-the-badge)](https://waldo0926.github.io/monash-abroad-tracker-demo/)
[![类型](https://img.shields.io/badge/%E7%B1%BB%E5%9E%8B-%E4%BD%9C%E5%93%81%E9%9B%86%E6%BC%94%E7%A4%BA-7c3aed?style=for-the-badge)](#)
[![数据](https://img.shields.io/badge/%E6%95%B0%E6%8D%AE-%E4%BB%85%E5%90%88%E6%88%90%E6%95%B0%E6%8D%AE-475569?style=for-the-badge)](#隐私边界)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

[English](README.md) · **简体中文**

[公开演示](https://waldo0926.github.io/monash-abroad-tracker-demo/) · [系统架构](ARCHITECTURE.zh-CN.md) · [合成当前数据](./data/current.json) · [合成上一轮基准](./data/comparison.json) · [合成逐日变化](./data/changes.json)

这是 **Monash 学期交换项目追踪系统**的作品集公开演示版。

私有正式系统每日采集交换项目、标准化字段、跟踪字段级变更、冻结往期轮次、生成 Excel 对比报告，并通过带登录鉴权的页面提供查询；本公开仓库使用**100% 虚构合成数据**复刻交互筛选、排序与跨轮次对比前端体验，不公开任何真实数据或爬虫源码。

> **合成数据说明：** 本仓库中的院校、国家/地区、网址、日期、成绩门槛、竞争状态、上一轮数值与预计名额均属虚构，仅用于演示界面与变化检测展示。

![演示页面：左侧筛选，中间是和上一轮的变化汇总，下面是带变化标签和 QS 排名的项目表格。数据全部虚构](docs/demo-desktop-en.png)

## 这个 Demo 展示什么

- **搜索与多维筛选：** 英文 / 简体中文切换、学校与国家搜索、组内 OR / 跨组 AND 筛选、实时动态计数、可移除筛选标签、可点击状态统计卡与表头排序。
- **运行时跨轮次对比：** 浏览器现场比对 `data/current.json` 与 `data/comparison.json`，生成竞争、名额、分数线、开闭与新增标签；支持可折叠 10 格变化汇总、双行排版逐日动态及 [`signin.html`](./signin.html) 到 `/#changes` 的锚点深链。
- **QS 排名与字段校核：** 可排序虚构 QS 列（2027 优先、回落 2026、专业型院校显示最佳学科排名，严格区分“未收录”与低排名），并显示搜索页/详情页不一致告警、最低要求与预计名额。
- **移动端适配与登录预览：** 手机抽屉筛选栏、卡片内联显示前后变化、深浅色与紧凑/宽松行距切换，以及 1:1 复刻正式版的纯静态双语登录预览页 [`signin.html`](./signin.html)（不做账号校验）。

页面明确标示为**静态作品集 Demo**，并非 Monash 实时数据服务。

## 对比功能如何工作

`data/current.json` 与 `data/comparison.json` 分别为合成的本轮与上一轮基准数据；所有变化标签与前后对比值均由浏览器在前端现场计算得出，而非写死在 HTML 中，对比语义与正式系统一致（名额减少、同口径分数线上升视为不利；分数线下降、名额增加或重开视为有利）。

## 技术栈

| 部分 | 用到的技术 |
| --- | --- |
| 爬虫与数据流水线 | Python 3、`requests`、`BeautifulSoup`（`lxml`）、仅在遇到 HTTP 403 拦截时回退 Playwright 无头 Chromium |
| 报告与排名 | `openpyxl` 生成 Excel 对比工作簿与 QS 排名构建 |
| 测试 | `pytest`，基于裁剪 HTML 样本与替身抓取器全离线测试 |
| 定时调度 | 家中常开 Debian 主机上的 systemd 定时器自动抓取并推送更新 |
| 查看页面 | 零框架纯 HTML / CSS / JavaScript，经 GitHub Actions 部署至 GitHub Pages |
| 登录鉴权 | 标准库 Python 小服务签发 HMAC 会话 Cookie，配合 Nginx `auth_request` |

## 私有正式系统的工程要点

私有正式系统自 2026 年 8 月起每日稳定运行，主要工程实践包括：

- **克制抓取与异常熔断：** 动态发现全部约 164 个项目、遵守 `robots.txt` 30 秒间隔、详情页故障沿用旧值、列表失败或数量骤降超 20% 立即中止写入，并同时留存原文与标准化值。
- **纯函数对比与精准 QS 匹配：** 申请季结束后冻结 `baseline` 原始快照与 SHA-256 校验，确保对比表由 `(baseline, current)` 纯函数重新计算；QS 匹配使用人工审核别名表（避免如香港大学误配香港都会大学），有未解院校即中止构建。
- **无人值守防坑与上线门禁：** 通过家庭 Debian 19:00 定时任务加两小时补抓兜底绕开 GitHub 托管机房 403；发布前强制离线校验 schema 与 JSON/CSV 一致性（覆盖 `[skip ci]` 提交）；保证 `--dry-run` 零落盘、超时 30 小时陈旧告警，并解决过 git 冲突标记混入、`set -o pipefail` + `grep -q` SIGPIPE 与 macOS 桌面 TCC 拦截问题。
- **边缘登录设计：** 复用 Web 服务器原有账号哈希（本机回环校验），用绑定账号行指纹的无状态 HMAC Cookie 实现改密/删号即时失效与单 IP 每分钟 6 次限频。完整登录架构见 **[ARCHITECTURE.zh-CN.md](ARCHITECTURE.zh-CN.md#8-私有报告与查看页面)** 与 **[signin.html](./signin.html)**。

## 公开 Demo 与私有正式系统

| 组成部分 | 私有正式系统 | 本公开 Demo |
| --- | --- | --- |
| 抓取与采集 | 自托管 Debian 定时抓取（遵守 `robots.txt`） | 不公开 |
| 数据与轮次对比 | 真实数据、只增变更日志、冻结往期快照与 Excel 报告 | 12 条虚构记录、前端现场对比 |
| 页面与部署 | 带独立登录鉴权的正式生产查看器 | GitHub Pages 公开 Demo + 静态登录预览 |

完整脱敏系统架构见 **[ARCHITECTURE.zh-CN.md](ARCHITECTURE.zh-CN.md)**。

## 隐私边界

本公开仓库严格排除真实 Monash 交换记录、历史变更快照、往期冻结基准、导出报告、凭据及生产爬虫源代码；真实追踪器与生产数据完全隔离在独立的私有仓库与生产环境中。

## 仓库结构

```text
.
├── index.html              # 搜索、多维筛选、变化标签、双语界面
├── signin.html             # 正式版登录页预览（不做认证）
├── ARCHITECTURE.md         # 英文脱敏架构说明
├── ARCHITECTURE.zh-CN.md   # 中文脱敏架构说明
├── CHANGELOG.md            # 演示版更新记录
├── LICENSE                 # MIT 许可证
├── README.md
├── README.zh-CN.md
└── data/
    ├── current.json        # 合成当前数据
    ├── comparison.json     # 合成上一轮基准
    └── changes.json        # 合成逐日变化记录
```

## 本地运行

页面通过 `fetch()` 加载 JSON，请启动本地静态 HTTP 服务再打开浏览器访问：

```bash
python3 -m http.server 8000
```

然后访问 `http://localhost:8000/`。

## 免责声明

这是一个独立个人作品集项目，**不是 Monash University 官方服务**。本 Demo 全部记录均为合成数据，不能用于交换申请规划、资格判断或选校决策。

## 许可证

基于 [MIT License](LICENSE) 开源。
