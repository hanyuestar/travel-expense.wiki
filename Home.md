# 旅行记账 Travel-Expense Wiki

欢迎来到 travel-expense 文档中心。

![工作台](https://cdn.jsdelivr.net/gh/hanyuestar/travel-expense@main/screenshots/01-workbench.png)

*工作台：路线卡片显示「流水 N 笔」徽标与「＋ 记一笔」直达入口，下方为年度统计与分类占比。*

## 本版新增（v1.1.3）
- **行程按天编辑**：景点路线 / 住宿按起止日期**自动生成每天一个输入框**（如「D1 · 10月2日 周五」），长行程不再挤在一个框里。
- **历史数据自动适配**：旧的单框文本打开编辑时**自动按天预填**（支持 `Day1/Day2…`、`第1天`、`9月21日` / `9/21` 等写法），识别不出的内容**原样保留、不丢失**。
- **AI 规划按天回填**：AI 生成的按天行程自动分配进对应日期框。

> 更早版本（v1.1.0）：逐笔消费流水 + AA 分账 + AI 备注增强。

## 快速导航
- [[安卓客户端-APK下载]] —— 手机 APP 安装包与下载地址
- [[功能能力]] — 工作台能做什么
- [[部署指南]] — Docker 自托管 / 预构建镜像 / 手动运行
- [[数据与使用]] — 数据存储位置、日常操作、备份迁移
- 完整部署、环境变量、API 说明见 GitHub 仓库根目录的 `README.md`。

## 安卓客户端
手机 APP 已发布，下载与安装见 [[安卓客户端-APK下载]]。

## 在线演示

[点此体验纯前端 Demo](https://htmlpreview.github.io/?https://github.com/hanyuestar/travel-expense/blob/main/demo/index.html)（无需部署，数据仅临时保存在你的浏览器本地）。

## 一句话定位

管理历年出行路线（景点路线 / 住宿 / 9 类花费：交通·机票·高铁·住宿·餐饮·门票·团费·购物·其他），按年份做统计复盘。

## 镜像来源

- GitHub Container Registry：`ghcr.io/hanyuestar/travel-expense:v1.1.3`（或 `:latest`）
- Docker Hub：`kyson666/travel-expense:v1.1.3`（或 `:latest`）

> 全栈单镜像（Node + 内置前端静态，端口 3000 直出），数据落挂载卷 `app.db`（SQLite）。仓库代码与镜像均通过 GitHub Actions 自动构建（推送 `v*.*.*` tag 即触发双注册表发布）。详见[[部署指南]]。

## 版权与署名

本项目由 **hanyuestar 独立设计并开发**，采用 **MIT License + 附加署名条款**：

- **随便用、随便改、可商用，但请保留我的名字** —— 使用者与 Fork／衍生分支**必须完整保留原作者署名**，不得移除、遮盖、替换或伪造；
- 修改后再分发请注明「基于 hanyuestar/travel-expense 修改」，且不得暗示为原作者官方版本；
- 完整条款见仓库根目录的 `LICENSE`（纯 MIT）与 `LICENSE-ADDITIONAL.md`（附加署名条款 + 第三方组件声明 + 免责声明）。

**合作与联系**：hanyueppy@foxmail.com ｜ 问题反馈：[GitHub Issues](https://github.com/hanyuestar/travel-expense/issues)

> ℹ️ 此前「仅供学习与交流使用」的表述已作废：本项目按 MIT 允许商业使用，唯一硬性要求是保留原作者署名。
