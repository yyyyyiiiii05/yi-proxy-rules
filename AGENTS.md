# Yi Proxy Rules 维护约定

本仓库为公开仓库。Windows Clash Verge 和 iOS Clash.md 共用根目录的 `yiClash.yaml`，节点由客户端单独提供。保持文件名和 `main` 分支稳定，客户端使用以下固定地址更新。

https://raw.githubusercontent.com/yyyyyiiiii05/yi-proxy-rules/main/yiClash.yaml

## 配置偏好

- 保留现有业务组、地区组和自动选择入口。优先保障国内小程序、扫码、支付、共享单车和地图直连。
- 默认关闭广告过滤，不添加独立的大文件下载组。GitHub 下载跟随「节点选择」。
- 仅使用两端兼容的配置。公开文件中禁止写入订阅链接、节点凭据、令牌、浏览记录和私人日志。

## 修改后自动同步

用户要求优化或修改配置时，默认在校验通过后提交并推送到本仓库，无需另行询问。用户明确要求仅讨论、仅本地修改或暂缓发布时，按当次要求执行。

1. 修改前运行 `git status -sb`、`git remote get-url origin` 和 `git fetch origin main`。确认目标为 `yyyyyiiiii05/yi-proxy-rules`，检查当前分支及本地未推送的提交。在干净的 main 分支上用 `git merge --ff-only origin/main` 同步。保护已有改动，避免把无关提交一起推送。
2. 检查 `git diff -- yiClash.yaml` 和 `git diff --check -- yiClash.yaml`。核对规则顺序、策略组成员、DNS 引用、最终 MATCH 和公开内容。确认本次需求涉及的域名能命中预期策略。
3. 本机有 `_tools/validate.js` 时运行 `node _tools/validate.js`。该目录不随仓库发布。使用可用的 Mihomo 内核执行 `mihomo -t -f yiClash.yaml`，可用 `-d` 指定独立的缓存目录。若没有内核，至少用支持 YAML 合并键的解析器校验语法和引用，并在结果中说明缺少的验证。校验失败先修复。
4. 仅提交本次修改。若文件混有其他人的未提交改动，先隔离本次改动。禁止批量暂存整个目录。常规配置更新使用以下命令，将提交说明换成实际改动摘要。

   ```sh
   git add -- yiClash.yaml
   git diff --cached --check -- yiClash.yaml
   git diff --cached -- yiClash.yaml
   git commit -m "Update Clash routing rules" -- yiClash.yaml
   git push origin main
   ```

5. 若远端有新提交，先获取并整合远端修改，重新校验后再推送。禁止强推。遇到无法判断的冲突或权限问题，保留工作并报告具体阻碍。
6. 用 `git rev-parse HEAD` 和 `git ls-remote origin refs/heads/main` 核对提交。匿名读取上方 Raw 地址，与提交中的文件比对。若缓存尚未刷新，使用对应提交 SHA 的 Raw 地址复核，并说明固定链接的状态。
7. 回复用户时简述改动、校验结果和推送状态，附提交链接。客户端在刷新远程配置后获取新版本。
