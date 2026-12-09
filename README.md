# 设计作品集 · Portfolio

一个可以直接部署到 GitHub Pages 的静态作品集站点。深蓝电影感的视觉基调、三幕式自动播放、可筛选案例与完整案例弹窗，全部用原生 HTML / CSS / JavaScript 写成，**没有构建步骤，也没有外部依赖**。

> 当前版本已按简历与 `portfolio.zip` 整理「关于我」「实践经历」和 6 个作品；「核心优势」仍为示例内容，可直接在 `assets/js/content.js` 里替换。

**已整理的内容**

- 关于我：姓名、教育、方向、设计工具、AI 工具、证书与荣誉
- 实践经历：铅变万画美术馆（执行校长）、莽草书社 · 蕴育画绘（社长）
- 作品目录：C端（APP设计）、IP设计（AIGC）、B端设计（ERP）、品牌形象设计（IP设计）、品牌包装设计、其他
- 对应作品：校友闲仓、咪小仓、TaskMind AI、塘根、兰食小筑、其他
- 联系：邮箱、Phone、WeChat、可随时到岗

---

## 快速开始

1. 双击 `index.html` 就能在浏览器里预览。
2. 或者在文件夹内启动一个本地服务：

   ```bash
   # 任选其一
   python -m http.server 8080
   npx serve .
   ```

   然后打开 <http://localhost:8080>。

---

## 目录结构

```
portfolio/
├── index.html              页面骨架（一般不用改）
├── .nojekyll               GitHub Pages 关闭 Jekyll 处理
├── README.md
└── assets/
    ├── css/style.css       全部样式与响应式规则
    ├── js/
    │   ├── content.js      ★ 所有文案、项目、联系方式都在这里
    │   └── app.js          渲染与交互（一般不用改）
    ├── favicon.svg
    └── img/
        ├── avatar.webp     导航头像
        ├── portrait.webp   关于我的人像
        ├── reach.webp      开场「伸手」人物
        ├── seated.webp     开场「坐姿」人物
        ├── desk-1.jpg      工作台横幅
        ├── works/          作品图（封面、细节图、board.webp 长图、其他项目补充图）
        └── video/          「其他」里的 2 个视频与封面图
```

---

## 换成你自己的内容

### 1. 文字与项目：只改一个文件

打开 `assets/js/content.js`，按区块修改：

| 区块 | 作用 |
| --- | --- |
| `meta` | 浏览器标题、SEO 描述、主题色 |
| `identity` | 头像、导航字标、职位、所在地、档期状态 |
| `nav` | 顶部导航 |
| `story` | 开场三幕的标题、正文、按钮与图片 |
| `about` | 关于我：主张、介绍、信息卡、署名 |
| `gallery` | 「一些日常练习」横向画廊 |
| `studio` | 工作台横幅、实践经历与设计项目 |
| `work` | 作品区标题与「全部」按钮文案 |
| `projects` | 作品列表（见下） |
| `strengths` | 核心优势与工作流程 |
| `contact` | 联系标题、邮箱、Phone、WeChat、状态、页脚 |

### 2. 新增或修改作品

在 `projects` 数组里复制一项，改字段即可：

```js
{
  title: '校友闲仓',             // 中文名
  word: 'Alumni Hub',           // 英文名（显示在标题旁）
  type: 'C端（APP设计）',         // 分类，筛选按钮按出现顺序自动生成
  year: '2025–2026',
  role: '产品设计 · 界面系统',
  tone: 'ice',                  // 备用封面色调：ice / mint / violet / cyan / rose / sand
  summary: '一句话介绍。',
  tags: ['小程序', '校园', 'UI/UX'],
  images: [                     // 第一张是卡片大图，其余是可轮播的细节图
    'assets/img/works/alumni/cover.webp',
    'assets/img/works/alumni/01.webp',
    'assets/img/works/alumni/02.webp'
  ],
  board: {                      // 「查看案例」里的项目长图及宽高比
    src: 'assets/img/works/alumni/board.webp',
    w: 1100,
    h: 7808
  }
}
```

- 分类由 `type` 自动汇总，筛选按钮按作品出现顺序生成。
- 没有 `images` 的作品会自动生成 6 张占位封面；现在 6 个作品都已接入真实图片。
- **换成自己的图**：把图片放进 `assets/img/works/<项目>/`，改 `images` 数组；`board` 放整张项目长图，`w` / `h` 写优化后的宽高即可。
- **补充作品图 + 视频**：「其他」项目额外设置了 `more: true`（案例长图下方展示全部 `images`）和 `videos` 数组（`src`、`poster`、`title`）。其他项目不会显示这两块。
- 案例弹窗默认只显示标题、简介和项目长图；「其他」会额外展示 7 张包装作品和 2 个视频。

### 3. 替换图片

直接替换 `assets/img/` 下的同名文件最省事（建议 WebP，宽度 1000–1200px，透明人像保留 PNG/WebP 透明通道）。如果文件名变了，记得同步修改 `content.js` 里的路径。

### 4. 换色

在 `assets/css/style.css` 顶部的 `:root` 里改这几个变量即可整体换肤：

```css
--bg: #070b14;       /* 页面底色 */
--ink: #eef4ff;      /* 主要文字 */
--accent: #9cc2ff;   /* 强调色（按钮、标签、光晕） */
--line: rgba(198, 219, 255, .14); /* 分隔线 */
```

---

## 部署到 GitHub Pages

1. 在 GitHub 新建一个仓库（例如 `portfolio`）。
2. 把本目录下的**所有文件**上传到仓库根目录（`index.html` 必须在根目录）。
3. 进入仓库 **Settings → Pages**：
   - Source 选 **Deploy from a branch**
   - Branch 选 `main`，目录选 `/ (root)`
   - 点击 Save
4. 等 1–2 分钟，访问 `https://你的用户名.github.io/仓库名/`。

如果把仓库命名为 `你的用户名.github.io`，站点会直接发布在 `https://你的用户名.github.io/`。

> `.nojekyll` 已经包含在内，可以避免 GitHub 的 Jekyll 处理对文件名的影响。

---

## 设计与技术说明

- **三幕开场**：封面 → 关于 → 作品。支持点击画面、点左右箭头、键盘 ← →、移动端左右滑动切换；切换时同步 `aria-hidden` / `inert`，读屏不会读到隐藏的幕。
- **作品图**：6 个案例的封面、细节图和项目长图来自 `portfolio.zip`；「其他」另外接入了 7 张包装作品和 2 个视频。图片统一压成 WebP，视频转成 H.264 + AAC。
- **横向画廊**：「一些日常练习」现在使用 16 张横板作品图，上排 8 张、下排 8 张，两排内容不重复；悬停暂停，`prefers-reduced-motion` 下可横向滚动。
- **其他案例**：项目长图下方是「更多作品」图片墙，再往下是「影像」区，两个视频都带播放控制和声音。
- **动效克制**：首页三幕每 8 秒自动切换，人物保持缓慢呼吸/摆动；缩略图条进入视口后才滚动，`prefers-reduced-motion` 下全部停止。
- **鼠标水波**：鼠标移动时用 Canvas 绘制放大的 3 层同心波纹，约 2.6s 缓慢扩散；按下鼠标会触发 4 圈缓慢冲击波、中心亮斑和 8 颗水珠，约 3.2s，幅度更大。触屏和 `prefers-reduced-motion` 下自动关闭。
- **可访问性**：跳转链接、可见焦点、语义化标题、弹窗原生焦点管理、筛选按钮 `aria-pressed`、缩略图的完整标签。
- **无构建、无依赖**：直接打开或放到任意静态托管（GitHub Pages / Netlify / Vercel / 对象存储）都能跑。

## 浏览器支持

面向现代浏览器（Chrome / Edge / Safari 15.4+ / Firefox）。使用了 `dialog`、`inert`、`aspect-ratio`、`svh` 等特性；IE 不支持。

## 素材说明

人物照片来自参考作品集压缩包，作品图、包装图和视频来自你提供的 `portfolio.zip` 与后续上传的 7 张图。所有图片已按网页尺寸压成 WebP；两个视频从约 75MB / 31MB 转成约 6.1MB / 3.6MB 的 MP4（保留声音），原压缩包里的 `portfolio.pdf` 没有嵌入网页。正式上线前请确认你拥有这些素材的使用权。
