# 部署指南：将文章发布到GitHub Pages

请在你的本机终端中执行以下命令：

## 步骤 1：进入项目目录

```bash
cd ~/Desktop/opencode-subscription-analysis
```

## 步骤 2：初始化Git仓库并提交

```bash
git init
git add .
git commit -m "Initial commit: OpenCode订阅策略对比分析"
```

## 步骤 3：创建GitHub仓库并推送

```bash
# 创建公开仓库（GitHub Pages需要公开仓库，除非你有GitHub Pro）
gh repo create opencode-subscription-analysis --public --source=. --push
```

## 步骤 4：启用GitHub Pages

```bash
# 启用GitHub Pages，使用main分支的根目录
gh repo edit --enable-pages --branch main --dir /
```

## 步骤 5：获取GitHub Pages URL

```bash
# 查看仓库信息，包括Pages URL
gh repo view --web
```

或者直接访问：
```
https://你的用户名.github.io/opencode-subscription-analysis/
```

---

## 注意事项

1. 确保你已经登录GitHub CLI（`gh auth login`）
2. GitHub Pages可能需要几分钟才能生效
3. 如果遇到问题，可以在GitHub仓库的Settings > Pages中手动配置

## 一键执行（复制整段）

```bash
cd ~/Desktop/opencode-subscription-analysis && \
git init && \
git add . && \
git commit -m "Initial commit: OpenCode订阅策略对比分析" && \
gh repo create opencode-subscription-analysis --public --source=. --push && \
gh repo edit --enable-pages --branch main --dir / && \
echo "部署完成！请访问 https://$(gh api user -q .login).github.io/opencode-subscription-analysis/"
```
