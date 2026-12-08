# AURORA NOËL · 今夜，星光有了形状

一棵用原生 Canvas 2D 与 JavaScript「种」出来的星光圣诞树。深空、雾状极光、冻结湖面与 13,800 颗银蓝粒子全部程序化绘制，没有外部图片、视频、图标库或音频文件。树体带 14 层错落枝层、外缘星尖、银色主螺旋与金色对旋光带，以及 16 颗挂饰（含三颗星形小灯）、暖金星灯、冰晶垂坠和缓慢上浮的树内星尘。树本身也是一件可触摸的乐器：靠近会有光场回应，轻触会落下星尘与独特的祝福，左右拖动可以亲手转动整棵星光。每次许愿，都会打开一封精致的「星光回信」弹窗。

- **在线体验**：<https://emotional-ol.github.io/aurora-noel/>
- **源码仓库**：<https://github.com/Emotional-OL/aurora-noel>
- **页面文件**：只有 `index.html`（字体已内嵌，单文件、可离线）

## 本地打开

直接双击 `index.html` 即可。若要完整使用剪贴板与 Web Share，建议通过本地服务器打开：

```bash
# 在项目文件夹中
python -m http.server 8000
# 打开 http://localhost:8000
```

无需 npm、无需构建、无需联网。`file://` 协议下个别浏览器会限制剪贴板，这是浏览器安全策略，不是页面依赖网络。

## 怎么和树互动

- **靠近树身**：粒子会朝光标聚光，浮起一小片星尘；移开后光场慢慢散去。
- **轻触 / 点击树身**：在触碰的位置爆开星尘，并向整棵树扩散一圈光；片刻后弹出「星光回信」，收下一条祝福。
- **左右拖动树身**：手指或鼠标拖动会直接转动树体，松手后带惯性缓缓停下。
- **树顶星 / 「许个愿」**：同样可以许愿，星尘从树顶绽放，并打开同一扇回信弹窗。
- 每次许愿会从 18 条祝福中抽取一条；一副牌抽完前不会重复，重新洗牌时也会避开上一条。每封回信都有独立标题、祝词和愿望序号；按 `Esc`、点右上角或点「收下这份祝福」都会收起弹窗并把焦点还给触发按钮。

开场的星火、光环与极光会先醒来，一颗坠星斜着划入树顶；随后由一颗沿螺旋下行的光点「写」出整棵树。缓慢收束的镜头、从夜空划过的三颗流星、围绕「书写光点」旋转的小星群、金色星灯逐层亮起，以及树顶收束时的放射光丝会让整个开场更像一段短片。粒子沿枝层旋涡聚拢，挂饰依次点亮；树完成的瞬间会炸开一小圈金白星火，并从树顶升起一束逐渐隐入夜空的光柱，随后光波从树根升向树顶，收束为月光般的断环。桌面约 3.4s 完成场景，文案与按钮在约 4s 内落定；帧率较慢的设备会保持同样的节奏关系，只是略微放慢。

## 修改文案与名字

所有界面文案都集中在 `index.html` 中，直接搜索下列原文即可修改：

| 想修改的内容 | 搜索原文 |
| --- | --- |
| 左上品牌名 / 年份 | `Aurora Noël`、`MMXXVI` |
| 小标题 | `A TREE, WRITTEN IN LIGHT` |
| 中文主标题 | `今夜，`、`星光有了形状` |
| 副文案 | `我用一行行代码` |
| 按钮文字 | `写一张祝福卡`、`许个愿` |
| 底部签名 / 文案 | `Merry Christmas`、`MAY YOUR DAYS BE MERRY & BRIGHT` |
| 页面标题与 SEO | `<title>`、`name="description"`、`property="og:title"` |
| 贺卡默认祝福 | `DEFAULT_CARD_MESSAGE` |
| 「许个愿」祝福牌堆 | `const BLESSINGS = [` |
| 许愿回信弹窗 | `id="wishDialog"`、`function openWishDialog` |
| 弹窗打开前的星尘停顿 | `function queueWishDialog` |
| 贺卡弹窗标题与字段 | `写一张祝福卡`、`TO · 收件人`、`FROM · 署名` |
| 开场时间轴 | `const INTRO = {` |
| 树体互动 | `function onTreePointerDown`、`function onTreePointerMove`、`function endTreeDrag` |
| 入场星火 / 收束光环 | `primeIntroBurst`、`function drawIntroMagic` |
| 暖金星灯 / 冰晶垂坠 | `function buildDecorations`、`function drawFairyLights`、`function drawCrystalDrops` |
| 粒子数量 / 性能降级 | `function particleTarget`、`function chooseDpr`、`function degradeQuality` |
| 配色 | `<style>` 顶部的 `:root` 变量（`--gold`、`--muted` 等） |

发送者名字不需要写死在代码里：直接在「写一张祝福卡」里填写，或在分享链接中使用 `from` 参数。页面左上角的品牌名是独立的，可以和发送者名字不同。

> 字体以 base64 woff2 内嵌，体积较大的一行是字体数据，通常无需改动。中文正文在缺少内嵌字形的生僻字上会自动回退到宋体/衬线字体。

## 个性化分享链接

贺卡弹窗里的「链接」会自动生成并复制这样的地址：

```
https://你的域名/?to=晚星&from=阿澈&msg=愿你的每一个愿望，都被星光温柔接住。
```

手动拼链接时请使用 URL 编码。收礼人打开后，页面会显示 `TO / FROM`，并用 `msg` 替换默认副文案；贺卡表单也会自动带入这些内容。最多 24 个字符的名字、72 个字符的祝福。

## 部署

### GitHub Pages（当前部署方式）

仓库已包含 `.nojekyll`，根目录的 `index.html` 即为站点入口。

手动部署：

1. 将 `index.html`、`README.md`、`.nojekyll` 与两个字体授权文件推到仓库 `main` 分支；
2. 进入 GitHub 仓库 → **Settings → Pages**；
3. Source 选择 **Deploy from a branch**，Branch 选择 `main`，目录选择 `/ (root)`；
4. 等待 Pages 构建完成，访问 `https://<用户名>.github.io/<仓库名>/`。

### Netlify

- 打开 <https://app.netlify.com/drop>，直接拖入整个项目文件夹；或
- New site from Git → 选择仓库 → Build command 留空，Publish directory 填 `.`。

### Vercel

- New Project → 导入仓库；
- Framework Preset 选 **Other**；
- Build Command 留空，Output Directory 填 `.`；
- 点击 Deploy。

### 自定义域名

把域名按平台说明解析到 Pages / Netlify / Vercel 后，页面无需改动。剪贴板与 Web Share 需要使用 HTTPS，以上平台默认提供 HTTPS。

## 实现说明

- **渲染**：Canvas 2D，桌面约 13,800 颗树体粒子，手机约 6,200 颗；粒子按 14 层枝层与外缘枝尖分布，背景极光、远山、湖面缓存到低频离屏 Canvas，逐帧只合成和绘制动态层。树体另有桌面 84 / 手机 58 盏暖金星灯、10 / 7 滴冰晶垂坠、14 / 9 个枝尖星芒与 20 / 12 颗树内漂浮星尘。
- **性能与手机优化**：`requestAnimationFrame` + `deltaTime`（单帧上限 0.05s）；手机端单独使用更低的粒子预算与 1.6 倍 DPR 上限，装饰数量也单独降档；低帧率时自动降低粒子密度；天空用低频缓存 + 一层 60fps 的极光微光叠加，让极光呼吸保持连续。尊重 `prefers-reduced-motion`，提供静态版本。
- **交互**：点击树顶星或「许个愿」触发星尘爆发 / 光环 / 树体增亮与祝福；树身支持悬停光场、点击位置星尘、拖拽旋转与惯性；祝福采用洗牌牌堆，不让祝福连着重复。许愿结果使用原生 `dialog` 呈现为星光回信，支持焦点管理、`Esc` 关闭与背景点击关闭；音频提示仍使用不打扰画面的轻量 toast。鼠标视差与树体偏转仅在桌面端启用，移动端保持稳定。
- **动效**：粒子按高度依次入场，并带旋涡汇聚与回落；金色对旋光带与银色主螺旋交织，暖金星灯和枝尖星芒错峰呼吸；挂饰点亮时有短暂光晕。开场包含坠星、星火四散、断环冲击波、三颗流星、光点描树、星群环绕、尘埃浮游、结束星爆与树顶星冠光柱，整体镜头以缓动从 1.045 倍缓慢归位；所有缓动都用 `dt` 推进，不依赖固定帧率，标题的金色文字也有缓慢流光。
- **贺卡**：实时 Canvas 预览固定为 1080 × 1440；支持保存 PNG / JPG、复制链接、Web Share API（文件或链接），不支持时回退到复制或下载分享文本。
- **环境音**：默认关闭。仅在用户点击「环境音」后用 Web Audio API 实时合成 C 大调五声音阶钟琴、风声 Pad 与混响；没有音频文件，不自动播放；页面切到后台时暂停。
- **隐私**：不向服务器上传任何内容。名字、祝福仅在浏览器中处理，并写入分享链接的 query 参数。
- **无外部依赖**：没有 Three.js、GSAP、外部图片、图标库、音乐文件；所有星空、极光、粒子、雪花、星光与贺卡均由代码绘制。

## 浏览器支持

最新版 Chrome、Edge、Safari、Firefox。Web Share、剪贴板、`dialog`、`svh` 等能力均为渐进增强；不支持时会使用安全回退，不会出现 `alert` 或浏览器默认弹窗。

## 字体授权

页面内嵌了两款开源字体，均使用 **SIL Open Font License 1.1**：

- [Great Vibes](https://fonts.google.com/specimen/Great+Vibes) — 用于 `Merry Christmas` 手写签名；
- Noto Serif SC 的 323 字子集 — 用于中文展示字体（其余字符回退到系统宋体/衬线）。
- 原始授权文件：`OFL-GreatVibes.txt`、`OFL-NotoSerifSC.txt`。