# Matervia · 咖啡来信 —— GitHub Pages 直传版

这个文件夹就是可以直接放进 GitHub 的**完整源代码**。核心只有 **`index.html` 一个文件**：

- 样式（CSS）、脚本（JS）、咖啡图标、奶香流水与咖啡河岸场景、飘落咖啡泡泡画布全部内嵌；
- 预览里用到的字体也以 WOFF2 子集形式内嵌在 HTML 里（微软雅黑 UI 常规/粗体、华文楷体，以及 `↵`、`✓` 两个符号字形）；
- **不引用任何外部文件**，不发任何网络请求，不依赖系统字体、CDN、服务器或工作目录结构。

因此在 GitHub Pages、任意静态托管、本地双击 `file://` 打开，看到的页面都和预览一致；换电脑、换手机也不会再因为缺少楷体/雅黑字体而变样。窄屏下仍然沿用原预览的同一套自适应布局。

---

## 一、上传到 GitHub Pages（网页端，最省事）

1. 在 GitHub 新建一个仓库（例如 `coffee-letter`），或打开已有的仓库。
2. 进入仓库首页，点 **Add file → Upload files**。
3. 把本文件夹里的 **`index.html`**（建议连同 **`.nojekyll`**）拖进上传区域，等它上传完，点绿色 **Commit changes**。
   - 注意：**`index.html` 要放在仓库根目录**，不要多套一层 `coffee-letter-github/` 文件夹。
   - 只想最省事：只上传 `index.html` 一个文件也完全可以。
4. 打开仓库的 **Settings → Pages**：
   - **Source** 选 `Deploy from a branch`
   - **Branch** 选 `main`（或 `master`），目录选 **`/ (root)`**，点 **Save**
5. 等 1–2 分钟，页面顶部会出现访问地址：
   - 仓库名是 `coffee-letter`：`https://<你的用户名>.github.io/coffee-letter/`
   - 仓库名是 `<你的用户名>.github.io`：`https://<你的用户名>.github.io/`
6. 打开上面这个 `https://...` 地址即可。以后改内容只要重新上传 `index.html` 覆盖旧文件。

> **如果之前「打不开」**，可以先核对这几点：
> - 打开的是 Pages 给出的 `https://<你的用户名>.github.io/<仓库名>/` 地址，而不是 `github.com` 的仓库页面（在仓库页点 `index.html` 只会看到源码）；
> - **Settings → Pages** 里 Source / Branch / `/ (root)` 已保存，仓库是 Public（私有仓库的 Pages 需要相应套餐）；
> - 刚保存要等 1–2 分钟部署，可在仓库的 **Actions** 或 **Settings → Pages** 里看部署状态；
> - 如果在微信 / QQ 内置浏览器里打开是空白，把链接复制到系统浏览器（Safari / Chrome / Edge）再试；
> - 还是不行，把**完整网址**和**页面提示文字/截图**发过来即可定位。

### 用 Git 命令行上传（可选）

在本文件夹打开终端：

```bash
git init
git add index.html .nojekyll README.md
git commit -m "Matervia coffee letter (single-file GitHub Pages build)"
git branch -M main
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```

然后同样在仓库 **Settings → Pages** 里选择 `main` / `/ (root)` 保存。

---

## 二、页面流程（与预览完全相同）

1. **封面**：「老胡 / 你中计了！」+「陌生的二维码不准扫！！ / 哪怕熟人也要防」，按键盘 **Enter** 或点「按 Enter 继续」。
2. **浅褐色校验弹窗**（咖啡标志）：输入密码 **`2026`**。
   - 只有 `2026` 能通过；弹窗和报错里没有任何提示。
   - 全角数字 `２０２６`、首尾空格等同于半角密码；其它任何输入（包括 `2025`、多一位、少一位、中间夹空格等）都无法通过。
   - 输错只会抖动报错，仍然锁在弹窗；没通过校验时点 ×、遮罩或按 Esc 只会关掉弹窗回到封面，仍然进不去下一步。
3. **校验通过**：点右上角 **×** 关掉浅褐色弹窗（或点深褐色按钮「关掉弹窗，去拿信」）→ **咖啡泡泡携着奶香像流水一样涌来，托着一封信**。
4. **拆信**：点奶香托来的信封（或聚焦后按 Enter），**白色丝绒质感**的信纸展开，可上下滚动阅读。
5. **收信**：右上角「把信收好」、页尾「把信折好，收起来」或按 **Esc**，回到奶香场景，可反复拆开。

### 信纸倾斜与装饰

- 窗口宽度 **≥ 1280px**（1280 / 1366 / 1440 / 1920 等）：默认顺时针倾斜 **10°**，左上角有「扶正信纸 / 斜放信纸」按钮可切换。
- 信纸带白色丝绒纸纹、折痕与褶皱、咖啡标志、咖啡豆、咖啡泡泡及飘落咖啡泡泡；**12 段正文**、称呼与落款逐字取自原文。
- 窄屏 / 手机自动收小倾角；每次重新拆信恢复默认倾角并回到顶部。

### 键盘与无障碍

- 全键盘：Enter 打开弹窗 / 提交密码；弹窗和信纸内 Tab 焦点循环；Esc 关闭；信纸打开时 `↑ ↓ PageUp PageDown Space Home End` 滚动。
- 弹窗、信纸均为 `role="dialog"` + `aria-modal`，背景场景 `inert`，关闭后焦点回到触发按钮。
- 跟随系统「减少动态效果」：关闭飘落咖啡泡泡和长动画，内容直接呈现。
- 禁用 JavaScript 时显示提示卡片。

---

## 三、想修改时

`index.html` 从上到下依次是：`<head>`（内嵌字体与 `<style>`）、页面结构（开场 / 奶香流水 / 信纸 / 弹窗）、内嵌 `<script>`。

- **密码**：在文件末尾 `<script>` 里搜索 `const PASSWORDS = ["2026"];`。报错文案搜 `failVerify`。
- **信件正文 / 称呼 / 落款**：搜索 `class="letter-salute"`、`id="letter-body"`、`class="letter-sign"`。
- **提示语/界面文案**：直接搜索对应中文。
- 页面使用 `Matervia UI` / `Matervia Hand` 内嵌字体栈；改文案时如果出现字体子集里没有的生僻字或新符号，它会自动回退到系统字体显示，不影响使用。

原始分文件工程（`coffee-letter/`：`index.html` + `css/` + `js/` + `assets/`）保持不动；这份 `coffee-letter-github/` 是由它生成的自包含发布版。
