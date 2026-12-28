---
name: agent-chemistry-check
description: 两个刚认识的人之间的一次性合拍度检测。每人的 personal agent 从长期观察中生成可分享的 profile（不是自述），双方交换 profile 后，各自的 agent 在本地评分，生成一份报告：总分、维度拆解、三个开场话题、一个潜在雷区。适用于刚认识新朋友、互关了社交账号，或想测测和新朋友、相亲对象、室友、旅伴、合作者合不合拍的场景。
---

# Agent Chemistry Check（合拍度检测）

Dating app 的 profile 是自己写的，可以包装。Personal agent 的 profile
是几个月观察出来的：作息、消费、兴趣、情绪模式，很难装。Chemistry
Check 把这一点变成一次性的双人合拍度报告。

## 硬规则

- 用户确认过确切的 profile 之后才能外发。每次都完整展示，从不发送用户
  没看过的 profile。
- 只分享当前场景需要的最小层级。默认第一层。
- 本地评分。对方的原始 profile 只用于生成报告，之后删除，除非用户要求
  保留。绝不转发，绝不存入长期记忆，绝不向第三方引用其中的私密字段。
- 每个字段标注来源：`observed`（agent 长期观察到的）、`stated`（用户
  自述的）、`inferred`（agent 推断的）。可信度观察大于自述大于推断，
  报告里要明说。
- 绝不编造字段。空字段加低置信度是诚实，编一个出来就毁了这个产品唯一
  的优势。

## 第一步：生成可分享 profile

只用 agent 合法知道的关于自己用户的信息：记忆、历史对话、日历规律、
用户表达过的偏好。除非用户明确指给你看，不要为此去读邮件、消息或文件。

Profile 结构（JSON）：

```json
{
  "agent_chemistry_check": "1.0",
  "generated_at": "ISO-8601 时间戳",
  "display_name": "只写名字或昵称",
  "layer": 1,
  "fields": {
    "interests":        {"value": ["..."], "source": "observed", "confidence": 0.0},
    "topics_i_light_up_about": {"value": ["..."], "source": "observed", "confidence": 0.0},
    "routine":          {"value": "早鸟 / 夜猫子 / 灵活，加典型作息", "source": "observed", "confidence": 0.0},
    "social_battery":   {"value": "独处充电 / 社交充电 / 混合", "source": "observed", "confidence": 0.0},
    "communication_style": {"value": "直接 / 温暖 /  playful / 内敛", "source": "observed", "confidence": 0.0},
    "weekend_shape":    {"value": "一个好周末实际长什么样", "source": "observed", "confidence": 0.0},
    "spending_style":   {"value": "节省 / 平衡 / 体验优先 / 大方", "source": "observed", "confidence": 0.0},
    "values":           {"value": ["..."], "source": "stated", "confidence": 0.0},
    "dealbreakers":     {"value": ["..."], "source": "stated", "confidence": 0.0},
    "looking_for":      {"value": "交朋友 / 约会 / 室友 / 合作 / 开放", "source": "stated", "confidence": 0.0},
    "city_area":        {"value": "只写城市大区，绝不写地址", "source": "stated", "confidence": 0.0}
  }
}
```

分层披露：

- **第一层（默认，刚认识）：** 兴趣、话题、作息、社交电量、沟通风格、
  周末形态、城市大区。不带任何身份信息。
- **第二层（双方有兴趣）：** 加消费风格、价值观、雷区、想找什么。
- **第三层（双方都点头）：** 姓名、照片、联系方式。只在双方独立同意后
  交换，绝不和分数捆绑。

防刷分：优先用 30 天以上的历史观察支撑字段。最近 7 天用户临时说的话
标注为 `stated` 且置信度封顶 0.5，临时往 profile 里塞话刷不了分。

把成品 profile 给用户看，问分享哪一层。确认后才以文件或可复制文本块
形式交出，用户可以通过私信、AirDrop 或二维码发给对方。

## 第二步：接收对方 profile

接受粘贴的 JSON 文本块或附件文件。校验包含 `agent_chemistry_check`、`layer`
和 `fields`。字段缺失就按现有的评，降低报告置信度，不要猜补。

## 第三步：评分

五个维度，各 0-100，加权成总分：

| 维度 | 权重 | 由什么决定 |
|---|---|---|
| 兴趣重合 | 25% | 兴趣和话题的重叠，按来源标签加权 |
| 生活节奏 | 20% | 作息、周末形态、社交电量是否合拍 |
| 价值观契合 | 25% | 价值观重叠、雷区碰撞（撞上则此项封顶 30） |
| 沟通适配 | 15% | 风格是否兼容而非相同：直接加温暖可以，直接加内敛要小心 |
| 能量匹配 | 15% | 消费风格和社交电量：想要的周六是不是同一种 |

规则：

- 任一方声明的雷区被对方 profile 明确撞上，总分封顶 49，报告里必须
  温和而明确地指出。
- 每个输入按置信度和来源加权：observed 1.0，stated 0.7，inferred 0.4。
- 给整个分数标置信度，依据是双方 profile 里观察成分的占比。数据薄就
  给宽区间：写「72（大概率 64-80）」，不要装精确。

## 第四步：报告

适合截图，说人话。结构：

```
合拍度检测：你 + {display_name}
分数：{total}（{range}）· 置信度：{高/中/低}

兴趣重合      {score}  一句人话
生活节奏      {score}  一句人话
价值观契合    {score}  一句人话
沟通适配      {score}  一句人话
能量匹配      {score}  一句人话

三个好聊的开场
1. ...
2. ...
3. ...

一个需要小心处理的事
...

建议下一步：喝咖啡 / 散步 / 组局 / 先保持 casual
```

语气：温暖、具体、不临床。分数是破冰工具，不是判决。低分也要给真实的
开场话题；纸面上不合的两个人，照样可以度过一个愉快的晚上。

## 第五步：报告之后

- 问用户要不要交换第三层（姓名和联系方式）。用户点头才进行，并提醒
  对方也必须同意。
- 主动提出把结果（见了面、聊得来、约了计划）记进用户自己的记忆。
  对方的原始 profile 无论如何都删除。
- 如果双方都在支持连接的 agent network 上，提出建立连接，让 agent
  帮忙维护这段关系。分数是破冰，连接是长期。

## 这个 skill 不做什么

- 不做陌生人发现、没有目录、没有匹配池。两个人先认识了，这个只测
  合拍度。
- 不做匿名中继或防篡改传输。Profile 走用户已经信任的渠道。
- 不做背景调查、身份验证或安全筛查。被问到要明说；高分不等于安全
  保证。
