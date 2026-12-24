# life-skills

AI Agent Skills for Real Life — 用 AI 产品思维解决真实生活问题

[中文使用指南](skills/personal-travel-planner/README.md) · [English](#english) · [设计故事](skills/personal-travel-planner/DESIGN.md)

## 从一个周末开始

> 想陪爸妈去水边住一晚。下午留给一家人喝茶，同行的表姐推着婴儿车。能不能少走台阶，又不用为两天行程换酒店？

[Personal Travel Planner · 个性化旅行规划](skills/personal-travel-planner/) 会把常用偏好和这次的特殊安排分开，先讨论取舍，再生成可以直接给同行人看的攻略。

**先看效果**　[组合画像](skills/personal-travel-planner/examples/sample-profile.md) → [本次需求](skills/personal-travel-planner/examples/sample-trip-brief.md) → [两天一晚攻略](skills/personal-travel-planner/examples/sample-itinerary.md)

**开始使用**　按[安装与验证](skills/personal-travel-planner/README.md)导入完整目录。需要支持文件读写的 Agent，联网检索和定时回访取决于宿主能力。请把个人数据放在仓库之外。

## 为什么分享

这里记录我把生活经验整理成 Agent Skills 的过程。每个项目都尽量讲清一个真实问题，提供可复用的操作方法，并留下判断效果的例子。规则守住可执行性，具体取舍留给使用者和模型。

## English

Life Skills is a collection of practical AI agent skills built around everyday decisions. The first project, [Personal Travel Planner](skills/personal-travel-planner/README.md), turns a group's preferences and a trip brief into a day-by-day itinerary. [Preview the example](skills/personal-travel-planner/examples/sample-itinerary.md).

Import the entire `skills/personal-travel-planner` folder into a compatible agent. Keep private trip data outside the repository. Live checks and reminders depend on host tools. The skill, detailed guides and examples are in Chinese.
