# 大衍易藏 Remote MCP 与官方 Skill 接入指南

- **MCP Endpoint（Streamable HTTP / JSON-RPC 2.0）**：`https://api.askdayan.com/mcp`
- **鉴权方式**：免费公开只读，无需 API Key（内置单段限额与每分钟 30 次 IP 滑动窗口防刷库限流）
- **在线文档**：https://askdayan.com/yicang/mcp/
- **官方 Skill 裸链**：https://askdayan.com/yicang/skill/SKILL.md
- **官方 Skill 压缩包**：https://askdayan.com/yicang/skill/dayan-yicang.zip
- **公开 Skill 仓库**：https://github.com/corlin/dayan-yicang-skill

---

## 一、客户端 MCP 接入方式

### 1. WorkBuddy / Cherry Studio / Trae / 豆包（图形界面添加）

在客户端的「MCP 服务器 / 扩展工具」设置中选择 **新增远程 MCP**，填写以下 3 项即可：

- **名称**：`dayan-yicang`（或「大衍易藏」）
- **传输类型**：`Streamable HTTP`（部分客户端显示为 `HTTP`）
- **服务地址（URL）**：`https://api.askdayan.com/mcp`
- **认证 / Headers**：留空（无需任何 API Key）

若该客户端使用 JSON 配置文件：

```json
{
  "mcpServers": {
    "dayan-yicang": {
      "type": "streamable-http",
      "url": "https://api.askdayan.com/mcp"
    }
  }
}
```

> 注：如果客户端不识别 `"type": "streamable-http"`，可改为 `"type": "http"` 或直接省略 `type` 字段，仅保留 `"url": "https://api.askdayan.com/mcp"`。

### 2. Antigravity / Cursor / Windsurf（`mcp.json`）

```json
{
  "mcpServers": {
    "dayan-yicang": {
      "url": "https://api.askdayan.com/mcp"
    }
  }
}
```

### 3. Claude Code CLI

```bash
claude mcp add --transport http dayan-yicang https://api.askdayan.com/mcp
```

---

## 二、官方 Agent Skill 安装方式

### 方式 1：一行命令安装（支持 Claude Code / Cursor / Antigravity / WorkBuddy 等）

```bash
npx skills add corlin/dayan-yicang-skill
```

### 方式 2：上传标准技能包（支持豆包 / Claude Desktop / WorkBuddy 图形导入）

1. 下载官方技能包：https://askdayan.com/yicang/skill/dayan-yicang.zip
2. 在客户端「技能 / Skills」管理页选择导入压缩包并上传即可。

### 方式 3：直接读取裸链或 MCP Resource

- 裸链：`https://askdayan.com/yicang/skill/SKILL.md`
- MCP 内置资源：`resources/read` 传入 `uri: "yicang://skill"`

---

## 三、快速命令行验证（`curl`）

### 查看服务发现信息

```bash
curl -s https://api.askdayan.com/mcp | jq .
```

### 列出全部 12 个工具

```bash
curl -s -X POST https://api.askdayan.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' | jq .
```

### 调用示例：跨两派六宗对读乾卦九三

```bash
curl -s -X POST https://api.askdayan.com/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "compare_schools",
      "arguments": { "hexagram": "乾", "line": "三" }
    }
  }' | jq -r '.result.content[0].text'
```

### 调用示例：通过 MCP 读取官方 Skill 全文

```bash
curl -s -X POST https://api.askdayan.com/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "resources/read",
    "params": { "uri": "yicang://skill" }
  }' | jq -r '.result.contents[0].text'
```
