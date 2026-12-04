<div align="center">
  <img src="assets/shicheng-logo.png" alt="食程 Tasty Route Logo" width="96" height="96" />
  <h1>食程 · Tasty Route</h1>
  <p><strong>攻略进食程，逛吃更顺路</strong></p>
  <p>把刷到的种草美食攻略，一键变成地图上的宝藏餐馆与顺路逛吃路线</p>
  <p>
    <a href="https://tastyroute.ymmd.cn/">官方网站</a> ·
    <a href="https://tastyroute.ymmd.cn/mcp-guide.html">MCP AI 助手接入指南</a> ·
    <a href="#立刻体验食程微信小程序">微信小程序体验</a> ·
    <a href="CHANGELOG.md">版本更新日志</a> ·
    <a href="../../issues">意见与许愿反馈</a>
  </p>
</div>

---

> [!NOTE]
> 本仓库为 **「食程 Tasty Route」** 的公开产品展示、用户指南与版本历程主页，不托管核心闭源源码。欢迎通过 [GitHub Issues](../../issues) 交流体验、许愿城市或反馈问题。

## 为什么做「食程」？

平时刷小红书、抖音、B站，总会顺手收藏一堆探店笔记和美食攻略，但真到周末出行或去一座城市旅游时，往往会遇到三个麻烦：

1. **收藏夹吃灰**：攻略散落在不同 App 里，想吃的时候根本翻不到；
2. **找店费精力**：攻略里一口气提了好几家店，还得切到地图一个个手动搜地址、看距离；
3. **逛吃不顺路**：到了现场才发现几家店跨越大半个城，或者忘了当初收藏时别人推荐的招牌菜。

**「食程」想做的事很简单**：帮你把“看过的攻略”真正变成“吃得到的路线”。

---

## 五步核心体验

### 01 · 导入美食攻略
支持粘贴小红书、抖音、B站图文与视频链接，或直接上传攻略截图，一键开始识别。

<div align="center">
  <img src="assets/step_1_import.jpg" alt="导入美食攻略" width="320" />
</div>

### 02 · 智能提炼好店与招牌菜
自动从长图文或探店视频里挑出藏在里面的宝藏餐馆、必点招牌菜与真实食客口碑，省去反复拉进度条记笔记的时间。

<div align="center">
  <img src="assets/step_2_ai_parse.jpg" alt="智能提炼好店与招牌菜" width="320" />
</div>

### 03 · 好店自动标上地图
精准落点每家餐馆的地理位置与推荐理由，逛街前把心仪小店一键收入「想吃清单」。

<div align="center">
  <img src="assets/step_3_recognize.jpg" alt="好店自动标上地图" width="320" />
</div>

### 04 · 一键串联顺路食程
结合店铺营业时间与空间距离自动排布动线，显示预估路程与耗时，不走回头路、直达下一站。

<div align="center">
  <img src="assets/step_4_route.jpg" alt="一键串联顺路食程" width="320" />
</div>

### 05 · 把逛吃攒进黑金「食程护照」
到店打卡落印，生成专属美食纪念票根，逐步点亮你吃过的每一座城市印章。

<div align="center">
  <img src="assets/step_5_passport.jpg" alt="食程黑金护照" width="320" />
</div>

---

## 更多特色能力

- **宝藏美食库与城市指南**：按城市探索本地美食合集，快速发现值得专程前往的特色风味。
- **今天吃什么 / 多人投票**：纠结选店时支持发起快速决策或好友投票，轻松定下聚餐目的地。
- **主题合集与轨迹分享**：将喜欢的探店路线整理成美食合集，与好友分享真实逛吃轨迹。
- **连接个人 AI 助手（MCP）**：支持 [Model Context Protocol (MCP)](https://tastyroute.ymmd.cn/mcp-guide.html)。在小程序内一键复制个人专属接入指令发给常用 AI 助手，即可让 AI 直接帮你：
  - 查询食程账号与剩余额度
  - 按城市检索你收藏的宝藏店铺与招牌菜
  - 检索地图门店地址与商圈位置
  - 直接发送攻略链接完成解析

---

## 立刻体验「食程」微信小程序

<div align="center">
  <img src="assets/miniprogram-qrcode.png" alt="食程微信小程序码" width="200" />
  <p><strong>微信扫一扫上方小程序码，即刻开启你的顺路食程</strong></p>
</div>

**微信搜索打开方式**：
1. 打开微信，点击顶部 **「搜一搜」** 或在微信首页下拉打开 **小程序搜索框**；
2. 输入关键词 **「食程」**；
3. 点击带有深蓝金底「食」字图标的 **「食程」** 小程序即可进入使用。

---

## 相关入口

- **官方网站**：<https://tastyroute.ymmd.cn/>
- **MCP 接入指南**：<https://tastyroute.ymmd.cn/mcp-guide.html>
- **产品更新日志**：[CHANGELOG.md](CHANGELOG.md)
- **需求建议 / 问题反馈**：[提交 Issue](../../issues/new/choose)

---

## English Overview

**Tasty Route (食程)** is a WeChat Mini Program and AI-powered food trip planner designed to turn scattered social media food recommendations (from Xiaohongshu, Douyin, Bilibili, or screenshots) into actionable, map-pinned dining routes.

- **Extract & Pin**: Turn long food vlogs and posts into structured restaurant lists, signature dishes, and map locations.
- **Route Planning**: Automatically arrange stops based on opening hours and distance so you never backtrack.
- **Foodie Passport**: Collect city stamps and commemorative tickets as you visit each spot.
- **MCP Integration**: Connect your personal AI assistant via the [MCP Guide](https://tastyroute.ymmd.cn/mcp-guide.html) to query saved places, search restaurants, and parse food guides directly in chat.

---

<div align="center">
  <sub>食程 Tasty Route · 攻略进食程，逛吃更顺路</sub>
</div>
