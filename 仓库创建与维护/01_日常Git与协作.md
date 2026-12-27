# 每天怎样推进 Git 仓库

## 1. 开始当天任务

打开 VS Code 中的 `E:\大创无人机`，先看 [30 天推进计划](../一个月项目推进计划/01_30天推进计划.md) 和 [进度记录](../一个月项目推进计划/04_进度与验收记录.md)。例如完成第 9 天单机仿真，任务名可取 `sim/day09-single-drone`。

在终端确认当前仓库及远程地址：

```powershell
git status -sb
git remote -v
git branch --show-current
```

首次使用 Git 同步私有仓库时，需要使用能够访问 `xingjieke832-stack/flyshark-drone-research` 的 GitHub 账号完成 Git 身份验证。内置浏览器网页登录与本地 Git 身份验证相互独立。GitHub HTTPS 可使用 Git Credential Manager 的浏览器登录流程，也可使用自己已经配置的 SSH 身份。克隆或拉取成功后再开始分支操作。

初次同步请按[首次本地同步](04_首次本地同步.md)关联已经存在于 GitHub 的提交历史。

如果现阶段仅通过网页管理，进入 GitHub 仓库页面的相应文件，点击铅笔图标编辑，填写提交描述并提交；新增文件可选择 **Add file**。本地改动则在验证 Git 同步后统一向远端提交。

## 2. 开发分支与更新

```powershell
git switch main
git pull --ff-only origin main
git switch -c sim/day09-single-drone
```

在分支上完成当天任务。修改已有参考算法时，把必要的改动及复现步骤保存到 `项目开发/`，原始资料包作为复刻基线。填写进度记录，结果中注明实际设备、系统、ROS、参数、命令、现象和证据路径。

## 3. 检查并提交

```powershell
git status --short
git diff
git add -- README.md '一个月项目推进计划' '项目开发' '仓库创建与维护'
git diff --cached --stat
git diff --cached
git commit -m "docs: record day 09 single-drone simulation"
git push -u origin sim/day09-single-drone
```

按实际修改选择 `git add` 路径。审查暂存区时，确认实验报告不含账户密钥、个人资料、未授权材料和大型原始数据。上述命令为示例，未完成实验时可以提交失败原因和下一步排查记录。

提交信息可使用 `docs:`（学习文档）、`feat:`（新功能）、`fix:`（修复）、`test:`（实验或测试）、`config:`（参数），后跟模块和改动内容。

## 4. 合并与团队协作

在 GitHub 中对任务分支创建 Pull Request，选择 `base: main`。说明任务来源、变更、实际运行证据和待解决问题。团队成员阅读差异、复核结果后合并，再从更新后的 `main` 开始下一项任务。

每个独立问题在 GitHub Issues 中创建一条，包含环境、重现步骤、预期结果、实际现象与证据。每周复盘 Issues，完成且可复现的任务关闭；阻塞的任务记录具体原因。

## 5. 日常实验记录模板

在 `项目开发/experiments/` 创建形如 `day09-single-drone.md` 的报告，并按实际情况填入下列内容。

```markdown
# 第 X 天 — 实验名称
- 日期、负责人：
- 系统、设备、ROS、源码基线：
- 对应学习任务或 Issue：
- 本次目标：
- 实际命令、配置及修改：
- 实测数据与现象：
- 截图、精简日志和原始数据位置：
- 结论（完成 / 部分完成 / 阻塞）：
- 下一步：
```

按周将摘要同步到原有月度记录。大 rosbag、视频、虚拟机、固件包等留在本地或团队授权的数据存储中，报告记录其文件名、大小、版本和校验值，便于复现。

## 6. 每次推进可参考

- [GitHub Flow 官方说明](https://docs.github.com/en/get-started/using-github/github-flow)
- [GitHub 创建与管理仓库](https://docs.github.com/en/repositories/creating-and-managing-repositories)
- [GitHub HTTPS 身份认证说明](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/about-authentication-to-github)
