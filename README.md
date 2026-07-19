# 知聊：AI 对话式 MBTI 小程序

知聊是一款微信小程序原型。它尝试把传统的长问卷测试改成日常场景对话：用户围绕露营、职场、旅行、社交等话题与 AI 聊天，系统从回答中提取性格倾向，生成 MBTI 类型、维度比例、完整报告和分享卡片。

> 本仓库是供评委和合作方查看的脱敏作品集版本，不含真实 appid、云环境 ID、API Key、用户资料或聊天记录。

## 3 分钟快速查看

如果不运行项目，建议按下面顺序阅读：

1. 打开 [`prototype/index.html`](prototype/index.html)，浏览主要页面和交互方向。
2. 查看 [`miniprogram/pages/chat`](miniprogram/pages/chat)，了解场景对话界面与前端逻辑。
3. 查看 [`cloudfunctions/chatAI/index.js`](cloudfunctions/chatAI/index.js) 和 [`cloudfunctions/analyzeMBTI/index.js`](cloudfunctions/analyzeMBTI/index.js)，了解 AI 回复与结果分析如何分工。
4. 阅读 [`CASE_STUDY.md`](CASE_STUDY.md)，了解设计取舍、实现边界和复盘。

## 我们想解决的问题

传统 MBTI 测试常见的问题不是“没有题目”，而是填写过程长、语境抽象、结果页读完即走。这个原型围绕三个环节展开：

- **测试过程**：用熟悉的生活场景降低理解成本，让回答更接近真实选择。
- **分析过程**：由云函数统一调用模型并输出结构化结果，密钥不进入小程序前端。
- **结果体验**：把类型、维度比例、人格印象和成长建议放在同一条阅读链路中，并提供分享卡片。

## 已完成内容

- 引导、测试大厅、AI 对话、问卷、结果、完整报告、历史记录、我的和隐私政策等核心页面。
- `chatAI` 与 `analyzeMBTI` 两个云函数，分别处理场景回复和对话分析。
- 敏感输入拦截、基础频率限制、每日次数限制和内容安全检查。
- 16 型人格数据、200 题结构化题库与 Canvas 分享图生成逻辑。
- 一组用于早期视觉和流程验证的 HTML 原型。

## 技术与设计

- 微信小程序原生开发：WXML / WXSS / JavaScript
- 微信云开发 / Tencent CloudBase
- Node.js 云函数与混元模型调用
- 场景脚本、对话界面、结果信息层级和分享卡片设计

## 目录结构

```text
.
├── miniprogram/              # 小程序页面、数据与工具函数
├── cloudfunctions/           # AI 对话与 MBTI 分析云函数
├── prototype/                # 早期 HTML 交互与视觉原型
├── CASE_STUDY.md             # 项目设计与实现复盘
├── SECURITY.md               # 公开版本的脱敏说明
├── cloudbaserc.json          # 云开发配置示例（占位值）
├── project.config.json       # 小程序工程配置（touristappid）
└── .env.example              # 云函数环境变量名称示例
```

## 本地运行

1. 使用微信开发者工具导入仓库根目录。
2. 将 `project.config.json` 中的 `appid` 换成自己的小程序 appid；仅查看界面时可保留 `touristappid`。
3. 将 `cloudbaserc.json` 和 `miniprogram/app.js` 中的 `your-cloudbase-env-id` 换成自己的 CloudBase 环境 ID。
4. 在云函数运行环境中配置 `HUNYUAN_ENV_ID` 和 `HUNYUAN_API_KEY`。
5. 分别为两个云函数安装依赖，再通过微信开发者工具上传部署。

静态原型不依赖微信开发者工具，可直接打开 `prototype/index.html`；其中的在线样式资源需要联网加载。

## 当前边界

这是一个已完成核心流程的产品原型，不是线上运营版本。正式发布前仍需补充真实用户测试、模型输出稳定性评估、数据库权限配置和更完整的隐私合规审核。
