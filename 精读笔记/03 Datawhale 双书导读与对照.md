# 从零开始构建与设计智能体｜Datawhale 双书精读

[《从零开始构建智能体》](04%20Hello-Agents%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E6%9E%84%E5%BB%BA%E6%99%BA%E8%83%BD%E4%BD%93/00%20%E6%9C%AC%E4%B9%A6%E7%9B%AE%E5%BD%95.md)　·　[《从零开始设计智能体》](05%20How-Agentic%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E8%AE%BE%E8%AE%A1%E6%99%BA%E8%83%BD%E4%BD%93/00%20%E6%9C%AC%E4%B9%A6%E7%9B%AE%E5%BD%95.md)　·　[知识库问答验收练习](05%20%E5%AE%9E%E6%88%98%20%E7%9F%A5%E8%AF%86%E5%BA%93%E9%97%AE%E7%AD%94%E5%8A%A9%E6%89%8B%E7%9A%84%E9%AA%8C%E6%94%B6.md)

## 阅读提示

这两本书可以围绕同一个问题交替读。《构建》给出从模型调用到完整应用的实现，《设计》把这些应用拆成可单独检验的行为。要查一个结果，先点下表中的章节，再沿节内页码核对原文。本页的路线和验收问题属于跨书归纳。

> **提示**　只读一组，先看“天气推荐”和“杭州行程”
> [《构建》第 1 章](04%20Hello-Agents%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E6%9E%84%E5%BB%BA%E6%99%BA%E8%83%BD%E4%BD%93/01%20%E5%88%9D%E8%AF%86%E6%99%BA%E8%83%BD%E4%BD%93.md)让天气改变景点选择。[《设计》第 1 章](05%20How-Agentic%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E8%AE%BE%E8%AE%A1%E6%99%BA%E8%83%BD%E4%BD%93/01%20%E8%AE%A4%E8%AF%86%E6%99%BA%E8%83%BD%E4%BD%93.md)追问助手为何明明提到步行上限，却可能交出超限路线。把这两个案例放在一起，就能看清工具返回、建议生成与任务合格之间的距离。

| 原书 | 中文版 | 适合从哪里开始 |
|---|---|---|
| [Hello-Agents 原 PDF](../Hello-Agents-V1.0.3-20260717.pdf#page=1) | V1.0.3 · 720 页 · 16 章 | [用三种方法做决策](04%20Hello-Agents%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E6%9E%84%E5%BB%BA%E6%99%BA%E8%83%BD%E4%BD%93/04%20%E6%99%BA%E8%83%BD%E4%BD%93%E7%BB%8F%E5%85%B8%E8%8C%83%E5%BC%8F%E6%9E%84%E5%BB%BA.md)，再到[把方法装进框架](04%20Hello-Agents%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E6%9E%84%E5%BB%BA%E6%99%BA%E8%83%BD%E4%BD%93/07%20%E6%9E%84%E5%BB%BA%E4%BD%A0%E7%9A%84%E6%99%BA%E8%83%BD%E4%BD%93%E6%A1%86%E6%9E%B6.md) |
| [How-Agentic 原 PDF](../How-Agentic-V1.0.0-20261209.pdf#page=1) | V1.0.0 · 237 页 · 10 章 | [让写入可恢复](05%20How-Agentic%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E8%AE%BE%E8%AE%A1%E6%99%BA%E8%83%BD%E4%BD%93/02%20%E5%B7%A5%E5%85%B7%E4%B8%8E%E6%89%A7%E8%A1%8C.md)，再到[检查模型到底看到了什么](05%20How-Agentic%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E8%AE%BE%E8%AE%A1%E6%99%BA%E8%83%BD%E4%BD%93/03%20%E7%90%86%E8%A7%A3%E4%B8%8A%E4%B8%8B%E6%96%87.md) |

## 按问题读

| 遇到的问题 | 先读《构建》 | 再读《设计》 | 看完要能给出的证据 |
|---|---|---|---|
| 回答很流畅，任务真的完成了吗 | [01 环境和动作](04%20Hello-Agents%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E6%9E%84%E5%BB%BA%E6%99%BA%E8%83%BD%E4%BD%93/01%20%E5%88%9D%E8%AF%86%E6%99%BA%E8%83%BD%E4%BD%93.md) · [04 三种决策](04%20Hello-Agents%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E6%9E%84%E5%BB%BA%E6%99%BA%E8%83%BD%E4%BD%93/04%20%E6%99%BA%E8%83%BD%E4%BD%93%E7%BB%8F%E5%85%B8%E8%8C%83%E5%BC%8F%E6%9E%84%E5%BB%BA.md) | [01 运行轨迹](05%20How-Agentic%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E8%AE%BE%E8%AE%A1%E6%99%BA%E8%83%BD%E4%BD%93/01%20%E8%AE%A4%E8%AF%86%E6%99%BA%E8%83%BD%E4%BD%93.md) | 一项确实发生的动作和可核对结果 |
| 要用平台、框架还是自己写循环 | [05 平台](04%20Hello-Agents%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E6%9E%84%E5%BB%BA%E6%99%BA%E8%83%BD%E4%BD%93/05%20%E4%BD%8E%E4%BB%A3%E7%A0%81%E5%B9%B3%E5%8F%B0%E6%90%AD%E5%BB%BA.md) · [06 框架](04%20Hello-Agents%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E6%9E%84%E5%BB%BA%E6%99%BA%E8%83%BD%E4%BD%93/06%20%E6%A1%86%E6%9E%B6%E5%BC%80%E5%8F%91%E5%AE%9E%E8%B7%B5.md) · [07 自建](04%20Hello-Agents%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E6%9E%84%E5%BB%BA%E6%99%BA%E8%83%BD%E4%BD%93/07%20%E6%9E%84%E5%BB%BA%E4%BD%A0%E7%9A%84%E6%99%BA%E8%83%BD%E4%BD%93%E6%A1%86%E6%9E%B6.md) | [02 Harness](05%20How-Agentic%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E8%AE%BE%E8%AE%A1%E6%99%BA%E8%83%BD%E4%BD%93/02%20%E5%B7%A5%E5%85%B7%E4%B8%8E%E6%89%A7%E8%A1%8C.md) | 哪些分支不能交给模型自由选择 |
| 工具、MCP 和 Skill 分别负责什么 | [10 通信协议](04%20Hello-Agents%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E6%9E%84%E5%BB%BA%E6%99%BA%E8%83%BD%E4%BD%93/10%20%E6%99%BA%E8%83%BD%E4%BD%93%E9%80%9A%E4%BF%A1%E5%8D%8F%E8%AE%AE.md) | [02 工具与恢复](05%20How-Agentic%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E8%AE%BE%E8%AE%A1%E6%99%BA%E8%83%BD%E4%BD%93/02%20%E5%B7%A5%E5%85%B7%E4%B8%8E%E6%89%A7%E8%A1%8C.md) | 说明、登记、执行和回执分别在哪 |
| 同一句要求为什么下一轮就忘 | [09 GSSC](04%20Hello-Agents%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E6%9E%84%E5%BB%BA%E6%99%BA%E8%83%BD%E4%BD%93/09%20%E4%B8%8A%E4%B8%8B%E6%96%87%E5%B7%A5%E7%A8%8B.md) | [03 输入和归档](05%20How-Agentic%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E8%AE%BE%E8%AE%A1%E6%99%BA%E8%83%BD%E4%BD%93/03%20%E7%90%86%E8%A7%A3%E4%B8%8A%E4%B8%8B%E6%96%87.md) | 约束从状态进入实际请求的记录 |
| 有检索结果却引错原文 | [08 文档问答](04%20Hello-Agents%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E6%9E%84%E5%BB%BA%E6%99%BA%E8%83%BD%E4%BD%93/08%20%E8%AE%B0%E5%BF%86%E4%B8%8E%E6%A3%80%E7%B4%A2.md) · [14 自动研究](04%20Hello-Agents%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E6%9E%84%E5%BB%BA%E6%99%BA%E8%83%BD%E4%BD%93/14%20%E8%87%AA%E5%8A%A8%E5%8C%96%E6%B7%B1%E5%BA%A6%E7%A0%94%E7%A9%B6%E6%99%BA%E8%83%BD%E4%BD%93.md) | [04 知识与记忆](05%20How-Agentic%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E8%AE%BE%E8%AE%A1%E6%99%BA%E8%83%BD%E4%BD%93/04%20%E7%9F%A5%E8%AF%86%E4%B8%8E%E8%AE%B0%E5%BF%86.md) | 原文位置、版本、限定条件 |
| 用户改了主意，旧偏好还要留吗 | [08 记忆类型](04%20Hello-Agents%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E6%9E%84%E5%BB%BA%E6%99%BA%E8%83%BD%E4%BD%93/08%20%E8%AE%B0%E5%BF%86%E4%B8%8E%E6%A3%80%E7%B4%A2.md) · [15 角色状态](04%20Hello-Agents%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E6%9E%84%E5%BB%BA%E6%99%BA%E8%83%BD%E4%BD%93/15%20%E6%9E%84%E5%BB%BA%E8%B5%9B%E5%8D%9A%E5%B0%8F%E9%95%87.md) | [05 时间与修订](05%20How-Agentic%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E8%AE%BE%E8%AE%A1%E6%99%BA%E8%83%BD%E4%BD%93/05%20%E6%99%BA%E8%83%BD%E4%BD%93%E8%AE%B0%E5%BF%86.md) | 生效时间、收到时间和适用范围 |
| 上下文变短，费用就降低了吗 | [03 分词与模型](04%20Hello-Agents%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E6%9E%84%E5%BB%BA%E6%99%BA%E8%83%BD%E4%BD%93/03%20%E5%A4%A7%E8%AF%AD%E8%A8%80%E6%A8%A1%E5%9E%8B%E5%9F%BA%E7%A1%80.md) | [03 缓存与预算](05%20How-Agentic%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E8%AE%BE%E8%AE%A1%E6%99%BA%E8%83%BD%E4%BD%93/03%20%E7%90%86%E8%A7%A3%E4%B8%8A%E4%B8%8B%E6%96%87.md) | 总输入、命中、回读及总调用次数 |
| 团队分工为什么增加返工 | [06 协作框架](04%20Hello-Agents%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E6%9E%84%E5%BB%BA%E6%99%BA%E8%83%BD%E4%BD%93/06%20%E6%A1%86%E6%9E%B6%E5%BC%80%E5%8F%91%E5%AE%9E%E8%B7%B5.md) · [13 旅行产品](04%20Hello-Agents%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E6%9E%84%E5%BB%BA%E6%99%BA%E8%83%BD%E4%BD%93/13%20%E6%99%BA%E8%83%BD%E6%97%85%E8%A1%8C%E5%8A%A9%E6%89%8B.md) | [06 分镜与交接](05%20How-Agentic%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E8%AE%BE%E8%AE%A1%E6%99%BA%E8%83%BD%E4%BD%93/06%20%E5%A4%9A%E6%99%BA%E8%83%BD%E4%BD%93%E5%8D%8F%E4%BD%9C.md) | 哪个修改没有传到最终版本 |
| 系统“学会了”到底改了什么 | [02 学习范式](04%20Hello-Agents%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E6%9E%84%E5%BB%BA%E6%99%BA%E8%83%BD%E4%BD%93/02%20%E6%99%BA%E8%83%BD%E4%BD%93%E5%8F%91%E5%B1%95%E5%8F%B2.md) · [15 赛博小镇](04%20Hello-Agents%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E6%9E%84%E5%BB%BA%E6%99%BA%E8%83%BD%E4%BD%93/15%20%E6%9E%84%E5%BB%BA%E8%B5%9B%E5%8D%9A%E5%B0%8F%E9%95%87.md) | [07 灯火小镇](05%20How-Agentic%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E8%AE%BE%E8%AE%A1%E6%99%BA%E8%83%BD%E4%BD%93/07%20%E8%87%AA%E8%BF%9B%E5%8C%96%E6%99%BA%E8%83%BD%E4%BD%93.md) · [08 策略学习](05%20How-Agentic%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E8%AE%BE%E8%AE%A1%E6%99%BA%E8%83%BD%E4%BD%93/08%20Agentic%20RL.md) | 改动对象、独立新任务和回退边界 |
| 离线分数提高，线上行为更好吗 | [11 训练](04%20Hello-Agents%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E6%9E%84%E5%BB%BA%E6%99%BA%E8%83%BD%E4%BD%93/11%20Agentic%20RL%20%E4%B8%8E%E8%AE%AD%E7%BB%83.md) · [12 评估](04%20Hello-Agents%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E6%9E%84%E5%BB%BA%E6%99%BA%E8%83%BD%E4%BD%93/12%20%E6%99%BA%E8%83%BD%E4%BD%93%E6%80%A7%E8%83%BD%E8%AF%84%E4%BC%B0.md) | [08 退货](05%20How-Agentic%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E8%AE%BE%E8%AE%A1%E6%99%BA%E8%83%BD%E4%BD%93/08%20Agentic%20RL.md) · [09 装盘](05%20How-Agentic%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E8%AE%BE%E8%AE%A1%E6%99%BA%E8%83%BD%E4%BD%93/09%20%E5%85%B7%E8%BA%AB%E6%99%BA%E8%83%BD%E4%BD%93.md) | 分支表现、失败样本和环境终态 |
| 任务暂停后从哪里恢复 | [09 长任务](04%20Hello-Agents%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E6%9E%84%E5%BB%BA%E6%99%BA%E8%83%BD%E4%BD%93/09%20%E4%B8%8A%E4%B8%8B%E6%96%87%E5%B7%A5%E7%A8%8B.md) · [14 研究进度](04%20Hello-Agents%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E6%9E%84%E5%BB%BA%E6%99%BA%E8%83%BD%E4%BD%93/14%20%E8%87%AA%E5%8A%A8%E5%8C%96%E6%B7%B1%E5%BA%A6%E7%A0%94%E7%A9%B6%E6%99%BA%E8%83%BD%E4%BD%93.md) | [10 执行设施](05%20How-Agentic%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E8%AE%BE%E8%AE%A1%E6%99%BA%E8%83%BD%E4%BD%93/10%20Agent%20Infra.md) | 已经落盘的结果与仍不确定的操作 |
| 交给别人能否复核 | [16 毕业设计](04%20Hello-Agents%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E6%9E%84%E5%BB%BA%E6%99%BA%E8%83%BD%E4%BD%93/16%20%E6%AF%95%E4%B8%9A%E8%AE%BE%E8%AE%A1%E4%B8%8E%E9%A1%B9%E7%9B%AE%E4%BA%A4%E4%BB%98.md) | [10 交付验收](05%20How-Agentic%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E8%AE%BE%E8%AE%A1%E6%99%BA%E8%83%BD%E4%BD%93/10%20Agent%20Infra.md) | 交付物与通过检查的版本对应 |

## 用三个案例把两本书连起来

### 同一个旅行助手，三种完成条件

**能回答。** [《构建》p.24](../Hello-Agents-V1.0.3-20260717.pdf#page=24) 用北京天气驱动景点搜索，验证的是后一项工具有没有使用前一项观测。若观测过期，即使文案很合适也要标明时效。

**能计划。** [《设计》p.19](../How-Agentic-V1.0.0-20261209.pdf#page=19) 的杭州轨迹说明模型已经综合资料。继续追到 [p.62](../How-Agentic-V1.0.0-20261209.pdf#page=62)，才能发现换乘和景区内部路程可能没有计全。把建议拆成路段，逐段核对，缺段就不能声称达标。

**能交付。** [《构建》p.595–597](../Hello-Agents-V1.0.3-20260717.pdf#page=595) 中的用户编辑会影响地图和导出结果，[《设计》p.231](../How-Agentic-V1.0.0-20261209.pdf#page=231) 要求验收绑定实际发出的那一版。把三段合并成一个测试，修改景点，重算预算和距离，打开导出的文件再确认修改仍在。

### “记住了”可能指五件不同的事

| 对象 | 保存了什么 | 最快的反例 |
|---|---|---|
| 当前输入 | 本次能直接利用的内容 | 数据库有记录，本次请求中没有 |
| 交互记忆 | 谁在何时确认了哪条要求 | 一次临时安排被永久沿用 |
| 外部知识 | 有来源、版本和位置的原文 | 摘要转述反复被检索成多条证据 |
| 技能或程序 | 可复用的做法和检查 | 只对原始案例有用，换场景就失败 |
| 模型参数 | 训练后生成和选行动的倾向 | 整理器学会处理待定语气，仍不自带个人日程 |

另有 KV 缓存存推理中间结果。它不能代替以上任何一种可追溯记录。按 [输入分区](../Hello-Agents-V1.0.3-20260717.pdf#page=320) → [生效与补录](../How-Agentic-V1.0.0-20261209.pdf#page=81) → [记忆整理器](../How-Agentic-V1.0.0-20261209.pdf#page=109) → [技能回退](../How-Agentic-V1.0.0-20261209.pdf#page=162) 对照。

### 三个百分数，三个不同的分母

- [85.2% 左右的输入命中](../How-Agentic-V1.0.0-20261209.pdf#page=60)来自 1,408 / 1,652。它没回答整次任务省了多少钱。
- [100% 的模拟退货通过率](../How-Agentic-V1.0.0-20261209.pdf#page=187)来自 384 / 384。客户由规则驱动，换一套规则和表达后仍需测试。
- [30% 的装盘通过率](../How-Agentic-V1.0.0-20261209.pdf#page=210)来自 6 / 20 个独立预留场景。多成功一次就变动 5 个百分点，不能据此概括所有机器人。

读结果时按同一顺序追问。**成功是怎么定义的？分母包含哪些失败？数据是否用于选版本？结论可以推广到哪里？**

## 接回已有三本书

- 想懂向量和排序，读[《图解大模型》生成系统与检索卷](01%20%E5%9B%BE%E8%A7%A3%E5%A4%A7%E6%A8%A1%E5%9E%8B/03%20%E7%AC%AC7%E8%87%B39%E7%AB%A0%20%E7%94%9F%E6%88%90%E7%B3%BB%E7%BB%9F%E6%A3%80%E7%B4%A2%E4%B8%8E%E5%A4%9A%E6%A8%A1%E6%80%81.md)，再对照[杭州指南的词项、向量和重排](05%20How-Agentic%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E8%AE%BE%E8%AE%A1%E6%99%BA%E8%83%BD%E4%BD%93/04%20%E7%9F%A5%E8%AF%86%E4%B8%8E%E8%AE%B0%E5%BF%86.md)。
- 想查个人记忆的写入和修订，读[《深入理解 AI Agent》记忆与工具卷](02%20%E6%B7%B1%E5%85%A5%E7%90%86%E8%A7%A3%20AI%20Agent/02%20%E7%AC%AC3%E8%87%B35%E7%AB%A0%20%E8%AE%B0%E5%BF%86%E5%B7%A5%E5%85%B7%E4%B8%8E%E9%80%9A%E7%94%A8Agent.md)，再看[Feya 的时间问题](05%20How-Agentic%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E8%AE%BE%E8%AE%A1%E6%99%BA%E8%83%BD%E4%BD%93/05%20%E6%99%BA%E8%83%BD%E4%BD%93%E8%AE%B0%E5%BF%86.md)。
- 想追训练与评估的差别，从[《深入理解 AI Agent》模型后训练卷](02%20%E6%B7%B1%E5%85%A5%E7%90%86%E8%A7%A3%20AI%20Agent/04%20%E7%AC%AC8%E7%AB%A0%20%E6%A8%A1%E5%9E%8B%E5%90%8E%E8%AE%AD%E7%BB%83.md)接到[BFCL 和 GAIA](04%20Hello-Agents%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E6%9E%84%E5%BB%BA%E6%99%BA%E8%83%BD%E4%BD%93/12%20%E6%99%BA%E8%83%BD%E4%BD%93%E6%80%A7%E8%83%BD%E8%AF%84%E4%BC%B0.md)与[闭环验收](05%20How-Agentic%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E8%AE%BE%E8%AE%A1%E6%99%BA%E8%83%BD%E4%BD%93/09%20%E5%85%B7%E8%BA%AB%E6%99%BA%E8%83%BD%E4%BD%93.md)。
- 想看长任务怎样落地，读[HandBook 运行篇第 7–9 章](03%20AI%20Agent%20Handbook/03%20%E8%BF%90%E8%A1%8C%E7%AF%87%20%E7%AC%AC7%E8%87%B39%E7%AB%A0.md)和[运行篇第 10–12 章](03%20AI%20Agent%20Handbook/04%20%E8%BF%90%E8%A1%8C%E7%AF%87%20%E7%AC%AC10%E8%87%B312%E7%AB%A0.md)，再回[两个中断点](05%20How-Agentic%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E8%AE%BE%E8%AE%A1%E6%99%BA%E8%83%BD%E4%BD%93/10%20Agent%20Infra.md)。原来的[三书对照](01%20%E4%B8%89%E4%B9%A6%E5%AF%B9%E7%85%A7.md)保留独立入口。

## 现在就能试的读法

关闭笔记，试着解释“命中 85.2%”与“节省 85.2%”有什么区别。如果能给出分子、分母、缺少的计价条件和原书页码，再做[六道知识库验收题](05%20%E5%AE%9E%E6%88%98%20%E7%9F%A5%E8%AF%86%E5%BA%93%E9%97%AE%E7%AD%94%E5%8A%A9%E6%89%8B%E7%9A%84%E9%AA%8C%E6%94%B6.md)，检验跨页引用和证据不足时的回答。

---

[AI 原理索引](../00%20%E7%B4%A2%E5%BC%95.md)　·　[五书目录](00%20%E6%80%BB%E7%9B%AE%E5%BD%95.md)　·　[构建目录](04%20Hello-Agents%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E6%9E%84%E5%BB%BA%E6%99%BA%E8%83%BD%E4%BD%93/00%20%E6%9C%AC%E4%B9%A6%E7%9B%AE%E5%BD%95.md)　·　[设计目录](05%20How-Agentic%20%E4%BB%8E%E9%9B%B6%E5%BC%80%E5%A7%8B%E8%AE%BE%E8%AE%A1%E6%99%BA%E8%83%BD%E4%BD%93/00%20%E6%9C%AC%E4%B9%A6%E7%9B%AE%E5%BD%95.md)
