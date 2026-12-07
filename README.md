# Antigravity 订阅检测

一个零依赖、纯静态的单页网络与账号排查工具，用于一键检测当前代理出口地区、IP 分流一致性及 Google / Antigravity / Google Pay / AI Pro 核心服务连通性，快速定位并解决 `not eligible`、`Google One isn't available` 等常见订阅问题。

**在线体验**：https://aicoding101.app/antigravity-check

## 功能特性

- **网络环境自动检测**
  - **代理出口地区识别**：并行请求 5 个独立公共 CORS 地理定位接口（最快健康源优先响应，弱网自动重试），自动识别出口 IP、国家/城市与 ISP，并判断当前地区是否在支持或受限列表中。
  - **IP 分流一致性校验**：自动对比两个不同地理定位数据源返回的国家代码，及时发现代理分流规则混走导致的跨区冲突。
  - **核心服务连通性测速**：并行探测 Google、Antigravity、Google Pay、Google One (AI Pro) 连通状态与延迟，冷启动超时自动重试一次。
- **账号与订阅交互式核对**
  - **账号归属国核对**：直达 Google 国家/地区关联表单，内置英文迁区理由一键复制与参考截图。
  - **美区付款资料与绑卡核对**：针对 `Google One isn't available` 报错给出美区付款资料设置、关闭旧中国区资料与绑卡步骤指引。
  - **本地 TUN 模式核对**：排查客户端登录转圈、浏览器与本地进程出口不一致及登录缓存问题。
- **常见问题快速指引（FAQ）**
  - 已付款升级 Google AI Pro 但客户端仍显示 Free
  - 国内手机号收不到验证短信 / 扫码验证卡死（提供 `g.co/verifyaccount` 快捷入口）
  - 迁区表单提交被拒的排查与重试建议
- **轻量与易用**
  - 纯原生 HTML / CSS / JavaScript，无需构建工具与后端服务
  - 支持浅色 / 深色主题切换并自动记忆偏好
  - 内置参考截图弹窗与缺失回退提示，适配桌面与移动端浏览器

## 目录结构

```text
.
├── index.html               # 完整的单页应用（结构、样式与检测逻辑）
└── assets/                  # 操作指引参考截图
    ├── 00-ip.png            # Google 搜索页底出口位置参考
    ├── 02-reason.png        # 账号归属国迁区表单填写参考
    ├── 03-approved.png      # 迁区审批通过邮件参考
    ├── 04-pay-address.png   # Google Pay 美区付款地址设置参考
    ├── 05-add-card.png      # Google Pay 绑卡页面参考
    └── 07-subscribed.png    # 订阅生效后客户端状态参考
```

## 快速开始

### 本地预览

项目为纯静态页面，无需安装任何依赖。推荐使用本地静态服务器打开（避免部分浏览器 `file://` 协议限制）：

```bash
# Python 3
python3 -m http.server 8080

# 或使用 Node.js
npx serve .
```

启动后在浏览器访问 `http://localhost:8080` 即可。

### 静态部署

可直接将仓库部署至任意静态托管平台，无需配置构建命令，输出目录为仓库根目录 `.`：

- **GitHub Pages**：在仓库 `Settings -> Pages` 中选择 `Deploy from a branch` 并指向 `main` 分支根目录。
- **Cloudflare Pages / Vercel / Netlify**：直接导入仓库，构建命令留空，发布目录设为 `.` 即可上线。

> 如果部署时不包含 `assets/` 目录下的参考截图，页面仍可正常运行，点击「看截图」时会自动显示文字回退提示。

## 检测原理与隐私说明

本项目为纯前端静态页面，**不包含任何后端服务器、统计脚本或数据上报逻辑**。所有检测请求均由用户的浏览器直接发起：

- **出口 IP 与归属地查询（5 源并行容错）**
  - `https://ipwho.is/`
  - `https://get.geojs.io/v1/ip/geo.json`
  - `https://api.ip.sb/geoip`
  - `https://freeipapi.com/api/json`
  - `https://api.country.is/`
- **服务连通性探测（`no-cors` 延迟探测）**
  - `https://www.google.com/generate_204`
  - `https://antigravity.google/favicon.ico`
  - `https://pay.google.com/favicon.ico`
  - `https://one.google.com/favicon.ico`
- **本地存储**
  - 仅使用 `localStorage` 保存主题偏好（键名：`ag_diag_theme`），不存储任何账号或 IP 记录。

## 免责声明

本工具仅作为网络连通性与订阅流程自助排查辅助页面，与 Google 或 Antigravity 官方无任何隶属关系。各地区支持策略与订阅规则请以 Google 官方最新公告为准。

## 开源协议

可按需为本仓库补充开源协议文件（如 MIT License）。
