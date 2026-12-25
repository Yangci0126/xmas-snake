<h1 align="center">🎄 雪球麋鹿 · 圣诞贪吃蛇</h1>

<p align="center"><strong>麋鹿骑着圣诞老人，尾巴是一棵圣诞树。</strong></p>

<p align="center">一款打开浏览器就能玩的像素风圣诞贪吃蛇。<br>单文件、零依赖、离线可玩，电脑和手机都支持。</p>

<p align="center"><a href="https://yangci0126.github.io/xmas-snake/"><strong>🎮 在线试玩：https://yangci0126.github.io/xmas-snake/</strong></a></p>

<p align="center">
  <img src="preview.png" alt="雪球麋鹿 · 桌面端游戏截图" width="820">
</p>

<p align="center">
  <img src="preview-mobile.png" alt="雪球麋鹿 · 手机端游戏截图" width="280">
</p>

---

## 玩法

- 你操控的是「蛇头」：一只**麋鹿骑在圣诞老人背上**；中间是一节节**雪球**；最末尾是一棵**圣诞树**。
- 在雪地里吃食物，把雪球拖得越长越好。
- **圆饼干**（常规食物）：每吃一块，身体长出 **1 节雪球**，得 **1 分**。
- **礼物盒**（奖励食物）：每吃一个，身体长出 **3 节雪球**，得 **3 分**。
- **每吃够 10 块饼干，就会出现 1 个礼物盒**。礼物盒会一直留在雪地上，直到被你吃掉；如果没吃，下一次凑够 10 块时还会再出现一个。
- **得分 = 长出来的雪球节数**（开局自带的 3 个雪球和 1 棵圣诞树不计分）。
- 撞到边框或自己的身体，游戏结束。
- 吃得越多，麋鹿跑得越快（每步间隔从 180ms 逐渐缩短到 100ms）。
- 最高分会保存在你的浏览器里（`localStorage`）。

| 食物 | 长什么样 | 吃到以后 |
| --- | --- | --- |
| 常规食物 | 圆形巧克力饼干 | 长 1 节雪球，+1 分 |
| 奖励食物 | 红色礼物盒 | 长 3 节雪球，+3 分；每吃够 10 块饼干出现 1 个 |

## 操作

| 设备 | 操作 |
| --- | --- |
| 电脑 | `↑` `↓` `←` `→` 或 `W` `A` `S` `D` 转向；`空格` / `P` 暂停或继续；`M` 静音；`Enter` 开始 / 再来一局 |
| 手机 | 在雪地上**滑动**转向（可以连续滑动）；也可以点下方的像素方向键；顶部有 暂停 / 声音 / 分享 |

- 点击「开始游戏」后，麋鹿会先乖乖等你：**第一次按方向键、滑动雪地或点方向键之后才会出发**，之后自动前进。这样刚点完开始不会手忙脚乱。
- 转向输入会缓冲两下，所以快节奏的「上→左」也能及时响应；不能 180° 掉头。
- 切到别的标签页或把浏览器切到后台时会自动暂停。
- 支持键盘操作和按钮聚焦；若系统开启了「减少动态效果」，飘雪、屏幕震动和闪烁会减少。

## 分享

- 顶部 **分享**：手机上会调起系统分享面板；电脑上会把「文案 + 链接」复制到剪贴板。
- 结算页 **分享成绩**：生成的链接带有 `?challenge=你的分数`。朋友打开时会在开始界面看到挑战提示：
  「有朋友拿到了 xx 节雪球，来挑战 TA 吧！」；超过朋友的分数后还会显示挑战成功。
- 最高分只存在各自设备上，不会上传到任何服务器；这个游戏没有后端。
- 注意：直接用 `file://` 本地预览时，浏览器不允许生成可用的分享链接，按钮会提示你先部署到网上。

## 本地运行

**方法一：双击 `index.html`。** 所有 CSS、JavaScript、像素精灵和字体都内嵌在这一个文件里，完全离线可玩。

**方法二：起一个本地静态服务器**（可选）：

```bash
npx serve .
# 或
python -m http.server 8000
```

然后打开命令提示的地址即可。

## 部署到 GitHub Pages

这个仓库本身已经通过 GitHub Actions 部署在 <https://yangci0126.github.io/xmas-snake/>。
如果想把游戏发布到自己的仓库，仓库里已经准备好了 Pages 部署配置，两种方式任选一种。

### 方式 A：GitHub Actions（推荐，已带 workflow）

1. 在 GitHub 新建一个公开仓库，例如 `xmas-snake`。
2. 把本目录里的文件推到 `main` 分支（见下方命令）。
3. 打开仓库 **Settings → Pages → Build and deployment → Source**，选择 **GitHub Actions**。
4. 之后每次推送到 `main`，`.github/workflows/pages.yml` 都会自动构建并发布。
   首次推送时若还没开 Pages，workflow 可能失败；按第 3 步设置好后，到 **Actions → Deploy to GitHub Pages → Re-run jobs** 重跑即可。
5. 发布地址：`https://<你的用户名>.github.io/<仓库名>/`
   （如果仓库名正好是 `<你的用户名>.github.io`，地址就是 `https://<你的用户名>.github.io/`。）

```bash
git init -b main
git add .
git commit -m "feat: 雪球麋鹿 · 圣诞贪吃蛇"
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```

### 方式 B：从分支直接发布（不用 Actions）

**Settings → Pages → Build and deployment → Source** 选 **Deploy from a branch**，
再选 `main` / `(root)` 并保存。一两分钟后即可访问上面的地址。

> 无论哪种方式，`index.html` 都必须在仓库根目录（当前结构就是这样）。
> 部署完成后，也可以把 `index.html` 里的 `og:image` 改成
> `https://<用户名>.github.io/<仓库名>/preview.png` 的绝对地址，社交平台抓取预览图会更稳。

## 功能与技术细节

- **画面**：480×480 的 `<canvas>`，16×16 格，像素画用字符画（30×30 / 40×40 map）内嵌在页面里，由 Canvas 逐像素绘制；`image-rendering: pixelated` 保持像素感。
- **蛇头**：40×40 的「麋鹿骑圣诞老人」像素画，四个方向会自动旋转，并故意比雪球格子大一圈，让它更醒目。
- **声音**：全部由 Web Audio 实时合成——一段可循环的《Jingle Bells》芯片音乐，以及吃饼干、吃礼物、礼物出现、游戏结束等音效，没有任何音频文件。音频只会在用户第一次点击「开始游戏」之后启动。
- **字体**：内嵌了 [Fusion Pixel Font](https://github.com/TakWolf/fusion-pixel-font)（12px 比例版简体子集，SIL OFL 1.1）的 woff2 子集，仅包含页面用到的字符，约 10 KB。许可证见 [assets/FONT-LICENSE.txt](assets/FONT-LICENSE.txt)。
- **响应式**：桌面端是「游戏 + 说明」两栏；窗口窄于 860px 时变为单栏；触屏设备会显示像素方向键。画布随宽度等比缩放，在 390px 宽的手机上也没有横向滚动。
- **可访问性**：语义化的按钮与 `aria-label`、`aria-live` 分数、进度条、键盘可操作、可见的聚焦样式、`prefers-reduced-motion` 支持。
- **无后端**：最高分、声音开关存在浏览器本地；没有统计、没有 Cookie、没有外部请求。
- **测试钩子**：URL 加上 `?debug=1` 会暴露 `window.__XMAS_DEBUG__`（仅用于自动化测试；不带这个参数时不存在），正常游玩完全不受影响。

## 文件结构

```
xmas-snake/
├─ index.html                     ← 成品：单文件游戏，可直接双击，也可直接部署
├─ preview.png                    ← 桌面游戏截图 / 社交分享预览图
├─ preview-mobile.png             ← 手机端游戏截图
├─ assets/
│  └─ FONT-LICENSE.txt            ← Fusion Pixel Font 的 OFL 1.1 许可证
├─ .nojekyll                      ← 告诉 GitHub Pages 不要走 Jekyll 构建
├─ .github/
│  └─ workflows/pages.yml         ← GitHub Pages 自动部署 workflow
├─ LICENSE                        ← MIT（代码）
└─ README.md
```

## 许可

- 游戏代码：**MIT**，见 [LICENSE](LICENSE)。
- 内嵌字体：**SIL Open Font License 1.1**，版权归 Fusion Pixel Font 作者 TakWolf 所有，见 [assets/FONT-LICENSE.txt](assets/FONT-LICENSE.txt)。
- 像素精灵、游戏文案、页面设计为本项目原创。

---

把雪球拖长一点，把快乐也拖长一点。🎄
