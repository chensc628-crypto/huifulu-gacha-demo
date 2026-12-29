# 绘符录 · 灵契抽卡模拟器（高清网页部署包）

本包专为**高清试玩网址**与后续**抖音 / 快手**宣传推广及小游戏适配设计：
- `index.html`：轻量主页面（已内置 24 张立绘、月夜庭院背景与莲花卡背，**不含 base64 视频**，手机首屏秒开）。
- `assets/cg/*.mp4`：6 段 **720×1280** 无损重封装终稿视频（已加 `faststart`，支持 HTTP Range 边下边播）。
- 播放布局：全端统一 `object-fit: contain` + 宣纸水墨融合底色 + 顶部安全避让区，杜绝裁切与左上角按钮遮挡书法字。

## 一键上线 HTTPS 试玩网址（二选一）
1. **Cloudflare Pages（推荐，国内访问快、免配置）**：登录 Cloudflare Dashboard → Workers & Pages → Create → Upload assets，直接拖入解压后的整个文件夹（含 `index.html` 与 `assets/`），几秒即可获得永久 `https://*.pages.dev` 网址。
2. **GitHub Pages**：将文件夹内容推送到 GitHub 仓库根目录 → Settings → Pages → Source 选择 `main` 分支 `/ (root)`，保存后获得 `https://<用户名>.github.io/<仓库名>/`。

## 后续抖音 / 快手小游戏适配要点
- 小游戏主包限制较严，6 段 720×1280 MP4（总计约 34 MiB）务必放 CDN/对象存储按需加载，不进主包。
- Web Audio / `<video>` 自动播放在抖音、快手 WebView 内需在首次用户手势（如落笔绘符）后触发，本版本已内置 `轻触开启音效` 回退提示。
