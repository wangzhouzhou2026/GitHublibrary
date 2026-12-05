# 像素花园保卫战 · Pixel Garden Defense

一个手机优先的像素风塔防 Demo（植物大战僵尸玩法）。**单个 HTML 文件、零依赖、离线可玩。**

- 玩法：9×5 草坪，点卡片选植物 → 点草坪种下；点阳光收钱；撑过 3 波僵尸。
- 内容：5 种植物（向日葵 / 豌豆射手 / 坚果墙 / 寒冰射手 / 樱桃炸弹）、3 种僵尸（普通 / 路障 / 铁桶）、5 台割草机保命。
- 技术：原生 JS + Canvas，所有像素图由代码逐像素生成，音效由 WebAudio 实时合成，**不含任何外部素材**。

## 直接玩

双击 `dist/index.html`，或拖进浏览器。手机上把这个文件发给自己（微信/QQ/AirDrop）用浏览器打开即可。

## 发给朋友的 3 种方式

### ① 直接发文件（最快，离线可用）
把 `dist/index.html` 发过去，对方用浏览器打开。iPhone 建议用 Safari 打开后「添加到主屏幕」，就是全屏 App 的样子。

### ② 局域网链接（同一 WiFi 下立刻能玩）
本机已起了一个静态服务：

```
http://192.168.0.107:8080/
```

同一 WiFi 下的手机/电脑直接访问。如果打不开，多半是 Windows 防火墙拦了入站 8080 端口。

### ③ 公开链接（推荐，任何地方都能玩，永久免费）
按 [`发布到GitHub.md`](发布到GitHub.md) 走一遍，3 分钟拿到 `https://<用户名>.github.io/pixel-garden/`。
要上传的文件已经准备好，就在 `publish/` 文件夹里（`index.html` + `README.md`），网页拖拽上传即可，不用装 Git。

备选：把 `publish` 里的 `index.html` 拖到 [Netlify Drop](https://app.netlify.com/drop) 也能立刻拿到网址。

## 目录结构

```
src/game.js      游戏全部逻辑（约 1500 行，零依赖）
src/style.css    页面样式
src/index.html   外壳模板
build.mjs        把上面三个合并成 dist/index.html
dist/index.html  最终产物（~50 KB，就是发给朋友的那个文件）
publish/         上传到 GitHub 用的一整套文件（index.html + README.md）
发布到GitHub.md   图文步骤：3 分钟拿到永久网址
test/            无头测试（不需要浏览器）
tools/render.mjs 纯 JS Canvas 光栅器：把游戏画面渲染成 PNG，用于验证视觉效果
tools/overlay.py 给渲染结果叠加中文文字
out/             渲染出来的预览图
```

## 开发

```bash
# 打包
node build.mjs

# 冒烟测试：菜单 → 开局 → 种植 → 冷却 → 铲子 → 跑完整局
node test/headless.mjs

# AI 试玩：验证关卡可通关
node test/aiplay.mjs

# 渲染画面预览（不需要浏览器）
node tools/render.mjs game "?demo=1"
python tools/overlay.py game
```

调试参数：`dist/index.html?demo=1` 会直接进入一个摆好植物的战场。

## 数值（想改难度就改这里）

| 项 | 位置 |
|---|---|
| 初始阳光 / 波次时间 / 僵尸数量 | `src/game.js` 的 `START_SUN` 和 `LEVEL` |
| 植物费用、冷却、血量 | `PLANT_DEF` |
| 僵尸血量、速度、啃食速度 | `ZOMBIE_DEF` |

## 已知限制

- 只有 1 关（3 波），够玩 2 分钟一局；要更多关卡就往 `LEVEL` 里加数据。
- 最佳通关时间存在浏览器 localStorage，换设备不跟着走。
- 音效是实时合成的 8-bit 风格，不是音乐。
