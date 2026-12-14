# 分布式系统实验

[独立完成与协作说明](https://pdos.csail.mit.edu/6.824/labs/collab.html) · [记录模板](../../templates/experiment.md)

| 实验 | 优先级 | 要独立验证的现象 |
| --- | --- | --- |
| [1 MapReduce](https://pdos.csail.mit.edu/6.824/labs/lab-mr.html) | 第一轮重点 | 正常运行、并发、阶段切换和 Worker 崩溃 |
| [2 KV Server](https://pdos.csail.mit.edu/6.824/labs/lab-kvsrv1.html) | 第一轮争取 | 条件写、并发争用和响应丢失 |
| [3 Raft](https://pdos.csail.mit.edu/6.824/labs/lab-raft1.html) | 3A 选做，其余第二轮 | 选主、复制、崩溃重启及快照 |
| [4 KV Raft](https://pdos.csail.mit.edu/6.824/labs/lab-kvraft1.html) | 第二轮 | 副本故障下的服务行为 |
| [5 Sharded KV](https://pdos.csail.mit.edu/6.824/labs/lab-shard1.html) | 第二轮 | 迁移期间的读写历史 |

每个 Lab 单独开实践对话。实验代码放在非公开目录，保留课程要求的独立实现过程。
