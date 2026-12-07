# 皇冠战棋 3D · Crown Tactics Chess

面向 13 寸平板与手机打造的 **日式 SLG 风格 Three.js 全 3D 国际象棋本地双人面对面对战网页应用（PWA）**。

## 核心特性

- **桌面面对面双人布局**：平板横屏自动进入「左白 vs 右黑」对坐布局，手机竖屏自动切换「下白 vs 上黑」布局，双方棋盘坐标、阵营信息栏、弹窗与战利品区自动正向朝向各自玩家。
- **Three.js 全 3D 建模 × 日式 SLG 战术 UI**：6 大兵种程序化 3D 立体建模（PBR 鎏金/月银与发光晶核）+ 高清 SLG 斜纹蓝格、白色瞄准框红格与流动发光箭矢。
- **吃子飞落战利品区动画**：走子平滑滑行/骑士抛物线飞跃，吃子后被吃棋子化作流光弧线飞落至己方「战利品区」并更新子力差。
- **完整正式对局规则与自动存档**：支持王车易位、吃过路兵、先锋升变、将军/将杀、逼和、三次重复局面和棋、50 步规则和棋、子力不足和棋、双方协商求和、无限悔棋、危险格提示，以及自动本地存档（防刷新或切屏丢棋）。
- **离线全屏 PWA**：内置本地 `vendor/three.min.js` 与 `sw.js` 离线缓存，安装到平板/手机桌面后无网址栏全屏运行，断网也可随时对战。

## 部署到 GitHub Pages（3 步即可在平板游玩）

1. 在 GitHub 新建一个公开仓库（例如 `chess`），将本目录所有文件推送上去：
   ```bash
   git init
   git add .
   git commit -m "Initial Crown Tactics 3D Chess PWA"
   git branch -M main
   git remote add origin https://github.com/<你的用户名>/chess.git
   git push -u origin main
   ```
2. 打开仓库页面 → **Settings** → **Pages** → **Build and deployment** 选择 **Deploy from a branch** → Branch 选 **`main`** / **`/(root)`** → 点击 **Save**。
3. 等待约 1 分钟，在平板或手机浏览器打开 `https://<你的用户名>.github.io/chess/` 即可游玩！

## 平板 / 手机安装成无网址栏全屏 APP

- **iPad / iPhone（Safari）**：打开页面 → 点击顶部/底部的 **分享按钮** → 选择 **「添加到主屏幕」** → 回到桌面点击 **皇冠战棋** 图标，即可以全屏无地址栏 APP 形态离线畅玩。
- **安卓平板 / 手机（Chrome / Edge）**：打开页面 → 点击右上角菜单 **「安装应用 / 添加到主屏幕」**（或直接点页面顶部工具栏出现的 **`📲 安装APP`** 按钮）。
