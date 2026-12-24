# Life Skills｜用 AI 产品思维解决真实生活问题

我是一名 AI 产品经理。工作之外，我也常给家人做旅行攻略。这个仓库用来分享我在生活里反复用过、又整理成 AI 助手可以照着做的方法。

这里的 **Skill** 是一套可以交给 AI 助手的工作说明，里面有提问方法、判断依据、检查清单和输出模板。装好以后，你可以直接说自己的需求，不用每次从头写一大段提示词。

[第一个 Skill](#personal-travel-planner) · [七年实践笔记](skills/personal-travel-planner/DESIGN.md) · [English](#english)

## Personal Travel Planner

**给父母做了七年旅行攻略，我最想让 AI 学会的是出发前先问对问题。**

2022 年，我给爸妈安排了一趟福建、潮汕之旅。8 晚住了 6 家酒店。因为前面已经安排了平潭岛，我觉得南澳岛住一晚就够了。回来后他们说，南澳岛舒服得多，偏偏那里没玩够。

后来我开始把“去过哪些地方”和“在哪儿愿意多住一晚”分开记。也把选目的地、比较交通、安排住宿和核对每天行程的方法，整理成了这个旅行规划 Skill。

| 第一次了解这个项目 | 从这里开始 |
|---|---|
| 它能做什么？ | 从选目的地到调整某一天，最后生成一份同行人能直接照着走的[旅行攻略](skills/personal-travel-planner/examples/sample-itinerary.md)。 |
| 适合谁？ | 自己做自由行攻略，或常给父母、伴侣、孩子、朋友安排行程的人。无需编程。 |
| 为什么值得用？ | 它能分开记住不同同行人的偏好。换一组人出行，选酒店、排景点的依据也跟着变。 |
| 什么时候用？ | 还没想好去哪儿、已经买好票要排路线、途中需要改计划，或回来想记下经验时。 |
| 在哪里用？ | 支持读取 Skill 文件夹和保存私人文件的 AI 助手里。GitHub 提供文件，实际规划在你的助手中完成。 |
| 怎么开始？ | [安装并试用](skills/personal-travel-planner/README.md)，或先看[一份需求](skills/personal-travel-planner/examples/sample-trip-brief.md)怎样变成[两天一晚的安排](skills/personal-travel-planner/examples/sample-itinerary.md)。 |

> 可以先试这一句：“想带爸妈出去玩五天。他们愿意多住一晚，也不想天天收拾行李。先帮我看看住一个地方还是分两处住更合适。”

如果你好奇我怎样把两三个周末的手工整理缩短到半天，以及哪些信息我至今还会自己查，欢迎读[《给爸妈做了七年攻略，我是怎么一步步把工作交给 AI 的》](skills/personal-travel-planner/DESIGN.md)。

## English

Life Skills collects practical workflows I use outside my work as an AI product manager. A skill gives your AI assistant reusable instructions, checklists and templates.

[Personal Travel Planner](skills/personal-travel-planner/README.md) grew out of seven years of planning trips for my parents. It helps you compare routes, remember different groups’ preferences and prepare a [day-by-day itinerary](skills/personal-travel-planner/examples/sample-itinerary.md). Import the full `skills/personal-travel-planner` folder into a compatible agent. Keep personal files outside the repository. The guides, examples and skill instructions are in Chinese.
