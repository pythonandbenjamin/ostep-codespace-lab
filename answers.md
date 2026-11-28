场景 1：纯 CPU 任务 (对应 Q1 - Q2)
命令： python3 ./process-run.py -l 5:100,5:100 -c
分析：
•	两个进程（PID 0 和 PID 1）都需要 5 个时间片的 CPU。
•	PID 0 先运行，占据 Time 1-5。
•	PID 1 后运行，占据 Time 6-10。
•	总耗时：10 个时间片。
•	CPU 一直在工作（没有 IO 等待）。
答案：
•	Q1: The trace shows PID 0 running for 5 ticks, then PID 1 running for 5 ticks. (PID 0 先运行 5 个时间片，然后 PID 1 运行 5 个时间片)。
•	Q2: CPU utilization is 100%. (因为两个进程都是纯计算任务，CPU 没有空闲)。
________________________________________
场景 2：IO 密集型任务 (默认策略) (对应 Q3 - Q4)
命令： python3 ./process-run.py -l 3:50,3:50 -c
分析：
•	两个进程都需要 3 个 CPU 时间片，但每运行 1 次 CPU 就要做 1 次 IO（50 代表 50% 的概率或频率，这里表现为交替）。
•	Time 1: PID 0 运行 CPU，发起 IO。
•	Time 2: PID 0 进入 BLOCKED 等待 IO。注意： 此时默认策略下，CPU 没有 切换给 PID 1，而是空闲了（或者在等待 PID 0 的 IO 完成，取决于具体版本实现，但通常这里展示的是简单的非抢占式或特定等待逻辑）。修正：看你的截图，Time 2-6 期间，PID 0 Blocked，PID 1 在 Time 2 运行了一次 CPU 然后也 Blocked 了。
•	关键点： 当两个进程都 BLOCKED 时（Time 4-6），CPU 是空闲的（利用率为 0）。
答案：
•	Q3: When PID 0 is blocked (waiting for IO), the CPU is idle (or switches to PID 1 briefly then both block). In the period where both are blocked (ticks 4-6), the CPU does nothing.
•	Q4: CPU utilization is roughly 40% (6 ticks used out of 15 total ticks). 具体数值看你终端最下方的 Stats 输出，通常是较低的数值。
________________________________________
场景 3：开启 IO 切换 (对应 Q5 - Q6)
命令： python3 ./process-run.py -l 3:50,3:50 -S SWITCH_ON_IO -c
分析：
•	-S SWITCH_ON_IO 意味着当进程发起 IO 时，立即切换到另一个进程。
•	Time 1: PID 0 运行 CPU，发起 IO -> 立即切换。
•	Time 2: PID 1 运行 CPU，发起 IO -> 此时 PID 0 还在 IO 中。
•	结果： 即使开启了切换，因为两个进程几乎同时发起 IO，它们还是会同时进入 BLOCKED 状态（Time 4-6），导致 CPU 依然有空闲。
答案：
•	Q5: With -S SWITCH_ON_IO, the scheduler switches to the other process immediately when one does IO. However, since both processes do IO very frequently, they both end up blocked simultaneously.
•	Q6: CPU utilization remains low (similar to Q4), because both processes are waiting for IO at the same time.
________________________________________
场景 4：IO 完成后立即运行 (对应 Q7 - Q8)
命令： python3 ./process-run.py -l 3:50,3:50 -S SWITCH_ON_IO -I IO_RUN_IMMEDIATE -c
分析：
•	-I IO_RUN_IMMEDIATE 意味着一旦 IO 完成，该进程立即抢占 CPU 运行（如果它完成了 IO）。
•	Time 7*: PID 0 的 IO 完成了（标记为 RUN:io_done），它立即抢占了 CPU。
•	Time 9*: PID 1 的 IO 完成了，它立即抢占了 CPU。
•	效果： 这种策略减少了进程在 "Ready" 队列里的等待时间，IO 一做完马上利用 CPU 进行下一次计算或发起下一次 IO。
答案：
•	Q7: With -I IO_RUN_IMMEDIATE, when an IO completes, that process runs immediately. You can see this at tick 7 and 9 where io_done processes take the CPU.
•	Q8: This policy improves responsiveness for IO-bound processes but might not significantly change total CPU utilization if the bottleneck is the IO device speed itself. However, it ensures IO-bound jobs finish faster.
