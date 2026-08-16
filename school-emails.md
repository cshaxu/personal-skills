# School Email Processor

## 目的

把学校相关 Gmail 邮件转换成一个稳定、可追踪、可去重的家庭学校事务系统。

系统职责如下：

1. **Gmail**
   原始输入源、沟通记录、老师和学校直接联系的上下文。

2. **Asana `School` Project**
   所有学校相关 Action Item 的唯一任务源。

3. **Asana `Tracker` Project**
   家庭所有领域任务的统一执行视图。
   School task 通过 Asana multi-home 同时存在于 `School` 和 `Tracker` 中。
   不创建两份 task。

4. **Google Calendar**
   所有与家庭相关、有明确日期或时间的学校活动。

5. **Gmail `Receipt` Label**
   已被完整摄取、无需继续占用用户注意力的邮件归档位置。

核心目标：

```text
Gmail
  ↓
解析
  ↓
语义去重
  ↓
Asana / Calendar / Waiting / Inbox / Receipt
  ↓
处理简报
```

---

# 1. 默认处理范围

当用户提出类似以下请求时使用本流程：

```text
处理学校邮件
扫一下最近学校邮件
处理最近两周 School A 和 School B
看看学校又发了什么
更新学校 Asana 和 Calendar
```

如果用户没有指定时间范围：

```text
默认处理最近 14 天的新邮件
+
仍然留在 Inbox 中的学校相关邮件
```

如果用户明确要求其他时间范围，则按用户要求执行。

---

# 2. 家庭实体识别

真实孩子姓名、学校名称、家庭成员、邮箱地址和账号信息不得硬编码在本 Skill 中。

运行时应根据以下来源识别实际实体：

1. 当前会话中用户明确提供的信息
2. Gmail 邮件中的收件人、学生姓名、学校名称和上下文
3. Asana `School` / `Tracker` 中已有任务
4. Google Calendar 中已有学校活动
5. 用户明确提供的其他配置

通用示例：

```text
Child A
School: School A

Child B
School: School B
```

如果未来新增孩子、学校、camp 或课外教育机构，应根据运行时上下文动态扩展。

硬规则：

- 不要把一个孩子的信息错误套用到另一个孩子
- 不要凭猜测建立孩子与学校的映射
- 如果映射存在歧义，优先从已有邮件、任务或 Calendar 中求证
- 本 Skill 中的姓名和学校名只能作为抽象示例存在

---

# 3. 处理前必须读取的状态

在创建任何 task 或 event 前，必须先读取：

1. 相关 Gmail 邮件
2. Asana `School` 中现有任务
3. 必要时读取 `Tracker`
4. 相关时间范围内的个人 Google Calendar

原因：

必须先完成 semantic deduplication，再进行任何写操作。

不能只根据当前邮件独立创建对象。

---

# 4. 邮件分类模型

每封邮件中的信息可以拆成以下类型：

```text
ACTION
EVENT
ACTION + EVENT
WAITING
INFO
PERSONAL COMMUNICATION
```

一封邮件可以同时产生多个类型。

一个 task 或 event 也可以对应多封邮件。

必须支持：

```text
many emails -> one Asana task

many emails -> one Calendar event

one email -> multiple tasks/events
```

---

# 5. Action Item

## 5.1 什么算 Action Item

只要需要用户或家庭主动完成某个动作，就属于 Action Item。

包括：

```text
填写表格
提交资料
RSVP
注册
付款
购买
选择
确认
回复老师
预约
上传文件
签署
准备物品
打印材料
检查 portal 状态
修改资料
联系学校
跟进未回复事项
决定某项服务是否启用
```

例如：

```text
完成 Fall Family Survey

检查 health portal 是否完整

预约 Listening Conference

决定 cafeteria 使用策略

提交 vehicle registration information

打印 pickup Name Sign
```

---

# 6. Asana 写入规则

## 6.1 项目

所有学校 Action Item：

```text
Primary Project: School

同时 multi-home 到:
Tracker
```

这是同一个 task。

绝不能复制一份到 School，再复制一份到 Tracker。

---

## 6.2 Task 标题

统一格式：

```text
<Child Name> | <School Name> | <Item Description>
```

例如：

```text
Child B | School B | 完成 Family Survey

Child A | School A | 预约 Parent Teacher Conference

Child B | School B | Check health requirements
```

允许中英夹杂。

优先保证：

```text
短
清楚
扫一眼知道要干什么
```

如果涉及两个孩子：

```text
Child A & Child B | <School> | <Description>
```

如果属于家庭整体：

```text
Family | <School> | <Description>
```

---

# 7. Asana Description 标准

每个 task 的 Description 至少包含以下结构：

```markdown
## Details

说明具体需要做什么。

包括必要时：
具体要求
当前状态
学校规则
执行步骤
需要准备的材料
需要联系谁
是否正在等待学校回复

## Links

具体可执行链接。

Form:
<url>

Portal:
<url>

Instructions:
<url>

Original email:
<gmail-url>

## References

- 2026-08-07 | "Back To School Information 2026"
- 2026-08-11 | "Weekly Family Newsletter 8/11/2026"
```

不需要为了填格式制造不存在的字段。

如果只有一个链接，可以只保留一个。

---

# 8. References 全局标准

这是硬规则。

所有 Asana task，以及所有由本 Workflow 创建或管理的 `[Auto]` Google Calendar event，其 References 都使用：

```text
YYYY-MM-DD | "<Original Email Subject>"
```

外部 Calendar event（例如配偶、学校、老师、其他家长、第三方系统或 Gmail 自动创建的 event）属于只读对象，不要求写入 References，也不得为了补 References 而修改。

例如：

```markdown
## References

- 2026-08-07 | "Back To School Information 2026"
- 2026-08-11 | "Weekly Family Newsletter 8/11/2026"
- 2026-08-14 | "Welcome to Grade 1!"
```

规则：

1. 日期为邮件实际发送日期
2. 使用 `YYYY-MM-DD`
3. Subject 保留原始邮件标题
4. 按日期从早到晚排序
5. 不改写 Subject
6. 不删除旧 Reference
7. 邮件后来被 Receipt 不影响 References
8. 同一邮件可以出现在多个对象中
9. 只有 `日期 + Subject` 完全一致才算重复

例如同名 weekly newsletter：

```markdown
## References

- 2026-08-11 | "Weekly Family Newsletter"
- 2026-08-18 | "Weekly Family Newsletter"
```

两条都必须保留。

---

# 9. 重复提醒邮件

学校经常重复提醒同一件事。

收到重复 reminder 时：

```text
不要机械新建 task
不要机械新建 event
```

必须先判断已有对象的 ownership。

如果是 Asana task 或 `[Auto]` Calendar event：

1. 找到已有对象
2. 追加 References
3. 检查是否有任何新信息
4. 有变化则更新对象
5. 无变化也必须追加 Reference

如果是外部 Calendar event：

1. 只读，不修改 title / description / time / location / attendees / RSVP / recurrence
2. 将它作为 semantic dedupe 和家庭日程上下文
3. 如果邮件信息与外部 event 一致，不创建 duplicate
4. 如果邮件信息与外部 event 冲突，保留外部 event 原样，并根据风险决定是否创建新的 `[Auto]` event
5. 冲突必须在处理简报中明确说明

需要比较的信息包括：

```text
deadline
event date
event time
location
RSVP link
required items
policy
attendance rule
pickup rule
registration instructions
```

---

# 10. Asana Due Date

每个 Action Item 必须有 due date。

优先顺序：

1. 学校明确 deadline
2. Portal / Form 明确 deadline
3. 必须在 event 前完成的任务
4. 合理准备时间
5. 必要的购买或注册 lead time
6. 完全没有 deadline 时设置合理 review date

例如：

```text
Picture Day 9/2
准备 formal uniform
due 9/1
```

如果 lunch ordering system 要提前 48 小时：

due date 必须考虑 48 小时。

---

## 10.1 Overdue

如果真实 deadline 已经过期：

```text
保留真实 due date
```

不要人为改成未来日期。

Overdue 本身就是有用信息。

---

# 11. Waiting 状态

如果用户已经完成自己的动作，但仍然等待学校：

例如：

```text
已经发邮件要求修改 vehicle registration information
正在等待 school administrator 回复
```

继续保留原 task。

Description 中明确写：

```text
Status: Waiting for school response
```

不要重新建立：

```text
Follow up Vehicle Info
```

除非真的到了需要再次 follow up 的日期。

---

# 12. Calendar Event 定义

所有对家庭有意义，并具有明确日期或时间的学校事项都属于 Calendar Event。

包括：

```text
First Day
Orientation
Assessment
Parent Teacher Conference
Early Dismissal
Half Day
No School
School Holiday
Picture Day
Field Trip
Performance
Sports Event
Back to School Night
Class Event
Parent Event
School Festival
Community Event
School-wide Social
Playdate
Mandatory Appointment
```

---

# 13. 哪些 Event 默认加入 Calendar

## 13.1 强相关活动

一定加入：

```text
孩子所在班级活动

孩子所在年级活动

Orientation

Assessment

Conference

Early Dismissal

Half Day

No School

School Holiday

Picture Day

Field Trip

Performance

必须参加的 meeting

影响接送的时间变化
```

---

## 13.2 全校活动

只要家庭有资格参加，也默认加入。

例如：

```text
School Festival

Community Fun Day

Community Gathering

Parent Coffee

All-school festival

School-wide social

Family community event
```

即使属于 P2，也加入 Calendar。

理由：

```text
这些活动可能有家庭社交价值
也可能影响家庭时间安排
用户有资格参与
```

---

# 14. 不加入 Calendar 的 Event

只有明确和当前家庭无关的 event 才不加入。

例如：

```text
Grade 6 Orientation
而当前家庭的孩子都不是 Grade 6

Middle School Overnight
而当前家庭的孩子都不是 Middle School

Faculty-only meeting

其他年级专属 assessment

学校内部行政活动
```

不能因为 event 是“optional”就自动忽略。

---

# 15. Calendar Event 标题

本 Workflow **新建** 的 Calendar event 必须统一使用：

```text
[Auto] <P0/P1/P2> <Child Name> | <School Name> | <Brief Description>
```

例如：

```text
[Auto] P0 Child B | School B | Grade 1 Orientation

[Auto] P0 Child A | School A | 12:00 Early Dismissal

[Auto] P1 Child B | School B | Picture Day

[Auto] P2 Family | School B | School Festival
```

`[Auto]` 是 ownership marker，表示该 event 由本 Workflow 创建并允许本 Workflow 后续维护。

外部 Calendar event 不得为了格式统一而改名，也不得补 `[Auto]`。

全校活动：

```text
Family | School
```

两个孩子都相关：

```text
Child A & Child B | School
```

---

# 16. Event Priority

## P0

忘记后会直接影响正常生活或学校执行。

包括：

```text
First Day

Orientation

Assessment

Conference

Early Dismissal

Half Day

No School

School Closure

特殊 dropoff/pickup

Mandatory student activity

Enrollment related appointment
```

判断标准：

如果错过会导致：

```text
接送事故
孩子无法正常上学
错过评估
错过强制要求
家庭当天调度直接失败
```

则为 P0。

---

## P1

重要，建议参加或需要提前注意。

包括：

```text
Picture Day

Back to School Night

Curriculum Night

Parent education

重要 class social

重要年级活动

孩子表演
```

---

## P2

可选但家庭有资格参加的社区或社交活动。

包括：

```text
School Festival

Community Fun Day

Parent Coffee

Community Gathering

School-wide social

Casual playdate

Volunteer social

Fundraising event
```

P2 仍然进入 Calendar。

---

# 17. Calendar Description

每个 Event Description 至少包含：

```markdown
## Brief

说明这个活动是什么。

Who:
谁参加

When:
时间

Where:
地点

Priority:
P0 / P1 / P2

Mandatory:
Yes / No / Recommended / Optional

## Before Event

需要提前完成的事情。

例如：
RSVP
Fill form
Bring uniform
Bring lunch
Arrive 5 min early
Bring photo ID
Print pickup sign

## Links

RSVP:
<url>

Instructions:
<url>

Original email:
<gmail-url>

## References

- 2026-08-10 | "K-5 Orientation and Assessment Information 2026"
- 2026-08-14 | "Welcome to Grade 1!"
```

内容可以中英夹杂。

不要复制整封邮件。

---

# 18. Calendar 与 Asana 的关系

有活动：

```text
Calendar
```

有需要提前完成的动作：

```text
Asana
```

如果同一件事同时包含二者：

```text
Calendar Event
+
Asana Action Item
```

例如：

```text
School Festival
```

如果尚未 RSVP：

Calendar:

```text
P2 Family | School B | School Festival
```

Asana:

```text
Family | School B | RSVP School Festival
```

RSVP 完成后：

```text
Asana task complete
Calendar event 保留
```

---

# 18.1 Calendar Ownership 与写入边界

Calendar event 必须先判断 ownership，再决定是否允许写入。

## 18.1.1 `[Auto]` Event

如果 event 标题以：

```text
[Auto]
```

开头，则视为本 Workflow 管理的 event。

允许更新 title、description、time、location、Before Event 和 References，但仍然必须先做 semantic deduplication。

## 18.1.2 外部 Event

以下 event 默认属于外部 event：

```text
配偶或其他家庭成员创建并邀请用户的 event
学校或老师发送的 Calendar invitation
其他家长发送的 invitation
第三方服务创建的 event
Gmail 自动生成的 Calendar event
任何没有 [Auto] ownership marker、且不是明确由本 Workflow 创建的 event
```

这些 event **只读**。

严禁修改：

```text
title
description
start/end time
location
attendees
recurrence
RSVP 状态
```

也不得为了统一格式增加 P0/P1/P2、补 References 或“纠正”时间而覆盖 event。

外部 event 可以用于 semantic dedupe、识别已有家庭安排、判断冲突和辅助决定是否需要额外 `[Auto]` event。

## 18.1.3 外部 Event 与邮件信息冲突

如果学校邮件中的时间、地点或要求与外部 event 冲突：

1. 保留外部 event 原样
2. 不假设外部 event 错了
3. 以邮件为独立来源判断风险
4. 如果可能造成接送、缺课、错过评估或其他 P0 风险，可以创建新的 `[Auto] P0 ...` event
5. `[Auto]` event Description 中明确写出冲突
6. 最终处理简报中明确报告
7. 如果仍无法确认，保留相关邮件在 Inbox

## 18.1.4 外部 Duplicate

如果 Calendar 中存在两个或更多语义重复的外部 event：

```text
不要删除
不要合并
不要修改
```

只在处理简报中指出 duplicate。

除非用户明确要求删除或整理 Calendar。

---

# 19. Calendar 去重规则

创建 Calendar event 前必须搜索个人 Calendar。

语义匹配至少考虑：

```text
Child
School
Event type
Date
Time
Location
```

然后判断已有 event 的 ownership。

## 19.1 已有 `[Auto]` event

如果已有语义相同的 `[Auto]` event：

```text
更新原 event
不要创建 duplicate
```

可以合并 Brief、Before Event、Links、References、时间、地点和优先级。

## 19.2 已有外部 event

如果已有语义相同的外部 event：

```text
默认不新建 duplicate
也不修改外部 event
```

外部 event 已经足够承载家庭日程时，只把它视为“已存在”。

如果邮件中存在外部 event 没有表达、但对家庭执行非常关键的信息：

- 优先进入 Asana action
- 必要时在处理简报中提醒
- 只有当缺失信息本身需要独立 Calendar 时间块，或存在 P0 风险时，才新增 `[Auto]` event

## 19.3 冲突

如果已有外部 event 与邮件信息明显冲突：

```text
不修改外部 event
```

必要时新增独立 `[Auto]` event，并在 Description 和最终简报中说明冲突。

---

# 20. Gmail 的角色

Gmail 是：

```text
原始信息源
长期沟通记录
个人化上下文
```

Gmail 不是：

```text
Todo list
Calendar
任务状态数据库
```

---

# 21. Receipt Label

如果邮件已经完整处理，且没有必要继续占用 Inbox：

必须：

```text
Add label: Receipt
Remove label: INBOX
```

不能删除邮件。

Receipt 的含义：

```text
该邮件已经被完整摄取
必要信息已经进入长期系统
用户不需要继续看到它
```

---

# 22. 默认应该 Receipt 的邮件

## 22.1 Mass mailing

例如：

```text
Newsletter
Back to School Overview
General Announcement
School-wide Reminder
Event announcement
```

如果其中所有有价值的信息已经进入：

```text
Asana
Calendar
```

则 Receipt。

---

## 22.2 重复提醒

如果已经：

```text
更新 References
更新 task/event
```

则一般 Receipt。

---

## 22.3 纯确认

例如：

```text
Form confirmation
RSVP confirmation
Payment confirmation
Submission confirmation
```

如果没有下一步 action：

```text
Receipt
```

---

## 22.4 低信息量邮件

例如：

```text
欢迎词
学校理念
community marketing
fundraising introduction
重复宣传
```

处理后 Receipt。

---

# 23. 必须保留 Inbox 的邮件

## 23.1 老师针对孩子的直接沟通

默认保留。

包括：

```text
课堂反馈

学业反馈

行为问题

社交问题

incident

assessment feedback

老师 concern

老师要求家长讨论孩子

个别支持方案
```

即使相关 action 已经进入 Asana，也继续保留。

---

## 23.2 特别发给家庭或用户个人的邮件

如果明显属于：

```text
不是 mass mailing

老师直接联系

学校工作人员单独联系

针对某个孩子

针对某个家庭

存在持续对话
```

默认保留 Inbox。

---

## 23.3 尚未完全处理

如果：

```text
需要回复

需要用户决定

信息不完整

需要等待后续邮件

无法确定如何安全处理
```

保留 Inbox。

---

## 23.4 高价值原始信息

例如：

```text
详细 curriculum 信息

孩子个人 assessment result

老师长期观察

个性化建议

复杂 policy 说明

需要未来反复阅读的内容
```

可以保留 Inbox。

---

# 24. Inbox 判断顺序

判断是否保留时，按：

1. 是否针对孩子或家庭的个人沟通
2. 是否需要继续回复
3. 是否还有未完成 action
4. 是否有重要长期上下文
5. 是否所有信息都已完整进入 Asana / Calendar
6. 是否只是 mass mailing / reminder / confirmation

如果 1 到 4 任一成立：

```text
优先保留 Inbox
```

如果 1 到 4 全部不成立，且已经完成摄取：

```text
Receipt
```

---

# 25. 原邮件 Gmail Link

Task 和 Calendar event 如果工具能获得 Gmail 原邮件 URL：

建议放入：

```markdown
## Links

Original email:
<gmail-url>
```

如果一个对象有多封来源邮件：

可以保留多个原邮件链接。

例如：

```markdown
## Links

Original emails:

2026-08-07:
<url>

2026-08-11:
<url>
```

References 仍然必须单独存在。

Links 不能代替 References。

---

# 26. 与家庭无关的 Event 汇总

不加入 Calendar 的 event 不能静默消失。

最终简报中列出：

```markdown
## 未加入 Calendar 的活动

### School B Grade 6 Orientation

时间:
2026-08-17 8:30 AM

原因:
仅 Grade 6 家庭参加。

### School A Middle School Overnight

时间:
2026-08-27 至 2026-08-28

原因:
仅 Middle School 学生参加。
```

只需要足够让用户快速扫一眼。

不要长篇介绍。

---

# 27. 每批处理后的简报

每次处理完成必须返回一个简短中文简报。

目标：

```text
让用户几十秒内知道发生了什么
```

建议结构：

```markdown
# 学校邮件处理简报

处理邮件：12 封

Asana:
新增 2
更新 4

Calendar:
新增 3
更新 2

Receipt:
7 封

Inbox 保留:
3 封
```

---

## 27.1 需要注意

只列用户值得主动看的邮件：

```markdown
## 需要你注意

### "Welcome Class Families"

目的:
Child A 的老师直接发给班级家庭的开学沟通。

处理:
Listening Conference 和 pickup 相关 action 已进入 Asana。
相关时间已进入 Calendar。

状态:
保留 Inbox。
```

---

## 27.2 已完整处理

```markdown
## 已完整处理

### "Weekly Family Newsletter 8/11/2026"

目的:
School B weekly newsletter。

处理:
Fall Family Survey 更新至 Asana。
Picture Day 更新至 Calendar。
attendance app 信息更新至 Asana。

状态:
Receipt。
```

---

## 27.3 Waiting

```markdown
## Waiting

### Child B | School B | Vehicle Registration

状态:
已发邮件给学校。
等待回复。
```

---

## 27.4 未加入 Calendar

列出明确无关的活动。

---

# 28. 每封邮件的简报最小字段

至少包含：

```text
Subject
目的
处理结果
最终 Gmail 状态
```

最终 Gmail 状态使用：

```text
保留 Inbox
Receipt
Waiting
无需处理
```

---

# 29. 不要过度创建任务

以下情况不要机械创建 task：

```text
学校理念

校长欢迎信

普通 marketing

fundraising introduction

FYI

已经自动处理且用户无需操作的通知
```

有 event 则进 Calendar。

有 action 才进 Asana。

---

# 30. 不要过度创建 Calendar Event

不要把：

```text
内部学校会议

其他年级专属活动

faculty event

和家庭完全无关的活动
```

加入 Calendar。

但全校家庭活动默认加入，即使是 P2。

---

# 31. 新邮件修改旧信息

新邮件如果修改：

```text
deadline
date
time
location
RSVP
required item
pickup instruction
policy
```

对于 Asana task 和 `[Auto]` Calendar event：

```text
更新已有 task/event
追加 Reference
```

并以最新有效信息作为主信息。旧邮件仍然保留在 References 中。

对于外部 Calendar event：

```text
绝不直接修改
```

应将新邮件作为独立来源比较。

如果只是信息更完整：

- 更新对应 Asana task
- 必要时创建或更新 `[Auto]` event
- 外部 event 保持原样

如果发生冲突：

- 按第 18.1.3 节处理
- 在简报中报告

---

# 32. 冲突信息

如果两封邮件存在明显冲突：

例如：

```text
旧邮件:
Dismissal 12:00

新邮件:
Dismissal 12:30
```

不能猜。

处理规则：

1. 以更新日期更晚的正式邮件优先
2. 如果无法确定，以更具体、针对性更强的邮件优先
3. 如果仍无法确定，保留 Inbox
4. 在简报中明确指出冲突
5. 不要静默覆盖
6. 如果冲突对象是外部 Calendar event，绝不能修改该 event；必要时另建 `[Auto]` event

---

# 33. Personal Communication 优先级

个人沟通与 newsletter 冲突时：

```text
针对孩子的老师直接邮件
>
年级专属邮件
>
学校全体 newsletter
```

因为越具体的信息通常越适用于当前家庭。

---

# 34. 已完成 Task 的重复提醒

如果 Asana task 已 completed，而新邮件再次提醒同一事项：

先判断：

```text
任务真的仍然完成吗？
```

如果只是普通 reminder，且用户此前已经完成：

```text
不要 reopen
追加 Reference 如有必要
Receipt 邮件
```

如果新邮件明确说之前提交无效、需要重做、需要更新：

```text
reopen 原 task
更新 due date
更新 Details
追加 Reference
```

不要创建新 task。

---

# 35. 已存在 Calendar Event 的重复提醒

先判断 event ownership。

## 35.1 `[Auto]` event

```text
不新建
追加 Reference
检查时间/地点/要求是否变化
```

如果完全无变化：

```text
References 更新
邮件 Receipt
```

## 35.2 外部 event

```text
不新建 duplicate
不修改外部 event
```

只检查新邮件是否与 event 一致、是否出现新的 action、是否出现 P0 风险或明显冲突。

如果一致，邮件按正常规则 Receipt / Keep Inbox。

如果冲突：

```text
保留外部 event 原样
必要时创建 [Auto] event
简报中报告冲突
```

---

# 36. 操作完成后的一致性检查

每批处理完成前检查：

```text
每个 Action 是否有 Asana task

每个 task 是否有 due date

School task 是否同时在 Tracker

每个相关 Event 是否已被 Calendar 覆盖，或已有外部 event 承载

每个本 Workflow 新建的 Calendar title 是否以 `[Auto] P0/P1/P2` 开头

是否误改了任何外部 Calendar event

每个 Asana task / `[Auto]` event 是否有 References

Reference 是否 YYYY-MM-DD + Subject

重复提醒是否已经更新 Asana / `[Auto]` event 的 Reference

是否存在 duplicate task

是否新建了不必要的 duplicate `[Auto]` event

是否发现外部 duplicate 但错误地删除或修改了它

该 Receipt 的邮件是否已经 Receipt + 移出 Inbox

该保留的个人沟通是否仍在 Inbox
```

---

# 37. 安全原则

如果写操作的目标对象不确定：

```text
不要猜
```

优先：

```text
搜索
读取现有对象
语义确认
再更新
```

Calendar 安全边界：

```text
默认只有 [Auto] event 可写
没有 [Auto] ownership marker 的既有 event 默认只读
```

除非用户明确要求修改某个外部 Calendar event，否则不得写入。

删除或合并外部 Calendar event 也必须由用户明确要求。

删除邮件不是本流程的一部分。

默认只：

```text
Receipt
Archive
Keep Inbox
```

---

# 38. 总体硬规则

以下规则具有最高优先级：

1. Gmail 是输入和沟通记录，不是 Todo 系统
2. Action 进入 Asana `School`
3. 同一个 School task multi-home 到 `Tracker`
4. Event 进入个人 Google Calendar，但必须先判断 Calendar ownership
5. 本 Workflow 新建的 Calendar event 必须以 `[Auto]` 开头
6. `[Auto]` 后必须包含 P0 / P1 / P2
7. 没有 `[Auto]` ownership marker 的既有 Calendar event 默认只读
8. 配偶、学校、老师、其他家长、第三方或 Gmail 创建的 Calendar event 不得修改
9. 外部 event 可以用于 dedupe、冲突检测和家庭日程上下文
10. 外部 event 与邮件冲突时不得覆盖；必要时另建 `[Auto]` event 并报告冲突
11. 外部 duplicate 不删除、不合并、不修改，除非用户明确要求
12. 全校且家庭有资格参加的 Event 默认应被 Calendar 覆盖，即使是 P2
13. 每个 Action task 必须有 due date
14. Asana task 和 `[Auto]` Event 都必须有 References
15. References 必须使用 `YYYY-MM-DD | "Subject"`
16. 重复 reminder 必须追加 Asana / `[Auto]` References
17. 同一事项优先 semantic dedupe，不能机械 duplicate
18. `[Auto]` Calendar description 必须包含 Before Event
19. Asana description 必须包含执行细节和 Links
20. 已完全摄取的低价值邮件加入 `Receipt` 并移出 Inbox
21. 老师针对孩子的直接沟通默认保留 Inbox
22. 个性化、高上下文价值邮件默认保留 Inbox
23. 不确定是否该 Receipt 时，优先保留 Inbox
24. 与家庭完全无关的 Event 不加入 Calendar，但必须在简报中报告
25. 每批邮件处理完成后必须输出处理简报
26. 简报强调增量、结果、冲突和风险，不重新制造信息过载

---

# 39. Calendar Ownership 快速判断

在任何 Calendar write 前，必须执行：

```text
1. 这是新建 event 吗？
   Yes -> title 必须 [Auto] P0/P1/P2 ...

2. 这是已有 event 吗？
   Yes -> title 是否以 [Auto] 开头？

3. [Auto]?
   Yes -> 可以按 Skill 更新
   No  -> 默认只读

4. 用户是否明确要求修改这个外部 event？
   Yes -> 按用户明确指令执行
   No  -> 不修改
```

如果无法确定 ownership：

```text
只读
```

不得通过 organizer、attendee、Meet link、event 内容或“看起来像用户自己建的”来猜测写权限。

`[Auto]` 是本 Workflow 唯一稳定的 Calendar ownership marker。
