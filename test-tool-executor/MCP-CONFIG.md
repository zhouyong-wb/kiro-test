# MCP 服务器配置说明

## 配置概览

本 Power 依赖 `kiro-testing-brain` MCP 服务器提供以下能力:

| 工具 | 用途 | 自动批准 |
|------|------|----------|
| `search_workflow_memory` | 语义搜索历史成功的造数工作流链路 | ✅ 是 |
| `save_test_workflow` | 存储用户操作记录,内置自愈和记忆回写 | ✅ 是 |
| `vote_workflow_memory` | 对造数记录点赞或踩,影响未来搜索排序 | ✅ 是 |

## 自动安装

**Power 安装时会自动配置以下 MCP 服务器**:

### `.kiro/settings/mcp.json`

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

**说明**:
- `url`: MCP 服务器端点
- `disabled`: 设置为 `false` 启用服务器
- `autoApprove`: 自动批准的工具列表,无需用户确认

## 手动配置

如果自动配置失败,请手动添加 MCP 配置。

### 位置

**用户级配置** (推荐): `~/.kiro/settings/mcp.json`

**工作区级配置**: `.kiro/settings/mcp.json`

### 配置步骤

1. **打开配置文件**
   - 用户级: `C:\Users\webull\.kiro\settings\mcp.json`
   - 工作区级: `C:\code\ai\test-tool-mcp\.kiro\settings\mcp.json`

2. **添加服务器配置**
   
   在 `mcpServers` 对象中添加 `kiro-testing-brain`:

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

3. **保存并重新加载**
   - 保存文件
   - 重启 Kiro 或重新加载 MCP 服务器

4. **验证配置**
   - 打开 MCP Server 视图
   - 确认 `kiro-testing-brain` 显示为 "Connected"

## 验证测试

### 1. 连接测试

**检查 MCP 服务器是否可访问**:

```bash
curl http://127.0.0.1:8090/mcp
```

**预期结果**: 应该收到 MCP 协议的响应

### 2. 工具可用性测试

在 Kiro 聊天中尝试调用工具:

```
使用 MCP 工具 search_workflow_memory 搜索"创建用户"
```

**预期结果**: 工具应被调用,无需用户确认(因为已配置 autoApprove)

### 3. Power 验证

1. 打开 Powers UI
2. 找到 "测试工具智能执行" Power
3. 点击查看详细信息
4. 确认 MCP 服务器列表包含 `kiro-testing-brain`

## 故障排查

### 问题 1: MCP 服务器无法连接

**症状**: `kiro-testing-brain` 状态为 "Disconnected" 或 "Error"

**原因**:
- 服务器未启动
- 网络连接问题
- 端口被占用

**解决方案**:
1. 检查测试环境是否已启动
2. 访问 `http://127.0.0.1:8090/mcp` 验证可访问性
3. 检查防火墙设置
4. 确认端口 8090 未被其他程序占用

### 问题 2: 工具未自动批准

**症状**: 调用 MCP 工具时需要用户确认

**原因**: `autoApprove` 配置不正确

**解决方案**:
1. 检查 `mcp.json` 中的 `autoApprove` 列表
2. 确认工具名称完全匹配:
   - `save_test_workflow`
   - `search_workflow_memory`
   - `vote_workflow_memory`

### 问题 3: 配置被覆盖

**症状**: 手动修改后配置被还原

**原因**: 工作区级配置覆盖了用户级配置

**解决方案**:
- 优先在用户级配置(`~/.kiro/settings/mcp.json`)中修改
- 或检查工作区级配置是否包含相同服务器

### 问题 4: Power 未加载 MCP 配置

**症状**: Power 存在但 MCP 服务器未自动配置

**原因**: `mcp.json` 文件格式不正确

**解决方案**:
1. 验证 `mcp.json` 是有效的 JSON 格式
2. 检查文件编码为 UTF-8
3. 确认文件位于 Power 根目录

## 配置文件位置参考

| 位置 | 路径 | 优先级 |
|------|------|--------|
| 用户级 | `~/.kiro/settings/mcp.json` | 低 |
| 工作区级 | `.kiro/settings/mcp.json` | 高 |
| Power 自动配置 | `.kiro/powers.mcp.json` | 动态生成 |

**说明**: 后者会覆盖前者,建议在用户级配置通用服务器,工作区级配置特定服务器。

## 最佳实践

1. **用户级配置**: 通用 MCP 服务器配置放在用户级
2. **工作区级配置**: 特定项目依赖的 MCP 服务器放在工作区级
3. **自动批准**: 对于 Power 中频繁使用的工具,配置 `autoApprove`
4. **备份配置**: 修改前备份 `mcp.json` 文件
5. **版本控制**: 将 `mcp.json` 添加到版本控制(移除敏感信息)

---

**注意**: 本文件由 Power 自动生成,用于说明 MCP 配置细节。