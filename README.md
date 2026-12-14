# 林泽衡 · Zeheng Lin

全栈开发，2027 届，在广州。主要用 Vue 3 和 Spring Boot，把大模型能力接进能用的产品里——两个项目都接了 LLM，一个做语音对话，一个做面试助手。

手上两个能跑起来的完整项目：一个是 Windows 桌面端 AI 应用，一个是前后端分离的求职管理系统。

## 鲸小深 · Windows 桌面桌宠

[仓库](https://github.com/Hank-zion/whale-girl-desktop-pet) · [下载 exe](https://github.com/Hank-zion/whale-girl-desktop-pet/releases/latest)

Electron 透明窗口 + DeepSeek 对话 + 语音。会聊天、会记事，也能听「打开微信」这类指令去操作本机。

- 语音按句流式合成，播一句的同时预合成下一句；关掉了自动打断，因为扬声器回声会把句子提前切断
- 40 个单元测试，GitHub Actions 每次推送构建 Windows 产物
- 已发 4 个版本，都是可直接运行的 exe，不用装环境
- 只支持 Windows，未做代码签名，其余限制写在仓库 README 里

## OfferFlow · 求职进度管理

[仓库](https://github.com/Hank-zion/OfferFlow) · [架构说明](https://github.com/Hank-zion/OfferFlow/blob/main/docs/ARCHITECTURE.md)

Vue 3 + TypeScript / Spring Boot 3.3。管投递、跟进提醒、面试复盘和 Offer 转化统计。

- 内置 H2 文件数据库，双击一个 cmd 就能跑，不需要装 MySQL
- 后端 36 个测试、前端 13 个，CI 分别跑测试、前端构建和 Docker 镜像
- AI 面试助手在没有 API Key 时降级到本地规则，不会整个功能挂掉

另有一个毕业设计：Vue + Spring Boot + MyBatis-Plus 的项目进度管理系统，7 张业务表，仓库未公开。

## 联系

项目有问题直接开 issue。其他事情：`hankzion096@gmail.com`
