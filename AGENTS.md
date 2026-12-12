# GitHub 同步

按用户当次要求修改，完成后默认推送到公开仓库 [yyyyyiiiii05/yi-proxy-rules](https://github.com/yyyyyiiiii05/yi-proxy-rules) 的 `main` 分支。

1. 修改前用 `git status -sb` 和 `git remote get-url origin` 确认当前分支和仓库，再执行 `git pull --ff-only origin main`。
2. 修改后检查差异并校验配置。只暂存本次涉及的文件，例如 `git add -- yiClash.yaml`。
3. 用 `git diff --cached` 核对提交内容，执行 `git commit -m "本次修改摘要"`（替换为实际摘要），再执行 `git push origin main`。
4. 对比 `git rev-parse HEAD` 与 `git ls-remote origin refs/heads/main` 的提交哈希，确认一致后回复用户并附提交链接。若同步失败，说明原因，禁止强推。

更新 `yiClash.yaml` 后，使用下方固定地址的客户端刷新远程配置即可获取新版。

https://raw.githubusercontent.com/yyyyyiiiii05/yi-proxy-rules/main/yiClash.yaml
