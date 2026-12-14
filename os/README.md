# 操作系统 · MIT 6.1810 Fall 2026

[官方课表](https://pdos.csail.mit.edu/6.1810/2026/schedule.html) · [实验列表](labs/README.md) · [首讲备课](lectures/OS-01.md) · [当前进度](../PROGRESS.md)

以下按 2026 年课表编排，主题链接指向讲义或课件，自测问题为独立练习。开课时再核对当年课表与作业。新笔记存入本目录 lectures/ 下，以讲次编号命名。

| 编号 | 讲义或课件 | 阅读与示例 | 复习时自问 |
| --- | --- | --- | --- |
| OS-01 | [Introduction](https://pdos.csail.mit.edu/6.1810/2026/lec/l-overview.txt) | [examples](https://pdos.csail.mit.edu/6.1810/2026/lec/l-overview/) · [xv6 code](https://github.com/mit-pdos/xv6-riscv) · [xv6 book](https://mit-pdos.github.io/xv6-riscv-book/) · [file descriptors](https://pdos.csail.mit.edu/6.1810/2026/homework/xv6-intro.html) | 为什么 Shell 能在运行命令后继续接收输入？ |
| OS-02 | [C in xv6](https://pdos.csail.mit.edu/6.1810/2026/lec/l-c.txt) | [examples](https://pdos.csail.mit.edu/6.1810/2026/lec/l-c/) · [kernel C](https://pdos.csail.mit.edu/6.1810/2026/homework/xv6-c.html) | 指针、数组、栈与结构体分别对应哪些存储位置？ |
| OS-03 | [OS design](https://pdos.csail.mit.edu/6.1810/2026/lec/l-os.txt) | [kernel design](https://pdos.csail.mit.edu/6.1810/2026/homework/xv6-design.html) | 内核怎样隔离进程并提供共享服务？ |
| OS-04 | [Page tables](https://pdos.csail.mit.edu/6.1810/2026/lec/l-vm.txt) | [page tables](https://pdos.csail.mit.edu/6.1810/2026/homework/xv6-pgtbl.html) | 虚拟地址如何逐层变成物理地址？ |
| OS-05 | [Locking](https://pdos.csail.mit.edu/6.1810/2026/lec/l-lockv2.txt) | [Question](https://pdos.csail.mit.edu/6.1810/2026/homework/xv6-locks.html) | 锁保护的关系是什么？怎样发现锁顺序冲突？ |
| OS-06 | [System call entry/exit](https://pdos.csail.mit.edu/6.1810/2026/lec/l-internal.txt) | [trampoline](https://pdos.csail.mit.edu/6.1810/2026/homework/xv6-trampoline.html) | 一次系统调用怎样保存现场并返回用户态？ |
| OS-07 | [System call interposition](https://pdos.csail.mit.edu/6.1810/2026/lec/l-janus.txt) | [system call interposition](https://pdos.csail.mit.edu/6.1810/2026/homework/paper-janus.html) | 在哪个边界检查系统调用参数才有意义？ |
| OS-08 | [Page faults](https://pdos.csail.mit.edu/6.1810/2026/lec/l-pgfaults.txt) | [Question](https://pdos.csail.mit.edu/6.1810/2026/homework/xv6-pgfault.html) | 缺页何时可以通过分配或复制页面解决？ |
| OS-09 | [Transparent super pages](https://pdos.csail.mit.edu/6.1810/2026/lec/l-superpages.txt) | [superpages](https://pdos.csail.mit.edu/6.1810/2026/homework/paper-superpages.html) | 大页减少哪些开销，又牺牲了什么？ |
| OS-10 | [Virtual memory for applications](https://pdos.csail.mit.edu/6.1810/2026/lec/l-uservm.txt) | [FAQ](https://pdos.csail.mit.edu/6.1810/2026/lec/uservm-faq.txt) · [sqrt example](https://pdos.csail.mit.edu/6.1810/2026/lec/mmap.c) · [rfork example](https://pdos.csail.mit.edu/6.1810/2026/lec/rfork) · [Question](https://pdos.csail.mit.edu/6.1810/2026/homework/paper-uvm.html) | 应用程序怎样利用虚拟内存组织数据？ |
| OS-11 | [Device drivers](https://pdos.csail.mit.edu/6.1810/2026/lec/l-interrupt.txt) | [16550.pdf](https://pdos.csail.mit.edu/6.1810/2026/lec/16550.pdf) · [Question](https://pdos.csail.mit.edu/6.1810/2026/homework/xv6-interrupt.html) | 设备完成一次请求后怎样通知内核？ |
| OS-12 | [OS Organization](https://pdos.csail.mit.edu/6.1810/2026/lec/l-organization.txt) | [FAQ](https://pdos.csail.mit.edu/6.1810/2026/lec/l4-faq.txt) · [microkernels](https://pdos.csail.mit.edu/6.1810/2026/homework/paper-microkernel.html) | 内核的职责边界如何影响隔离和性能？ |
| OS-13 | [Thread switching](https://pdos.csail.mit.edu/6.1810/2026/lec/l-threads.txt) | [Thread switching](https://pdos.csail.mit.edu/6.1810/2026/homework/xv6-threads.html) | 切换线程时需要保存哪些状态？ |
| OS-14 | [Coordination](https://pdos.csail.mit.edu/6.1810/2026/lec/l-coordination.txt) | [Coordination](https://pdos.csail.mit.edu/6.1810/2026/homework/xv6-coordination.html) | 睡眠与唤醒怎样避免丢失通知？ |
| OS-15 | [Networking](https://pdos.csail.mit.edu/6.1810/2026/lec/l-net.txt) | [Receive livelock](https://pdos.csail.mit.edu/6.1810/2026/homework/paper-livelock.html) | 数据包到达网卡后经过哪些队列？ |
| OS-16 | [OS network latency](https://pdos.csail.mit.edu/6.1810/2026/lec/l-tail.txt) | [Tales of the Tail](https://pdos.csail.mit.edu/6.1810/2026/homework/paper-latency.html) | 平均延迟相近时，为什么尾延迟会显著不同？ |
| OS-17 | [File systems](https://pdos.csail.mit.edu/6.1810/2026/lec/l-fs.txt) | [File systems](https://pdos.csail.mit.edu/6.1810/2026/homework/xv6-fs.html) | 路径名最终怎样对应磁盘上的数据？ |
| OS-18 | [Crash recovery](https://pdos.csail.mit.edu/6.1810/2026/lec/l-crash.txt) | [diskinspect](https://pdos.csail.mit.edu/6.1810/2026/lec/diskinspect.py) · [kernel/log.c](https://github.com/mit-pdos/xv6-riscv/blob/riscv/kernel/log.c) · [the logging chapter](https://mit-pdos.github.io/xv6-riscv-book/) · [Logging](https://pdos.csail.mit.edu/6.1810/2026/homework/xv6-log.html) | 写入中途掉电会留下哪些可恢复状态？ |
| OS-19 | [Verification](https://pdos.csail.mit.edu/6.1810/2026/lec/l-verification.txt) | [machcsl](https://pdos.csail.mit.edu/6.1810/2026/homework/paper-machcsl.html) | 怎样把正确性要求写成可验证的条件？ |
| OS-20 | [Multi-Core scalability and RCU](https://pdos.csail.mit.edu/6.1810/2026/lec/l-rcu.txt) | [RCU](https://pdos.csail.mit.edu/6.1810/2026/homework/paper-rcu.html) | RCU 的读者与写者分别承担什么代价？ |
| OS-21 | [Kernel extensibility](https://pdos.csail.mit.edu/6.1810/2026/lec/l-bpf.txt) | [BPF](https://pdos.csail.mit.edu/6.1810/2026/homework/paper-bpf.html) | 扩展内核功能需要哪些约束？ |
| OS-22 | [Containers and Virtual Machines](https://pdos.csail.mit.edu/6.1810/2026/lec/l-isolation.txt) | [Containers](https://pdos.csail.mit.edu/6.1810/2026/homework/paper-blending.html) | 进程、容器和虚拟机各自共享什么？ |
| OS-23 | [Meltdown](https://pdos.csail.mit.edu/6.1810/2026/lec/l-meltdown.txt) | [FAQ](https://pdos.csail.mit.edu/6.1810/2026/lec/meltdown-faq.txt) · [meltdown](https://pdos.csail.mit.edu/6.1810/2026/homework/paper-meltdown.html) | 硬件推测执行给操作系统隔离带来哪些边界？ |

## 2020 录像与 2026 讲次对照

[6.S081 录像总表](https://pdos.csail.mit.edu/6.828/2020/schedule.html) · [xv6 教材](https://mit-pdos.github.io/xv6-riscv-book/) · [OSTEP](https://pages.cs.wisc.edu/~remzi/OSTEP/)

| 2026 | 2020 录像 | 观看任务 |
| --- | --- | --- |
| 01 | [01 Introduction](https://youtu.be/L6YqHxYHa7A) | 首讲完整看一次，记录一个白天遗漏的设计推导 |
| 04 | [04 页表](https://youtu.be/f1Hpjty3TT8) | 同步手算地址翻译 |
| 05 | [10 多核与锁](https://youtu.be/NGXu3vN7yAk) | 暂停并写出两次并发操作的交错 |
| 06 | [06 隔离和系统调用](https://youtu.be/T26UuauaxWA) | 标出每次栈和页表变化 |
| 13 | [11 线程切换](https://youtu.be/vsgrTHY5tkg) | 追踪一次切换的返回位置 |
| 14 | [13 睡眠与唤醒](https://youtu.be/gP67sJ4PTnc) | 构造一次丢失唤醒的时间线 |
| 18 | [15 崩溃恢复](https://youtu.be/7Hk2dIorDkk) | 在每个写盘点暂停并预测恢复结果 |
