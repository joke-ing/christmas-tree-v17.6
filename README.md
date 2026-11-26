# christmas-tree-v17.6

单文件圣诞树页面（`index.html`，37 KB，零依赖、零构建），可直接作为 GitHub Pages 站点发布。

## 一、网页上传（不用装 git，最快）

1. 打开 GitHub 新建仓库页面，仓库名填 `christmas-tree-v17.6`，可见性选 **Public**（私有仓库无法免费用 Pages），不用勾选 README / .gitignore。
2. 仓库建好后点 **uploading an existing file**，把本文件夹里的 `index.html` 和 `.nojekyll` 一起拖进去，提交。
   - 注意：`.nojekyll` 是隐藏文件，Windows 资源管理器可能不显示；可从「查看 → 显示隐藏文件」打开，或上传后在仓库根目录手动新建一个名为 `.nojekyll` 的空文件。
3. 进入 **Settings → Pages**，Source 选 **Deploy from a branch**，Branch 选 `main` / 根目录 `/(root)`，保存。
4. 等 1–2 分钟，访问 `https://<你的用户名>.github.io/christmas-tree-v17.6/`。

## 二、命令行推送（已装 git 时）

```bash
cd christmas-tree-v17.6
git init
git add .
git commit -m "christmas tree v17.6"
git branch -M main
git remote add origin https://github.com/<你的用户名>/christmas-tree-v17.6.git
git push -u origin main
```

推送后在 Settings → Pages 里按第一节第 3 步开启即可。

## 三、页面内含内容

- 白色文字区块：`平安夜` 标题、两行说明文字、`Merry Christmas & a quiet night`、右上角版本号 `CHRISTMAS TREE · V17.6`。
- 右下角三个按钮：许愿 / 音效 / 存图。许愿内容存在浏览器本地（localStorage），不联网。
- 想改文案：用记事本打开 `index.html`，搜索对应中文或英文即可替换；改页面标题搜索 `<title>`。

## 四、注意

- `index.html` 通过 `miaoda.feishu.cn` 加载思源宋体，断网时会回退到系统字体，不影响功能。
- 存图按钮导出的文件名为 `平安夜-圣诞树-v17.6.png`。
