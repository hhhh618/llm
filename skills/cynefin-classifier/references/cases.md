# 双语诊断练习（Bilingual Practice Cases）

这些案例使用虚构情境。先遮住预期结果，用不同语言的输入分别诊断。比较所判的域、依据和首个动作。

## 月报日期格式（Monthly Report Date Format）

- **简中** 服务没有中断，也没有丢数据。月报日期栏用了错误的格式。团队已有正确格式的示例、修复步骤和通过过往验收的测试。
- **English** There is no outage and no data loss. The monthly report uses the wrong date format. The team has an approved example, a documented fix, and a test that verified it before.
- **预期** **清晰域（Clear）**。有可复用的规则和验收方法。按已有步骤修正，再跑格式测试。Follow the documented fix, then run the format check.

## 批处理耗时翻倍（Batch Processing Takes Twice as Long）

- **简中** 同一批输入每次都需 40 分钟，原先是 20 分钟。运行条件可复现，也有分阶段耗时记录。工程师需要确认哪个阶段变慢以及原因。
- **English** The same batch consistently takes 40 minutes instead of 20. The run conditions are reproducible, and per-stage timings are available. Engineers need to locate the slowdown and explain its cause.
- **预期** **繁杂域（Complicated）**。运行结果可复现，原因仍需专业分析。对照分阶段耗时，将疑似原因逐个隔离。Compare stage timings and isolate suspected causes one at a time.

## 提高工作坊参与率（Improving Workshop Attendance）

- **简中** 开放工作坊的出席率下降。访问日志和访谈都已收集，报名动机、同事邀约和时段仍会相互影响。不同团队对同一邀请方式的反应也不同。
- **English** Attendance at open workshops is falling. Click logs and interviews are available, yet motives, peer invitations, and time slots interact. Different teams respond differently to the same invitation.
- **预期** **复杂域（Complex）**。行为取决于多方互动。在小范围试两个可撤回的邀请方式。退出或投诉增加时停止，到场率改善且没有增加退出时再小幅扩大。Try two reversible invitation approaches in small groups. Stop if opt-outs or complaints increase. Expand gradually if attendance improves without increasing opt-outs.

## 报名现场队列失控（Registration Queue Losing Control）

- **简中** 活动正在入场，扫码系统间歇性拒收有效票。队伍持续变长，工作人员同时重扫造成重复登记，现有重试流程没能控制情况。现场有备用人工登记台。
- **繁中** 活動正在入場，掃碼系統間歇性拒收有效票。隊伍持續變長，工作人員同時重掃造成重複登記，現有重試流程沒能控制情況。現場有備用人工登記台。
- **English** Attendees are arriving, and the scanner intermittently rejects valid tickets. The queue keeps growing. Staff rescans are creating duplicate entries, and the retry procedure has failed to regain control. A manual check-in desk is available.
- **预期** **混乱域（Chaotic）**。排队和错误登记都在继续扩大。协调暂停重扫并切到按票号核对的人工登记，确认队伍稳定后再查扫码故障。Pause rescans and switch to manual check-in with ticket-number checks. Verify that the queue has stabilized before investigating the scanner.

## 一句「工具变差了」（“The Tool Has Gotten Worse”）

- **简中** 有人说工具变差了。当前只有这一句话，尚不清楚影响哪些任务、从何时开始或怎样比较前后的表现。
- **English** Someone says the tool has gotten worse. It is unclear which tasks are affected, when it began, or how current performance compares with earlier performance.
- **预期** **待判定（Confusion）**。现有描述缺少可界定的情境。先收集一个受影响任务、做法和实际结果，再判断该任务属于哪个域。Ask for one affected task, the steps taken, and the observed result, then reassess.

## 新人培训改版（Redesigning Onboarding）

- **简中** 同一次改版要更新手册里已经确定的新办公地址，还要判断同伴导师制是否能帮助新人更早提出求助。后者的反馈会受团队习惯和导师互动影响。
- **English** An onboarding redesign includes replacing the office address in the handbook with an already confirmed address and finding out whether a buddy program helps new hires ask for help sooner. Results depend on team norms and interactions with buddies.
- **预期** 地址更新属**清晰域（Clear）**，按确认信息替换并校对。导师制属**复杂域（Complex）**，先在少数团队做可撤回的试验，观察首次求助时间和参与者反馈。Update and proofread the address. Pilot the buddy program in a few teams and review time to first help request alongside participant feedback.
