# 莘庄灯会 · 鱼跃龙门 — 在线演示

## 在线地址

| 入口 | 地址 | 说明 |
|---|---|---|
| **主站（推荐）** | **https://xinzhuang-lantern.netlify.app/** | Netlify 免费计划，国内访问较快；发布内容与本站相同 |
| 备用 | https://hinatomideveloper.github.io/ | 本仓库 GitHub Pages，海外/备用入口 |

本仓库发布 2027 莘庄灯会「鱼跃龙门」H5 的手机端演示站点。页面来自 SVN 分支 `AR_Parade_Float_Proj` 的 `dist/web/`（合并「灯会锦笺」UI 的生产站点），包含全站水印、选签水波动效、亲友祝笺链接/二维码，以及 HTTPS 下的实时摄像头与 http 相机回落。

> 2026-12-16 因 GitHub Pages 在国内网络较慢，新增 Netlify 主站；两处使用同一份 `dist/web/` 发布包，更新时需分别同步。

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

4. 同步 Netlify 主站：在 `build/netlify` 执行 `npx netlify-cli deploy --prod --no-build --dir ../../dist/web --site xinzhuang-lantern`（首次需 `npx netlify-cli login`），或在 Netlify 控制台上传新版本。详细记录见 SVN `docs/NETLIFY.md`。

> 本仓库只负责 GitHub Pages 备用站点；Netlify 主站不从此仓库自动构建。

## 说明

- 站点通过 HTTPS 提供；手机浏览器授权后可使用实时摄像头，微信内打开链接也可直接体验。
- 亲友祝笺链接与二维码使用当前访问域名（`gift.html`），在 Netlify 与 GitHub Pages 上均可跨设备打开。
- GitHub Pages 使用 `GitHub Actions` 作为发布源；`_site/.nojekyll` 由工作流生成。
- 从国内网络访问 GitHub Pages 可能较慢；主站请使用 Netlify 地址。
