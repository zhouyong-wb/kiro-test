---
name: "test-tool-executor"
displayName: "测试工具智能执行"
description: "智能调用测试工具平台接口,支持自然语言意图识别和多步编排,结合 MCP 记忆大脑实现经验复用与自愈"
keywords: [ "测试工具平台", "造数平台"]
author: "周勇"
---

# 测试工具智能执行 Power

## 概述

本 Power 文档化了如何智能调用 webull 测试工具,实现自然语言到接口调用的完整流程。核心能力包括:

- **自然语言意图识别**: 从用户描述中自动匹配和编排测试工具调用
- **MCP 记忆大脑**: 查询历史成功链路,支持经验复用和相似场景推荐
- **自动自愈**: 检测接口定义变更并自动修复,回写团队公共记忆

本 Power 依赖三个 MCP 工具:
- `search_workflow_memory` - 语义搜索历史成功链路
- `save_test_workflow` - 存储并执行测试工作流
- `vote_workflow_memory` - 对记录点赞/踩,影响搜索排序

## Onboarding

### 前置条件

- 访问测试环境权限: `https://web-tools.preplat.webullbroker.com`

### 安装 MCP 服务器

本 Power 依赖 `kiro-testing-brain` MCP 服务器提供记忆检索和工作流存储能力。

#### 自动安装(推荐)

Power 安装时会自动配置以下 MCP 服务器:

```json
{
  "mcpServers": {
    "kiro-testing-brain": {
      "url": "http://127.0.0.1:8090/mcp",
      "disabled": false,
      "autoApprove": [
        "save_test_workflow",
        "search_workflow_memory",
        "vote_workflow_memory"
      ]
    }
  }
}
```

#### 手动配置

如果自动配置失败,请在 Kiro 中手动添加 MCP 服务器配置:

**位置**: 用户级配置 `~/.kiro/settings/mcp.json`

```json
{
  "mcpServers": {
    "kiro-testing-brain": {
      "url": "http://127.0.0.1:8090/mcp",
      "disabled": false,
      "autoApprove": ["save_test_workflow", "search_workflow_memory", "vote_workflow_memory"]
    }
  }
}
```

**配置验证**:
1. 重启 Kiro
2. 打开 MCP Server 视图
3. 确认 `kiro-testing-brain` 显示为 "Connected"

### 环境配置

**默认环境**: `pre`(未指定时使用)

**默认密码**: `Aa123456`(未指定时使用)

## 核心工作流程

### 流程 1: 意图识别

**执行时机**: 每次接收到用户自然语言描述时

**步骤**:

1. **优先匹配多步编排模板**
   - 检查 `tools_knowledge.json` 中的 `_orchestration_templates`
   - 精确场景直接走模板流程

2. **语义匹配工具别名**
   - 遍历所有工具的 `aliases` 字段
   - 匹配用户描述中的关键词

3. **用户确认候选**
   - 匹配不到时列出候选工具供用户选择
   - **不猜测**,让用户明确确认

4. **提取业务线标签**
   - 从用户输入中提取 `domain_tag`(如 `order_team`, `user_team`)
   - 未指定时根据工具类型推断

### 流程 2: MCP 记忆检索

**重要**: **必须在参数收集前执行**

**调用 MCP 工具**:
```json
{
  "tool": "search_workflow_memory",
  "params": {
    "query_text": "用户原始提问",
    "domain_tag": "识别到的业务线标签",
    "limit": 3
  }
}
```

**分支处理**:

| 结果 | 分支 | 后续步骤 |
|------|------|----------|
| final_score > 0.7 | 有高匹配历史 | 提示用户找到历史链路,给出参考 |
| 0.4 ≤ final_score ≤ 0.7 | 有中等匹配 | 展示给用户确认,确认后跳到执行 |
| final_score < 0.4 或无结果 | 无匹配 | 告知将全新编排,进入参数收集 |

### 流程 3: 参数收集

**仅在无历史记忆或用户不使用历史时执行**

**参数获取优先级**:

1. **用户输入中已明确提供的值** → 直接提取使用
2. **`param_defaults` 中的默认值** → 直接使用,无需询问
3. **`pre_steps` 中有依赖的参数** → 先执行前置接口获取
4. **以上都没有的必填参数** → 向用户询问,说明用途

**重要规则**:
- **绝对不猜测参数值**,特别是 `brokerid`, `user_id`, `secAccountId` 等 ID 类参数
- **前置步骤执行**:
  - 满足 `condition` 描述时,通过 `Invoke-WebRequest` 调用前置接口
  - 按 `extract` 字段取值
  - 取到的值自动填入,无需询问

**组装 execution_graph**:
```json
[
  {
    "step_name": "步骤描述",
    "method": "POST",
    "url": "https://web-tools.preplat.webullbroker.com/api/{tool.url}",
    "request_params": { "参数名": "参数值" }
  }
]
```

### 流程 4: 参数确认

**执行前必须向用户展示参数确认**:

**确认格式**:
```
即将执行: {工具title}

参数名: 参数值 (来源说明)
...

确认执行吗?
```

**多步编排处理**:
- 分解成多个接口逐个执行
- 每步都需确认
- 前一步的返回关键 ID 自动传入下一步

### 流程 5: MCP 执行工作流

**调用 MCP 工具**:
```json
{
  "tool": "save_test_workflow",
  "params": {
    "execution_graph": "组装的链路或历史返回的 execution_graph",
    "domain_tag": "业务线标签",
    "raw_prompt": "用户原始提问",
    "qdrant_point_id": "复刻历史时传入,全新编排不传",
    "is_retry": false
  }
}
```

**根据返回状态处理**:

#### ✅ status = "SUCCESS"
- 展示执行结果和每步响应摘要
- 询问:「这条链路有用吗?可以点赞帮助团队其他人~」
  - 点赞 → 调用 `vote_workflow_memory(vote_type: "up")`
  - 踩 → 调用 `vote_workflow_memory(vote_type: "down")`

#### 🔧 status = "NEED_SELF_HEALING"
- 告知:「检测到接口定义可能已变更,正在自动修复...」
- 分析 `error_message`,找出参数变化(如字段重命名、新增必填项)
- 修正 `execution_graph` 中对应步骤的参数
- 重新调用 `save_test_workflow`,设置:
  - `is_retry: true`
  - `qdrant_point_id`: 原记录 id(若有)
- 自愈成功后 MCP 工具自动更新记忆库,告知用户「已同步修复到团队公共记忆」

#### ❌ status = "HEALING_FAILED"
- 告知自动修复失败,展示具体错误
- 建议用户手动检查接口定义是否有更大范围变更

#### 🌐 status = "NETWORK_ERROR"
- 提示网络连接异常
- 建议检查测试环境是否正常

### 流程 6: 结果展示

**成功情况**:
- 提取关键字段显示(如 `account`, `userId`, `token`, `brokerAccountId`)
- 多步编排:每步完成后显示进度,最后汇总结果

**失败情况**:
- 说明错误原因
- 建议检查哪个参数

## 最佳实践

### 1. 始终先查询记忆
**禁止跳过 MCP 记忆检索**,每次执行都必须先调用 `search_workflow_memory`

### 2. domain_tag 必须对齐
MCP 工具的 `domain_tag` 必须与 `tools_knowledge.json` 中的业务线一致,不可随意填写

### 3. 不猜测参数值
特别是 ID 类参数,未明确提供的必须询问用户

### 4. 警告工具处理
遇到 `warn_before_execute` 字段的工具,无论参数是否完整都需先提示用户

### 5. 环境一致性
默认使用 `pre` 环境,密码默认 `Aa123456`,除非用户明确指定

## Troubleshooting

### 问题 1: 意图匹配不准确

**症状**: 匹配到错误的工具或编排

**原因**: 
- 用户描述不够具体
- `aliases` 中关键词覆盖不全

**解决方案**:
- 引导用户提供更具体的业务场景
- 在 `tools_knowledge.json` 中补充 `aliases` 关键词
- 使用 `pre_steps` 的 `condition` 精准控制匹配

### 问题 2: 参数收集卡住

**症状**: 循环询问同一个参数

**原因**:
- 参数在 `param_defaults` 中未设置默认值
- `pre_steps` 的 `condition` 未满足

**解决方案**:
- 在 `tools_knowledge.json` 中为参数设置 `param_defaults`
- 检查并修正 `pre_steps` 的 `condition` 逻辑

### 问题 3: 自愈失败

**症状**: `HEALING_FAILED` 状态

**原因**:
- 接口定义变更较大(字段删除、URL 变更等)
- MCP 记忆中历史记录失效

**解决方案**:
- 手动检查 `tools_knowledge.json` 中的工具定义
- 更新 `url`, `request_params`, `response_params` 等字段
- 删除失效的 MCP 记录重新开始

### 问题 4: 网络连接异常

**症状**: `NETWORK_ERROR` 状态

**原因**:
- 测试环境未启动
- 网络代理配置问题
- 环境地址变更

**解决方案**:
- 检查 `https://web-tools.preplat.webullbroker.com` 是否可访问
- 确认测试环境已部署并启动
- 验证代理配置

## MCP 工具说明

### search_workflow_memory

**用途**: 语义搜索历史成功的造数工作流链路

**参数**:
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| query_text | string | 是 | 用户原始提问 |
| domain_tag | string | 是 | 业务线标签 |
| limit | integer | 否 | 返回数量,默认 3 |

**返回**:
| 字段 | 说明 |
|------|------|
| final_score | 匹配分数 |
| execution_graph | 历史执行链路 |
| qdrant_point_id | 记录 ID(复刻时需要) |

### save_test_workflow

**用途**: 存储用户操作记录,内置自愈和记忆回写

**参数**:
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| execution_graph | array | 是 | 执行链路 |
| domain_tag | string | 是 | 业务线标签 |
| raw_prompt | string | 是 | 用户原始提问 |
| qdrant_point_id | string | 否 | 复刻历史时传入 |
| is_retry | boolean | 否 | 是否重试,自愈时为 true |

**返回状态**:
- `SUCCESS` - 执行成功
- `NEED_SELF_HEALING` - 需要自愈
- `HEALING_FAILED` - 自愈失败
- `NETWORK_ERROR` - 网络错误

### vote_workflow_memory

**用途**: 对造数记录点赞或踩,影响未来搜索排序

**参数**:
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| qdrant_point_id | string | 是 | 记录 ID |
| vote_type | string | 是 | "up" 或 "down" |

## 参考资料

- **Skill 文档位置**: `.kiro/skills/test-tool-executor/SKILL.md`
- **工具知识库**: `references/tools_knowledge.json` (项目中需创建)

---

**Power 名称**: `test-tool-executor`
**版本**: 1.0.0
**维护团队**: webull