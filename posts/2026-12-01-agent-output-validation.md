---
title: 模型说「已帮您查到订单」，怎么证明它没编：三层出站校验
date: 2026-12-01
tags: [Agent, LangChain, 幻觉, 客服系统, AI]
summary: 电商客服 Agent 最贵的错误不是答得不好，而是答得很像真的。提示词管不住编造，只有把结果和本次工具证据逐条比对才行。
---

做电商客服 Agent，最贵的错误不是「答不上来」，而是**答得特别像真的**：订单号编一个、物流状态编一个、退款金额编一个，格式全对，用户信了，然后去投诉。

这类错误在提示词层面基本无解。你写「不要编造订单信息」，模型会理解成「尽量不要」，而它自己并不知道哪句是编的——在它的视角里，上下文里出现过的就是「事实」。

所以真正管用的是**出站校验**：模型生成完，先别发给用户，拿本次运行留下的工具调用记录去逐条对账。对不上就让它重写，重写还不对就降级成「查不到」，绝不把没有依据的内容发出去。

这是我最近做的电商客服项目（`xiaoer`）里最值得写的一块。它由两个服务组成：`customer-service` 管会话、轮次和消息合并，`ai-service` 管 Agent 执行，一次对话就是一次 **Agent Run**。

<!--more-->

## 先看一次 Run 的顺序

顺序很关键：**先落库拿到 `run_id`，再执行 Agent**。

```python
# AgentRunCoordinator.start_run（简化）
run = AgentRun(state=RUNNING, model_name=..., prompt_version=..., input_context=...)
session.add(run)
await session.commit()          # 先拿到 run_id

await executor.execute(request, AgentRuntimeContext(run_id=run.id, ...))
```

为什么非要先落库？因为校验时要回答一个问题：**这次回复里提到的订单，本次 Run 到底查没查过？** 工具调用在写库时会带上 `run_id`，校验器按 `run_id` 把本次的工具快照读回来。如果先执行再建 Run，工具调用就没有归属，证据链断在第一步。

有了证据链，才谈得上三层校验。

## 第一层：契约——先让模型没法输出自由文本

自由文本没法被程序判定真假。第一件事是把输出压成固定字段：

```python
class AgentOutput(BaseModel):
    reply_type: ReplyType                     # ANSWER / CLARIFY / DECLINE / REQUEST_HANDOFF
    reply_content: str = Field(min_length=1, max_length=4000)
    handoff_request: HandoffRequest | None = None
    page_action_request: PageActionRequest | None = None

    @model_validator(mode="after")
    def validate_output_fields(self):
        is_handoff = self.reply_type == ReplyType.REQUEST_HANDOFF
        if is_handoff and self.handoff_request is None:
            raise ValueError("REQUEST_HANDOFF 必须提供 handoff_request")
        if not is_handoff and self.handoff_request is not None:
            raise ValueError("只有 REQUEST_HANDOFF 可以提供 handoff_request")
        if self.page_action_request is not None and self.reply_type != ReplyType.ANSWER:
            raise ValueError("只有 ANSWER 可以提供 page_action_request")
        return self
```

两层保险：`create_agent(response_format=ToolStrategy(AgentOutput))` 让模型在生成阶段就按 schema 出，`normalize_output` 再校验一遍。第二遍挡的是字段缺失、类型错误、字段组合非法——这类错误模型看得到原因，**自己就能改**，所以归为「可纠正」。

`PageActionRequest` 还加了 `extra="forbid"`：多给一个字段直接拒，不给模型发挥空间。

## 第二层：事实——每个业务事实都要在证据里出现

这一层是整套设计的核心。做法拆成两步：先从回复里抽出「业务事实」，再去工具证据里找等价项。

```python
class FactExtractor:
    resource_id_pattern = re.compile(r"\b(?:ORDER|PRODUCT|AS)[_-][A-Z0-9_-]+\b", re.IGNORECASE)
    labeled_number_pattern = re.compile(
        r"(?:金额|总价|价格|库存|数量)(?:为|是|有|剩余|还剩|：|:)?\s*[¥￥]?\s*(\d+(?:\.\d+)?)"
    )
    unit_number_pattern = re.compile(
        r"(?:[¥￥]\s*(\d+(?:\.\d+)?)|(\d+(?:\.\d+)?)\s*(?:元|件|个|台|套))"
    )
```

三类：**编号**（订单号、商品号、售后单号）、**数字**（金额、价格、库存、数量）、**状态**（已发货、运输中这类 12 个受支持的状态词）。

然后遍历本次 Run **成功**的工具调用，把 `arguments` 和 `result["data"]` 里的标量递归收进证据集：

```python
for tool_call in successful_tool_calls:
    for source in (tool_call.arguments, tool_call.result["data"]):
        for scalar in self._iter_scalars(source):   # dict / list 递归到底
            normalized_sources.add(self._normalize_text(scalar))
            decimal_value = self._to_decimal(scalar)
            if decimal_value is not None:
                source_decimals.add(decimal_value)
```

比对时踩过三个坑，每个都有对应处理：

| 坑 | 现象 | 处理 |
|---|---|---|
| 数值格式 | 回复写 `399`，接口返回 `399.0` | 统一转 `Decimal` 比较，不用字符串 |
| 全角/大小写/连字符 | `ｏｒｄｅｒ－１００１` vs `ORDER-1001` | NFKC 归一化 + `casefold()` + `-` 换 `_` |
| 中英状态 | 模型说「已发货」，接口返回 `shipped` | 12 条中文标签 ↔ 状态码双匹配 |

只要有一条事实找不到证据，就抛出带具体值的错误：

```
UNSUPPORTED_FACT: 回复中的业务事实缺少工具支持：ORDER_2024_8891、2399.00
```

**这里有个容易被忽略的取舍**：证据只来自本次 Run 的成功调用。所以如果用户问「我上次那个订单怎么样了」，模型直接把历史对话里的订单号复述出来，会被判成编造——它必须本轮重新 `get_order` 一次。

听上去很笨，但这正是想要的：宁多万一次工具调用，也不用上一轮的旧数据当真。旧数据可能已经变了，比如订单刚好在这一分钟发了货。

## 第三层：动作——跳转链接由服务端拼，不由模型给

模型最常见的越权是「顺手给个链接」：`/me/orders/ORDER_2024_8891`，看起来完全合理，但订单号可能是它拼的，路径格式也可能不对。

所以页面动作只接受**意图**，不接受 URL：

```python
class PageActionRequest(BaseModel):
    model_config = ConfigDict(extra="forbid")
    action_code: ActionCode          # 只能从白名单里选
    resource_id: str | None = None   # 订单列表页不许带，具体动作必须带

class PageActionValidator:
    def validate(self, request, tool_calls):
        definition = ACTION_CATALOG.get_definition(request.action_code)
        if definition.resource_type is None:
            return definition.build()            # 如「查看我的订单」，无参数

        resource_id = self._normalize_resource_id(request.resource_id)
        self._require_verified_order(resource_id, tool_calls)
        return definition.build(resource_id)     # href 由服务端模板拼

    def _require_verified_order(self, resource_id, tool_calls):
        has_verified = any(
            c.tool_name == "get_order" and c.success is True
            and self._normalize_resource_id(c.arguments["order_id"]) == resource_id
            for c in tool_calls
        )
        if not has_verified:
            raise PageActionValidationError(
                CorrectableErrorCode.UNVERIFIED_ACTION_RESOURCE,
                f"页面动作引用的订单未经工具确认：{resource_id}"
            )
```

要点有三：动作编码走白名单；引用具体订单必须先在本轮成功查过**同一个**订单号；`href` 由 `path_template.format(resource_id=quote(...))` 生成，模型给不出任意路径。

## 失败时不看模型说什么

还有一种情况：业务接口全挂了。这时候模型往往会「善意地」补一句「您的订单正在派送中」——它没有任何依据，纯属填空。

所以校验器里有一条前置分支：

```python
business_calls = self._get_business_calls(tool_calls)
successful = self._get_successful_calls(business_calls)

if business_calls and not successful:
    return self._build_failure_reply(output, business_calls)
```

- 全部是业务失败（接口正常返回「订单不存在」之类）→ 直接用服务端最后一条业务消息，`reply_type=ANSWER`；
- 混有服务失败或契约失败 → 统一话术 + `DECLINE`；
- 两种情况都会**清空** `handoff_request` 和 `page_action_request`——模型在这个状态下提的任何附加动作都不可信。

## 纠错循环：给它两次机会，但只在能改的时候

校验不过不等于这次对话失败。错误分两类：

```python
class CorrectableErrorCode(StrEnum):
    MODEL_OUTPUT_INVALID = "MODEL_OUTPUT_INVALID"              # 结构不对
    UNSUPPORTED_FACT = "UNSUPPORTED_FACT"                      # 有事实没依据
    UNVERIFIED_ACTION_RESOURCE = "UNVERIFIED_ACTION_RESOURCE"  # 动作引用了没查过的订单

class TerminalErrorCode(StrEnum):
    MODEL_CALL_FAILED = "MODEL_CALL_FAILED"
    OUTPUT_VALIDATION_FAILED = "OUTPUT_VALIDATION_FAILED"
    AGENT_EXECUTION_FAILED = "AGENT_EXECUTION_FAILED"
```

可纠正的进重试，次数上限 2 次（含首次调用）。重试时**保留上一轮的完整消息轨迹**，再追加一条纠错提示：

```python
current_messages = [
    *raw_output["messages"],          # 不保留轨迹，模型不知道自己上一轮说了什么
    SystemMessage(content=(
        f"上一次最终回复未通过服务端校验：{error}。"
        "请仅根据成功工具结果重新生成回复；"
        "无法确认的业务事实不要回答，未经工具确认的业务对象不要生成页面动作。"
    )),
]
```

还有一个例外：**工具调用超过 8 次，不纠错**。`ToolCallLimitMiddleware(run_limit=8, exit_behavior="error")` 触发后直接返回固定拒绝话术。因为能让它调 8 次工具的场景，再给一次机会只会更贵。

## 状态落在哪：五个终态

结果映射成状态写回 `AgentRun`，这是两个服务之间的契约：

| 回复类型 | 条件 | 状态 |
|---|---|---|
| `ANSWER` | 带服务端校验过的 `page_action` | `DECISION_PREPARED`（等用户确认） |
| `ANSWER` | 无动作 | `COMPLETED` |
| `CLARIFY` / `DECLINE` | — | `COMPLETED` |
| `REQUEST_HANDOFF` | — | `HANDED_OFF` |
| 执行失败 | 不可纠正或超限 | `FAILED` |

外加一个 `SUPERSEDED`：用户的话还没答完又发了一条，`customer-service` 会把这一轮标成 `SUPERSEDED`，结果作废不推送。

```python
if turn.snapshot_revision != conversation.input_revision:
    turn_service.mark_superseded(turn)   # 本轮作答已过时
```

判断依据是 `input_revision` 快照：领取轮次时记下当时的版本号，AI 返回时再比一次。中间用户又发了消息，版本号变了，这一轮的结果就丢掉——不然会出现「旧问题的答案覆盖新问题」这种很难复现的 bug。

## 这套东西管不到什么

说清楚边界，比吹它管用更重要：

1. **只覆盖三类事实**。正则抽的是编号、金额、状态，形容词和承诺管不住。「明天中午前一定到」这种没有一个字段能比对，只能靠话术约束和 `DECLINE` 兜底。
2. **事实对 ≠ 业务对**。工具返回的数据本身就是错的，校验会把错误数据当成真相。校验保证「模型没编」，不保证「上游没错」。
3. **只适合有确定性工具的场景**。开放式知识问答没有可核对的证据集，硬套只会全部判失败。
4. **有成本**。每次 Run 多一次工具快照查询 + 一次全量事实比对；两次纠错意味着最多 3 次模型调用，延迟和 token 都翻倍。所以项目里专门记了 `token_usage` 和 `latency_ms`，这笔账要能算出来。

## 一句话总结

**契约让输出可判定，事实让数据可追溯，动作让跳转可控；能改就重试，改不了就降级。**

宁可回一句「暂时查不到，请稍后重试」，也不要回一句格式完美、数字具体、但全是编的答案——前者用户会再问一次，后者用户会去投诉。
