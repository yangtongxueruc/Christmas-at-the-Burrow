# 韦斯莱家的圣诞节 · Christmas at the Burrow（平安夜版）

> 在十二月的陋居过圣诞。你是哈利，在平安夜八点前，和韦斯莱一家偷偷为莫丽准备一桌圣诞晚餐。

这是一个**单文件零外部依赖**的 3D WebGL 2 互动网页游戏（内置 Three.js 与 Noto Serif SC / Noto Sans SC 字体子集），解压后即可直接部署到 **GitHub Pages**，无需构建工具、无需后端、无需外网 CDN。

---

## 核心特色与玩法

- **三种视角模式**：支持 `外观 Exterior`、`入内 Interiors` 与 `剖面 Cutaway`，可随时切开陋居外墙查看各层室内陈设。
- **三时段实时光照**：自由切换 `白天 Daylight`、`落日 Sunset`、`夜晚 Night`，伴随动态飘雪、壁炉火光与窗格暖灯。
- **八大室外观景点**：全景、歪屋顶、院前围栏、水塘、福特飞车、车棚、后坡果园、树篱与后坡。
- **陋居魔法互动**：
  - `✉ 埃罗尔送信`、`✦ 飞车归来`、`♨ 飞路火光`、`⌁ 工具归位`
  - **韦斯莱魔法家庭钟**：切换 `平日 / 返家 / 危急` 查看家人状态
  - **壁炉飞路网**：说出「对角巷」触发飞路火光
  - **韦斯莱一家合照**：支持 `正面 / 侧面 / 背面` 多角度查看
- **故事模式与圣诞工坊**：支持平安夜主线筹备、人物支线、自由漫游以及「圣诞工坊」小游戏，并内置环境声与对白开关。
- **桌面端与手机端双适配**：已适配小屏竖屏/横屏布局与刘海屏安全区（`safe-area-inset`）。

---

## 操作方式

| 平台 | 视角操作 | 漫步模式 |
| --- | --- | --- |
| **桌面端** | 鼠标拖动旋转 · 滚轮缩放 | `WASD` 移动 · 拖动转头 · `Esc` 退出 |
| **手机 / 平板** | 单指拖动旋转 · 双指捏合缩放 | 自动显示屏幕方向键 `↑ ← ↓ →` · 拖动转头 |

---

## 部署到 GitHub Pages（3 步上线）

1. **创建仓库并上传文件**
   - 在 GitHub 新建一个公开仓库（例如 `christmas-at-the-burrow`）。
   - 将本压缩包解压后的**全部文件**（`index.html`、`README.md`、`404.html`、`.nojekyll`）上传或推送到仓库根目录（默认 `main` 分支）。
   - 如使用命令行推送：
     ```bash
     git init
     git add .
     git commit -m "Deploy Christmas at the Burrow"
     git branch -M main
     git remote add origin https://github.com/<你的用户名>/<你的仓库名>.git
     git push -u origin main
     ```
2. **开启 GitHub Pages**
   - 进入仓库的 **Settings** → 左侧菜单 **Pages**。
   - 在 **Build and deployment** 下：
     - **Source** 选择 `Deploy from a branch`
     - **Branch** 选择 `main`，目录选择 `/ (root)`，点击 **Save**。
3. **等待 1–2 分钟访问**
   - 页面顶部会出现访问地址：`https://<你的用户名>.github.io/<你的仓库名>/`。

---

## 本地预览

- **方式一（推荐）**：在项目根目录运行本地静态服务器：
  ```bash
  python3 -m http.server 8080
  ```
  然后浏览器访问 `http://localhost:8080`。
- **方式二**：直接用支持 **WebGL 2** 的现代浏览器（Chrome / Edge / Safari / Firefox）双击打开 `index.html`。

---

## 运行环境与性能提示

- 需要浏览器支持 **WebGL 2**（近年的桌面与移动端主流浏览器均原生支持）。
- 手机端如觉得发热或帧率偏低，可在页面右上角「设置」中调低画质档位，或点击「暂停动效」。

---

## 开源组件致谢

- 3D 渲染引擎：[Three.js](https://threejs.org/)（MIT License）
- 中文字体：Noto Serif SC / Noto Sans SC（SIL Open Font License 1.1）
