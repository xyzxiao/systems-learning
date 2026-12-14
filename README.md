# 系统课学习笔记与 Go 沙盒调度实践

从一条 Shell 命令到一次跨机器的任务重派，沿着两个问题学习操作系统和分布式系统。**一次执行占用了什么资源？发生故障后，谁有权提交结果？**

[本次从哪里继续](PROGRESS.md) · [11 周计划](ROADMAP.md) · [学习偏好与教学约定](AGENTS.md) · [每周复盘](review/README.md)

| 路线 | 完整索引 | 从这里开始 |
| --- | --- | --- |
| MIT 6.1810 · 2026 秋 | [操作系统 23 讲](os/README.md) · [实验](os/labs/README.md) | [OS-01 · Shell 如何运行一条命令](os/lectures/OS-01.md) |
| MIT 6.5840 · 2026 春 | [分布式系统 22 场](ds/README.md) · [实验](ds/labs/README.md) | [DS-01 · MapReduce 与失败重试](ds/lectures/DS-01.md) |
| 个人项目 · Go | [P0–P5 设计与验收](project/README.md) | [P0 · 明确执行语义](project/P0.md) · [故障实验](project/experiments/README.md) |

## 网页版 Codex 用法

每讲开一个对话，同一讲的追问和视频补漏留在原对话。Lab 独立开对话，个人项目按里程碑开。进度以 GitHub 默认分支为准，开课时先刷新。

**继续学习**　复制下面这段，把“下一讲”换成 OS-01、DS-01 或 P0 即可指定主题。

```text
请读取 GitHub 仓库 xyzxiao/systems-learning 默认分支最新的 AGENTS.md、PROGRESS.md、ROADMAP.md，再读对应课程索引和讲次记录。继续下一讲。先说明读到的进度，按原课程备课，给出有来源的整讲路线后直接进入第一单元。执行仓库里的教学约定。若无法读仓库，明确告诉我。
```

**下课保存**　每次用下面这段收尾，避免把聊天记录原样公开。

```text
下课，请对照原始材料检查漏项。把本次可公开的学习笔记、独立作答证据、待看视频和下一道题写回 xyzxiao/systems-learning 对应文件，更新 PROGRESS.md。只提交本次学习记录，推送后回读并给我提交链接。未验证的内容保留待验证状态。
```

[更多开场词](templates/prompts.md) · [单讲记录](templates/lecture.md) · [实验记录](templates/experiment.md)

本仓库公开原创学习笔记和实验观察。课程文件只链接原出处。课程解答、私人信息、凭据及真实业务材料不进入仓库。项目页记录设计和独立测试结果，实际工程实现可另建代码仓库。

## 许可

仓库内原创内容采用 [MIT 许可](LICENSE)。所链接的课程资料、课件、论文、视频和第三方代码保留各自的版权及许可。
