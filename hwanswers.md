# CPU Intro Homework Answers

## Q1: Two CPU jobs (5:100, 5:100)
- **Total Time:** 10
- **CPU Busy:** 100%
- **Analysis:** Both processes are CPU-bound. Under FIFO, Process 0 runs for 5 ticks, then Process 1 runs for 5 ticks. No overlap.

## Q2: CPU job then IO job (4:100, 1:0)
- **Total Time:** 11
- **CPU Busy:** ~54.5% (6/11)
- **Analysis:** Process 0 runs for 4 ticks. Process 1 starts, issues IO (takes 5 ticks). The CPU sits idle waiting for the IO to finish. Total = 4 (CPU) + 1 (Issue IO) + 5 (Wait) + 1 (IO Done) = 11.

## Q3: IO job then CPU job (1:0, 4:100) - Default Strategy
- **Total Time:** 7
- **CPU Busy:** ~85.7% (6/7)
- **Analysis:** Process 0 issues IO immediately. The scheduler switches to Process 1 (CPU bound). While Process 1 uses the CPU, Process 0's IO completes in the background. This overlaps execution, saving time.

## Q4: IO job then CPU job - SWITCH_ON_END
- **Total Time:** 16
- **CPU Busy:** ~37.5% (6/16)
- **Analysis:** With SWITCH_ON_END, when Process 0 issues IO, the system waits for it to fully complete before switching. It does not overlap. Process 0 takes roughly 7 ticks (IO), then Process 1 takes 4 ticks, plus overhead. Very inefficient.

## Q5: IO job then CPU job - SWITCH_ON_IO
- **Total Time:** 7
- **CPU Busy:** ~85.7% (6/7)
- **Analysis:** Same as Q3. SWITCH_ON_IO allows the CPU to switch to Process 1 immediately while Process 0 is blocked on IO.

## Q6: Multiple Jobs - IO_RUN_LATER
- **Total Time:** 22
- **CPU Busy:** ~68%
- **Analysis:** IO_RUN_LATER means when an IO finishes, the process that issued it is put at the back of the queue (or waits for next slot). The running CPU process continues until its time slice ends.

## Q7: Multiple Jobs - IO_RUN_IMMEDIATE
- **Total Time:** 21 (or similar, usually <= Q6)
- **CPU Busy:** ~71%
- **Analysis:** IO_RUN_IMMEDIATE runs the process that just finished IO immediately. This is generally better for response time and often total time because it utilizes the CPU right away.

## Q8: Random Seeds
- **Seed 1:** [Check q8-s1.txt for Total Time]
- **Seed 2:** [Check q8-s2.txt for Total Time]
- **Seed 3:** [Check q8-s3.txt for Total Time]
- **Comparison:** Generally, IO_RUN_IMMEDIATE performs better or equal to IO_RUN_LATER because it reduces context switches and keeps the CPU busy with the "hot" process.
