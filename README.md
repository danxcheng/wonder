# Wonder

Wonder 是一个以 Minecraft 为起点、让普通玩家和 AI 共同创作、运行和扩展游戏内容的平台。

当前处于架构设计与可行性验证阶段，尚未开始正式制作。详细方向与架构文档见 `docs/`，在线展示使用 GitHub Pages（MkDocs Material）。

## 本地预览文档

```bash
python3 -m venv .venv-docs
. .venv-docs/bin/activate
pip install -r requirements.txt
mkdocs serve
```

## 目录

- `docs/` — 方向、架构、调研、设计记录
- `mkdocs.yml` — 文档站配置
- `.github/workflows/pages.yml` — GitHub Pages 自动构建部署
