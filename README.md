<p align="center">
  <img src="assets/icon.png" width="96" alt="极虎工作台">
</p>

<h1 align="center">极虎工作台 · Geehoo Workbench</h1>

<p align="center">
  服务器、数据库、浏览器、定时任务——你能手动做的，都能交给 Claude Code 去做。<br>
  macOS / Windows 桌面应用 · <b>内测期间免费使用</b>
</p>

<p align="center">
  <a href="https://www.geehoowb.com/zh/?from=github"><b>官网</b></a> ·
  <a href="https://www.geehoowb.com/zh/download.html?from=github"><b>下载</b></a> ·
  <a href="https://www.geehoowb.com/zh/changelog.html?from=github">更新日志</a> ·
  <a href="https://www.geehoowb.com/en/?from=github">English</a>
</p>

![问 AI：Claude 在内置浏览器里核对单据并修正](assets/hero-ai.png)

## 它解决什么问题

同时维护很多台服务器、很多个后台系统时，麻烦往往不在技术，而在来回切换：

- 十几个远程窗口切来切去，经常连错客户
- 一堆 IP + 端口的后台网址，每个都要记账号密码；同一台服务器上的前台和后台，登一个顶掉另一个
- 中文 Windows 服务器终端满屏乱码，网络一抖连接就断
- Claude Code 会话散在好几台机器上，昨天聊到一半的找不到了
- 让 AI 登录后台，就得把密码贴给它

极虎工作台把这些放进同一个桌面应用，按项目（客户）归好类，再交给 Claude 去操作：

- **人定目标、划边界、验结果，Claude 跑腿**
- **账号密码由应用代管**，只存在你自己电脑的钥匙串里；Claude 只能请应用「代为登录 / 代为执行」，拿不到明文
- 每个项目可以设成只读或可读写，Claude 的每一步都有记录，随时一键停止

## 六大模块

| 模块 | 能做什么 |
|---|---|
| **主机** | 多标签 SSH 终端，断线自动重连，UTF-8 / GBK 一键切换；SFTP 与 S3（阿里云 OSS / 腾讯云 COS / MinIO）文件管理，断点续传，远程文件双击编辑、保存自动回传；服务器状态实时监控 |
| **Claude 会话管理** | 本机和多台远程服务器（Linux / macOS / Windows）上的 Claude Code 会话集中浏览，点开接着聊；多个账号与 API 下拉切换，额度用完换账号、会话和记忆不断；settings.json 140 多项设置带中文说明可视化编辑；Skill、记忆集中管理 |
| **内置浏览器** | 按项目收纳后台网址，自动填入保存的登录信息；按「IP + 端口」区分登录态，互不顶掉；「问 AI」在网页旁开一个会话，Claude 能读页面、看报错、截图，像真人一样点击和输入 |
| **数据库** | MySQL / PostgreSQL，可经 SSH 隧道连接 |
| **定时任务** | 到点让 Claude 无人值守做事，可配一个离屏浏览器；每次执行留过程、回复和失败截图，可以接着对话 |
| **智能体库** | 按岗位建 AI 专家（周报、PPT、修图……），每个专家有自己的岗位说明、权限和记忆，越用越熟练 |

## 典型用法

- **下班前统一处理**：定时任务让 Claude 依次打开每家客户的问题清单，逐条处理、打开前台复现确认、填回结果
- **问 AI**：后台页面有问题，在旁边说一句，Claude 自己看页面、点按钮、截图确认
- **每天固定的网页活**：比如每天早上自动填日报
- **按客户分项目**：十几家客户的服务器、网址、AI 会话各归各的，不串号

## 下载使用

- 支持 **macOS**（Apple 签名并公证）和 **Windows 10 / 11**
- **内测期间免费使用**，所有功能都开；一个账号可在 3 台电脑上使用
- 需要你自己的 Claude Code（官方订阅或任何 Anthropic 兼容接口）

👉 [前往官网下载](https://www.geehoowb.com/zh/download.html?from=github)

## 反馈

- 邮箱：support@geehoowb.com
- 也可以直接在本仓库提 [Issue](../../issues)

---

本仓库只用于产品介绍和问题反馈，不包含源代码。
© 2026 儋州白马井传创科技工作室 · 琼ICP备2026016626号-2
