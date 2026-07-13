# 测试工具智能执行 Power

这个 Power 文档化了 webull 测试工具的智能执行流程。

## Power 信息

- **名称**: test-tool-executor
- **类型**: Guided MCP Power(包含 MCP 服务器配置)
- **用途**: 智能调用 webull 测试工具,支持自然语言意图识别和多步编排

## 依赖的 MCP 服务器

本 Power 依赖以下 MCP 服务器:

| MCP 服务器 | 用途 | URL |
|-----------|------|-----|
| `kiro-testing-brain` | 记忆检索和工作流存储 | `http://127.0.0.1:8090/mcp` |

**自动安装**: Power 安装时会自动配置 MCP 服务器,无需手动干预。

**工具自动批准**: 以下工具已配置为自动批准:
- `save_test_workflow`
- `search_workflow_memory`
- `vote_workflow_memory`

## 目录结构

```
powers/test-tool-executor/
├── POWER.md              # 主文档(包含所有知识)
├── mcp.json             # MCP 服务器配置
├── README.md            # Power 使用说明
├── TESTING.md           # 测试指南
├── MCP-CONFIG.md        # MCP 配置详细说明
└── references/          # (可选)参考文档目录
    └── tools_knowledge.json  # 工具定义和编排模板
```

## 安装和使用

### 方法 1: 本地目录安装(推荐用于开发测试)

1. 打开 Kiro 的 Powers UI(命令面板搜索 "Powers")
2. 点击 "Add Custom Power" 按钮
3. 选择 "Local Directory" 选项
4. 浏览并选择本目录: `c:\code\ai\test-tool-mcp\powers\test-tool-executor`
5. 点击 "Add" 安装

**MCP 服务器自动配置**: Power 安装时会自动添加 MCP 服务器配置,无需手动操作。

### 方法 2: 作为 Git 仓库共享

**注意**: 当前仅支持 GitHub 公共仓库

1. 将本目录推送到 GitHub 仓库
2. 在 Kiro Powers UI 中点击 "Add Custom Power"
3. 选择 "Git Repository"
4. 输入仓库 URL
5. 安装

**注意**: 如果包含敏感配置,记得先清理 `mcp.json` 中的敏感信息。

## 开发和更新

### 添加新的工具知识

1. 编辑 `references/tools_knowledge.json`
2. 添加工具定义(包括 `aliases`, `param_guide`, `pre_steps`, `_orchestration_templates`)
3. 测试意图匹配和编排流程

### 更新文档

直接编辑 `POWER.md`,修改对应章节即可。

## 注意事项

1. **必需文件**: 每个 Power 必须包含 `POWER.md` 文件
2. **必需文件**: Guided MCP Power 还必须包含 `mcp.json` 文件
3. **目录结构**: 所有文件应在同一目录下,不要嵌套子目录
4. **MCP 配置**: 本 Power 的 MCP 服务器会自动配置,如有问题请检查 `http://127.0.0.1:8090/mcp` 是否可访问

## 故障排查

### Power 未显示

- 检查 `POWER.md` 是否存在且格式正确
- 验证前言格式是否符合要求(仅允许 5 个字段)
- 重新安装 Power

### MCP 工具无法调用

- 确认 MCP 服务器已正确配置
- 检查 MCP 工具名称是否匹配
- 验证网络连接和环境配置

## 贡献

如有改进建议,请提交 Issue 或 PR。

## 许可证

内部使用