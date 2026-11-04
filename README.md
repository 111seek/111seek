<div align="center">
  <img src="assets/banner.svg" alt="seek-shao — 把 HR 的活，写成能跑的东西" width="100%">
</div>

<br>

**邵** · HR 从业者，也是写工具的人。

白天处理台账、分工表、花名册；晚上把这些活写成能跑的东西。
做这些不是因为好玩，是因为市面上的 HR 软件回答不了一个问题——
**这个数字，是按谁的口径算出来的。**

在北京。周末骑 100 公里，用功率数据管自己，跟管人力指标一个逻辑：
先定口径，再看数。

---

## 现在在做的

| 方向 | 做什么 | 做成什么样 |
|:--|:--|:--|
| **HR 数据工具** | 台账、分工表、花名册 → 能直接拿去开会的东西 | 单文件 HTML，零依赖，微信发过去就能看 |
| **职能 AI 工作台** | HR / 财务 / 法务 / 行政四条线的多租户工作台 | Next.js 16 + SQLite，一台机器一个文件跑起来 |
| **骑行数据** | COROS 训练复盘、公路车滚阻库 | MCP 拿数，纯 Node ESM，零运行时依赖 |

## 选几个仓库看

| 仓库 | 是什么 | 结果 |
|:--|:--|:--|
| **[hr-role-mapping](https://github.com/111seek/hr-role-mapping)** | 部门分工表 → 能直接拿去开会的单文件网页 | 零依赖 80–130 KB · 520px 竖屏不溢出 · 每个数字能回原表指到某一行 |
| **[hr-workbench](https://github.com/111seek/hr-workbench)** | 职能团队的多租户 AI 工作台 | 客户侧与后台两套账号完全不通 · 每条线 12 位专家共 179 个技能 · 无 Docker 无 Redis |
| **[coros-review](https://github.com/111seek/coros-review)** | 高驰训练数据复盘 CLI | 纯 Node ESM 零依赖 · 不含凭据不含上游代码 · daily / activity / week 三条命令 |
| **[bike-data](https://github.com/111seek/bike-data)** | 中文公路车滚阻与车架重量库 | 182 款轮胎 + 49 款车架 · 214 个预渲染页面 · 可搜索筛选并排对比 |
| **[blogger-portfolio](https://github.com/111seek/blogger-portfolio)** | 博主账号数据 → 面试能直接投的作品集 | 图片全 base64 内嵌 · 一个 HTML 发过去就能开 · 核心与平台无关 |

> 两个能直接点开的：**[hr-role-mapping](https://111seek.github.io/hr-role-mapping/)** ｜ **[blogger-portfolio](https://111seek.github.io/blogger-portfolio/)**
>
> 还有一个不严肃的：[dsh-splash](https://github.com/111seek/dsh-splash) —— 给 DeepSeek Harness 写的开机动画，110 KB 单文件，9.2 秒。

## 手里的东西

<p>
  <img src="https://img.shields.io/static/v1?label=&message=TypeScript&color=1b201c&labelColor=0b0d0c&style=flat-square&logo=typescript&logoColor=d6ff64" alt="TypeScript">
  <img src="https://img.shields.io/static/v1?label=&message=Node.js&color=1b201c&labelColor=0b0d0c&style=flat-square&logo=nodedotjs&logoColor=d6ff64" alt="Node.js">
  <img src="https://img.shields.io/static/v1?label=&message=Next.js&color=1b201c&labelColor=0b0d0c&style=flat-square&logo=nextdotjs&logoColor=d6ff64" alt="Next.js">
  <img src="https://img.shields.io/static/v1?label=&message=React&color=1b201c&labelColor=0b0d0c&style=flat-square&logo=react&logoColor=d6ff64" alt="React">
  <img src="https://img.shields.io/static/v1?label=&message=Tailwind&color=1b201c&labelColor=0b0d0c&style=flat-square&logo=tailwindcss&logoColor=d6ff64" alt="Tailwind">
  <img src="https://img.shields.io/static/v1?label=&message=Python&color=1b201c&labelColor=0b0d0c&style=flat-square&logo=python&logoColor=d6ff64" alt="Python">
  <img src="https://img.shields.io/static/v1?label=&message=SQLite&color=1b201c&labelColor=0b0d0c&style=flat-square&logo=sqlite&logoColor=d6ff64" alt="SQLite">
</p>

## 几条规矩

- **口径写死** —— 任何派生数字都注明前提。同一个数在不同口径下，不是同一个数。
- **数字可溯源** —— 报告里每个数都能点开，看到是哪些行、按什么规则算出来的。
- **单文件交付** —— 能双击打开的就不发链接，能发一个文件的就不发一个站。

---

<div align="center">
  <sub>北京 · 周末 100 km · 静息心率 49 · 2027 年目标 FTP 270 W</sub>
  <br><br>
  <sub>有问题直接开 issue，比邮件快。</sub>
</div>
