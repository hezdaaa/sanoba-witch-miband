# 魔女的夜宴 · 小米手环移植版

> 📦 [hezdaaa 的 gal 移植合集](https://github.com/hezdaaa/hezdaaa-gal-ports) · [下载 Releases](https://github.com/hezdaaa/hezdaaa-gal-ports/releases) · [通用移植指南](https://github.com/hezdaaa/hezdaaa-gal-ports/blob/main/移植指南.md)
>
> 将枕社《**魔女的夜宴**》（サノバウィッチ）移植到 **小米手环**（快应用，336×480 竖屏）的非官方粉丝项目。

## 📊 数据

| 项目 | 值 |
|---|---|
| 剧本 | 53,342 页 / 107 个分块 |
| 路线 | 5 条主线（宁々 / めぐる / 紬 / 憧子 / 和奏）+ 二周目 restart |
| 播放器 | 重制版：分块按需加载、存读档、流程图、CG/立绘鉴赏、快进快退 |
| 包体 | release 约 20.7 MB |

## ✨ 功能

- 完整剧本 + 选项分支 + 条件路由
- 立绘身体/表情实时拼装（含 zpos 缩放 ×1.2）
- CG / SD / 透明叠层
- 流程图（lct）、后日谈、CG 鉴赏、立绘鉴赏
- 已读标记、多槽位存档、自动播放、快进/快退
- 通关后主页显示「重新开始」（二周目入口，从 16797 开始）
- 页面切换遮罩、30/60 帧设置

## 📁 结构

```
.
├── src/                 # 快应用源码
│   ├── app.ux
│   ├── manifest.json
│   ├── common/          # 剧本分块、char_data、图片资源、nav 等
│   └── pages/           # index / detail / settings / cgs / cgview / lhview / lct / afterstory / about / more
├── package.json
└── .gitignore
```

`sign/`（签名证书）、`build/`、`dist/`、`node_modules/` 不入库。

## 🔨 构建

```bash
npm install
npx aiot build      # 调试包
npx aiot release    # 发布包
```

需要 Node.js 18+ 与 `aiot-toolkit`；签名证书放到 `sign/`。

## 📥 下载

安装包统一发布在合集的 [Releases](https://github.com/hezdaaa/hezdaaa-gal-ports/releases)。

## ⚠️ 免责声明

个人学习/技术研究用途的非官方移植，与原作公司/发行方无关。游戏素材版权归原权利人所有；仓库内图片为手环分辨率/压缩后的测试资源，禁止商业用途、公开传播与再分发获利。请确保已合法购买正版原作。侵权请联系 **[REDACTED]** / **[REDACTED]**，作者会第一时间处理。

## 📄 许可

- **代码**（工具脚本、管线、快应用源码）采用 [MIT License](./LICENSE)。
- **游戏素材**（剧本、立绘、CG、背景、音乐等）版权归原制作公司/发行方，不在 MIT 许可范围内，仅作个人学习/测试用途，禁止商用与再分发获利。
