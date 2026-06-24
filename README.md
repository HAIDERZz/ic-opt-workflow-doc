# IC Auto Opt Workflow · 文档站

IC Auto Opt Workflow 的文档站——系统介绍、快速上手、详细说明、知识图谱。纯静态 HTML，部署在 GitHub Pages。

- 🔗 **在线访问**：<https://haiderzz.github.io/ic-opt-workflow-doc/>
- 📦 **主项目**：<https://github.com/HAIDERZz/IC-opt-workflow>

## 文档站结构

| 文件 | 内容 |
|------|------|
| [`index.html`](index.html) | 总入口（文档站首页） |
| [`introduction.html`](introduction.html) | 系统介绍（9 节，面向电路设计者） |
| [`quickstart.html`](quickstart.html) | 快速上手（6 步，local/SSH 双模式可切换） |
| [`user-guide.html`](user-guide.html) | 详细说明（10 章完整参考手册） |
| [`workflow-walkthrough.html`](workflow-walkthrough.html) | 工程视角工作流讲解 |
| [`graph.html`](graph.html) | 交互知识图谱（自包含，浏览器直接打开） |
| `graph.json` | 图谱原始数据（GraphRAG 就绪） |
| `GRAPH_REPORT.md` | 图谱审计报告（God Nodes / Surprising Connections） |

## 本地预览

纯静态站点，直接在浏览器打开 `index.html` 即可。或起本地服务器（避免某些浏览器对本地文件的限制）：

```bash
python3 -m http.server 8000
# 浏览器访问 http://localhost:8000
```

## 维护

文档站是纯静态 HTML，**无构建步骤、无依赖**。

### 修改文档

1. 编辑对应的 `.html` 文件
2. 提交并推送：

   ```bash
   git add -A
   git commit -m "更新 user-guide 第 5 章"
   git push
   ```

3. GitHub Pages 自动重新部署，约 1–2 分钟后线上更新

### 跨设备维护

任意电脑 `git clone` 本仓库即可维护，无需安装任何环境：

```bash
git clone https://github.com/HAIDERZz/ic-opt-workflow-doc.git
cd ic-opt-workflow-doc
# 编辑 HTML …
git add -A && git commit -m "..." && git push
```

文档站共享同一套视觉（示波器配色 / IBM Plex 字体 / 栅格底纹）。改动时保持各页 footer 与目录的交叉链接一致。

## 发布 Release

文档版本通常跟随主项目版本。发布新版本时：

```bash
git tag v0.1.9
git push origin v0.1.9
```

推送 `v*` tag 后，会自动创建对应的 GitHub Release 并从 commit 历史生成 release notes（见 [`.github/workflows/release.yml`](.github/workflows/release.yml)）。Release 用于标记某个时间点的文档快照，方便读者引用稳定版本。

查看 / 编辑 release 也可用 gh CLI：

```bash
gh release list                          # 列出所有 release
gh release edit v0.1.9 --notes "..."     # 修改 release notes
gh release delete v0.1.9                 # 删除
```

## 重新生成知识图谱

`graph.html` / `graph.json` / `GRAPH_REPORT.md` 由 [graphify](https://pypi.org/project/graphifyy/)（`pip install graphifyy`）对主项目建图生成。需要更新时：

1. 在主项目 [IC-opt-workflow](https://github.com/HAIDERZz/IC-opt-workflow) 根目录运行 graphify 建图
2. 把 `graphify-out/` 下的 `graph.html`、`graph.json`、`GRAPH_REPORT.md` 复制到本仓库覆盖
3. 提交推送

## License

MIT，跟随主项目 [IC-opt-workflow](https://github.com/HAIDERZz/IC-opt-workflow)。
