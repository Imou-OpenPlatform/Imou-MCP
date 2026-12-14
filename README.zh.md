[English](README.md)｜中文

# 乐橙 MCP

**连接乐橙摄像头与 AI，通过对话操作你的设备。**

乐橙 MCP 让支持 MCP 的 AI Agent 通过对话操作你账号下的乐橙设备。完成乐橙账号登录与授权后，Agent 可以查询设备、抓图、控制云台和动检设置，并查询智见告警。对话中不需要提供 `AppId`、`AppSecret`。

本仓库把乐橙官方远程 MCP 打包给 Gemini CLI 扩展画廊使用。仓库里只有指向托管 MCP 服务的配置，不包含服务端源码。

## 你可以用它做什么

### 设备状态一览

分页查询设备列表，汇总在线状态、型号、SD 卡与通道信息。

> 「帮我获取乐橙账号下在线设备列表，并按名称整理。」

### 远程抓图

对指定序列号发起抓图，返回图片地址。抓图地址短时有效，请及时使用。

> 「给客厅摄像头抓一张图。」

### 动检与云台

查询或调整动检开关、灵敏度与检测计划，控制云台转动。

> 「看一下前门摄像头的动检配置。」

### 智见告警与每日快看

按时间查询告警。如果设备已开通智见云存储或 AI 智见，还可以用关键词检索 AI 消息、查看日报与每日快看集锦。

> 「整理这台设备昨天有哪些和人相关的智见告警。」

## 快速开始

所用 Agent 需要支持 Streamable HTTP 方式的 MCP 和 OAuth。账号下需要已绑定设备，可以在乐橙 App 中完成。

### MCP 服务地址

| 区域 | MCP 地址 |
| --- | --- |
| 海外全球入口（默认） | `https://mcp.imoulife.com/mcp` |
| 海外，东亚 | `https://mcp-sg.imoulife.com/mcp` |
| 海外，中欧 | `https://mcp-fk.imoulife.com/mcp` |
| 海外，美西 | `https://mcp-vg.imoulife.com/mcp` |
| 国内（杭州区） | `https://mcp.imou.com/mcp` |

海外全球入口会根据你所在的位置解析到合适的区域服务器。本仓库的清单默认使用海外全球入口。

有些 AI 平台不跟随全球入口的跳转，可能提示地址无效或连接失败。遇到这种情况，请使用与账号数据中心一致的区域地址（控制台 → 基础信息 → 我的信息），删除原有连接，更换地址后重新授权。不要把全球入口和区域入口混用，因为 OAuth 不跨区。

### 方式一：从本仓库安装

**Gemini CLI：**

```bash
gemini extensions install https://github.com/Imou-OpenPlatform/Imou-MCP
```

MCP 服务连接时，在浏览器中完成乐橙账号登录与授权。

### 方式二：通过配置添加

适用于提供 MCP 配置文件或设置页的 Agent。合并下面的 JSON，按提示完成乐橙 OAuth 即可。`imou` 是连接名称，可以按产品要求改名。

```json
{
  "mcpServers": {
    "imou": {
      "type": "http",
      "url": "https://mcp.imoulife.com/mcp"
    }
  }
}
```

部分产品使用 `serverUrl` 而不是 `url`。远程地址保持不变：

```json
{
  "mcpServers": {
    "imou": {
      "serverUrl": "https://mcp.imoulife.com/mcp"
    }
  }
}
```

如果产品使用其他顶层键名，远程地址保持不变。

## 仓库结构

| 路径 | 用途 |
| --- | --- |
| `gemini-extension.json` | Gemini CLI 扩展清单（画廊要求放在仓库根目录） |
| `assets/logo.png` | 乐橙 logo（360×360 原图） |
| `README.md` / `README.zh.md` | 英文和中文说明 |

## 功能概览

工具名与 MCP 协议标识一致，返回为 JSON 字符串。

| 分类 | 工具名 | 能力说明 |
| --- | --- | --- |
| 设备 | `imou_device_list` | 分页查询设备列表与状态 |
| 设备 | `imou_device_batch_detail` | 按序列号批量查询设备详情（1～50 台） |
| 操作 | `imou_operate_snapshot` | 设备抓图，返回图片 URL |
| 操作 | `imou_operate_ptz` | 云台转向与变倍 |
| 动检 | `imou_motion_detection_enabled_get` / `_set` | 读取或设置动检开关 |
| 动检 | `imou_motion_detection_sensitivity_get` / `_set` | 读取或设置动检灵敏度 |
| 动检 | `imou_motion_detection_plan_get` / `_set` | 读取或设置动检时间段 |
| 智见 | `imou_alarm_message_list` | 时间范围内的告警消息列表（含 AI 描述） |
| 智见 | `imou_alarm_message_search` | 关键词检索历史智见消息 |
| 智见 | `imou_alarm_daily_report` | 按日统计与 AI 安全风险分析 |
| 智见 | `imou_alarm_ai_feedback` | 反馈 AI 描述是否准确 |
| 智见 | `imou_daily_quick_view` | 每日快看（录像或图片集锦） |

## 常见问题

### 哪些 AI Agent 可以用？

凡是支持 MCP（Streamable HTTP、OAuth 与 Bearer 注入）的 Agent 都可以连接乐橙 MCP。同一个 Agent 上添加一个乐橙连接即可。

### MCP 与开放平台 OpenAPI 的区别？

MCP 面向对话式 Agent，服务端使用你已 OAuth 授权的乐橙身份调用开放平台，并以标准工具对外暴露。自建后端、批量或多租户场景应直接集成 OpenAPI。

### 提示地址无效或连接失败？

多数情况是平台不跟随海外全球入口的跳转。请在控制台 → 基础信息 → 我的信息查看数据中心，删除已有的乐橙 MCP 连接，填入对应的区域地址后重新完成 OAuth。

### 未授权或返回 401？

在所用 Agent 中重新完成乐橙 OAuth。如果问题仍然存在，请确认配置的地址与账号数据中心一致。支持刷新的 Agent 通常会自动续期，否则令牌过期后需要再次授权。

### 智见工具不可用？

确认设备通道已开通智见云存储或 AI 智见套餐，且序列号、通道号正确。

## 数据与隐私

由你决定在哪个 Agent 上连接乐橙 MCP，以及授权哪个乐橙账号。OAuth 完成后，Agent 在已授权范围内可以访问对应的设备数据；对话中触发的写操作（如云台、动检）会写回设备或账号配置。

使用前请阅读乐橙开放平台的[协议与合规](https://open.imou.com/document/platform/compliance/)，并了解所用 AI 平台如何处理对话与工具调用数据。请只在可信的平台上授权连接。

## 相关文档

- 国内：[AI 助手接入乐橙 MCP](https://open.imou.com/document/solutions/mcp/)
- 海外：[Connect AI assistants to Imou MCP](https://open.imoulife.com/book/07-solutions/02.ai-assistant-mcp.html)
