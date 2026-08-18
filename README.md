# 余乐 · 简历

AI 智能体应用开发方向求职简历，以 PDF 形式在线展示。

## 访问链接

- 预览页（推荐）：`https://<你的用户名>.github.io/<仓库名>/`
- 直接 PDF：`https://<你的用户名>.github.io/<仓库名>/resume.pdf`

## 本地重新生成

简历源文件为 `resume_ai_agent.tex`（XeLaTeX 编译）：

```bash
xelatex -interaction=nonstopmode -halt-on-error resume_ai_agent.tex
```

将生成的 `resume_ai_agent.pdf` 复制为 `resume.pdf` 覆盖本目录文件即可。

## 部署步骤（GitHub Pages）

1. 在 GitHub 上新建一个公开仓库（如 `resume`），不要勾选自动生成 README。
2. 本地推送：

   ```bash
   cd resume-gh-pages
   git remote add origin https://github.com/<你的用户名>/<仓库名>.git
   git branch -M main
   git push -u origin main
   ```

3. 仓库 `Settings` → `Pages` → `Build and deployment` → `Source` 选择 `Deploy from a branch`，分支选 `main`，目录选 `/ (root)`，点击 `Save`。
4. 等待 1~2 分钟，访问上述链接即可在线查看简历。
