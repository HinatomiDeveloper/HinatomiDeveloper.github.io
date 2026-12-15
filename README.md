# 莘庄灯会 · 鱼跃龙门 — GitHub Pages

在线站点：**https://hinatomideveloper.github.io/**

本仓库发布 2027 莘庄灯会「鱼跃龙门」H5 的手机端演示站点。页面来自 SVN 分支 `AR_Parade_Float_Proj` 的 `dist/web/`（合并「灯会锦笺」UI 的生产站点），包含全站水印、选签水波动效、亲友祝笺链接/二维码，以及 HTTPS 下的实时摄像头与 http 相机回落。

## 仓库结构

| 路径 | 说明 |
|---|---|
| `parade-web.zip` | 站点发布包（`dist/web/` 的 48 个运行文件，约 12.3 MB） |
| `.github/workflows/deploy-pages.yml` | 推送到 `main` 或手动触发时，解压发布包并部署 GitHub Pages |
| `README.md` | 本说明 |

## 更新站点

1. 在 SVN 工作副本重建站点：

   ```bash
   python tools/build_web.py
   ```

   生成 `dist/parade-web.zip`；本地可用 `python tools/serve_web.py --root dist/web` 预览。

2. 在 GitHub 仓库 `Code` 页点击 **Add file → Upload files**，上传并替换根目录的 `parade-web.zip`，提交到 `main`。

3. 等待 `Actions → Deploy GitHub Pages` 完成（约 20–60 秒），访问 https://hinatomideveloper.github.io/ 。

> 也可以直接修改仓库内的 `parade-web.zip` 后推送任意提交；工作流只负责解压并发布，页面源文件不保存在仓库中。

## 说明

- 站点通过 HTTPS 提供；手机浏览器授权后可使用实时摄像头，微信内打开链接也可直接体验。
- 亲友祝笺链接与二维码指向 `https://hinatomideveloper.github.io/gift.html`，可直接分享或扫码打开。
- GitHub Pages 使用 `GitHub Actions` 作为发布源；`_site/.nojekyll` 由工作流生成。
- 从国内网络访问 GitHub Pages 可能较慢；如现场加载不畅，可将同一份 `dist/web/` 部署到其他静态托管，或使用交付的离线单文件演示。
