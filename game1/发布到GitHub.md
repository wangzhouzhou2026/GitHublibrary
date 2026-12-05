# 发布到 GitHub，拿到一个永久链接

目标：拿到 `https://<你的用户名>.github.io/pixel-garden/` 这样一个网址，**永久免费、谁都能打开**。

全程在浏览器里点，**不用装 Git，也不用命令行**。大约 3 分钟。

---

## 第 0 步：准备

要上传的只有两个文件，都在 `D:\Aiproject\publish\` 里：

- `index.html` ← 游戏本体（必须叫这个名字）
- `README.md` ← 仓库首页说明（可选，但好看）

> ⚠️ 上传时不要带文件夹，直接把这两个文件拖进去，让它们待在仓库**根目录**。

---

## 第 1 步：注册 GitHub（已有账号跳到第 2 步）

打开 <https://github.com/signup>

- 填邮箱 → 密码 → 用户名（**用户名会出现在你的网址里**，想好再填，比如 `xiaoming`）
- 收邮件验证码，完成

---

## 第 2 步：新建仓库

打开 <https://github.com/new>

| 字段 | 填什么 |
|---|---|
| Repository name | `pixel-garden` |
| Description | 随便，可留空 |
| 可见性 | 选 **Public**（必须公开，私有仓库开 Pages 要付费） |
| Add a README file | **不要勾** |
| .gitignore / license | 都选 None |

点绿色 **Create repository**。

---

## 第 3 步：上传文件

在新仓库页面，找到那行灰字 *"…or upload an existing file"*，点它。
（或者点右上 **Add file** → **Upload files**）

1. 打开资源管理器，进到 `D:\Aiproject\publish\`
2. 把 `index.html` 和 `README.md` 两个文件**一起选中，拖到浏览器页面的虚线框里**
3. 等它们出现在列表里
4. 页面下面 **Commit changes** 区域保持默认，点绿色 **Commit changes** 按钮

上传完成后，仓库首页应该能看到 `index.html`。

---

## 第 4 步：开启 GitHub Pages

1. 仓库页顶部点 **Settings**（齿轮）
2. 左侧栏点 **Pages**
3. **Build and deployment** → **Source** 下拉选 **Deploy from a branch**
4. **Branch**：左边选 `main`，右边选 `/ (root)`，点 **Save**
5. 等 30 秒 ~ 2 分钟，刷新这个页面
6. 顶部会出现一条绿色提示：**Your site is live at `https://你的用户名.github.io/pixel-garden/`**

这就是你的永久链接。点进去，手机上也能开。

---

## 第 5 步：验一下

- 手机浏览器打开那个网址
- 能玩 → 成功
- 想在手机主屏放个图标：Safari 打开后点「分享 → 添加到主屏幕」；安卓 Chrome 点「⋮ → 添加到主屏幕」

> 注意：第一次打开可能白屏几秒，那是 CDN 缓存还没生效，等 1~2 分钟再刷新。

---

## 以后怎么更新游戏

1. 我改好新版本后，会重新生成 `dist/index.html`，并同步到 `publish/index.html`
2. 你打开 GitHub 仓库页 → **Add file** → **Upload files**
3. 把新的 `index.html` 拖进去 → **Commit changes**
4. 等 1 分钟，链接内容自动更新（网址不变）

---

## 常见问题

**打开是 404**
- 文件名是不是 `index.html`（不是 `index.htm`、不是 `Index.html`）
- 文件是不是在仓库根目录，而不是某个子文件夹里
- Pages 的 Branch 是不是选了 `main` + `/ (root)`
- 刚开启 Pages 时要等 1~2 分钟

**404 且提示 "There isn't a GitHub Pages site here"**
- Settings → Pages 里没点 Save，或 Branch 选错了

**仓库是 Private**
- Private 仓库的 Pages 需要 GitHub Pro，改成 Public 即可

**国内访问 github.io 很慢或打不开**
- 这是常见情况，不是游戏的问题
- 解决办法：同一个 `index.html` 再传一份到 [Cloudflare Pages](https://pages.cloudflare.com/)（免费，国内通常更稳），或者买个域名绑上去

---

## 备选：用 Git 命令行发布（可选）

以后如果装了 Git，可以这样一条龙：

```bash
cd D:\Aiproject\publish
git init
git add .
git commit -m "pixel garden defense"
git branch -M main
git remote add origin https://github.com/你的用户名/pixel-garden.git
git push -u origin main
```

之后每次更新：

```bash
cd D:\Aiproject\publish
git add .
git commit -m "update"
git push
```

（Pages 已开启过就不用再设置，推送即生效。）

---

## 关于"做成小程序"

微信小游戏是另一套东西，和网页版不通用：

| | 网页版（现在这个） | 微信小游戏 |
|---|---|---|
| 发布门槛 | 有 GitHub 账号即可 | 需要小游戏 AppID、微信开发者工具、**审核** |
| 周期 | 3 分钟 | 几天到几周 |
| 代码改动 | 无 | 要改成 `game.js` + `game.json` + 分包结构，约 1 小时 |
| 资质 | 无 | 游戏类目需要资质；含付费需要版号 |

**建议**：先用 GitHub Pages 把链接跑起来，二维码直接发微信里就能玩，效果和小程序差不多。真要做小游戏，我可以把代码适配成微信工程，但最后的上传和审核必须你本人操作（需要你的账号）。
