# 创建 APICORE v2.1 规范的API配置文件
最近更新：2026年08月01日

## 写在前面
APICORE v2 规范旨在通过单个 JSON 文件定义**从简单到复杂**的 API 交互逻辑。研发团队通过充分学习 _“可选复杂性”_ 的设计哲学，为规范带来了更多可选的高级配置字段——你可以像 v1 一样仅用几行配置描述一个简单接口，也可以利用高级特性构建包含认证、重试机制和多端点集合的复杂应用。APICORE v2.1 规范在 v2.0 的基础上进行了多项重要增强。

## 更新日志 (Changelog)
- **v2.0 → v2.1 主要变更：**
  1. 新增 `configs.request.body_type` 字段，明确 POST/PUT/PATCH 请求体格式
  2. 扩展 `{{parameters.name}}` 插值作用域，支持 `link` 字段路径参数
  3. 新增 `response.media` 多媒体结构（兼容 `image`），支持音频/视频/文本等输出
  4. 厘清 `configs.retry` 与 `handlers.retry` 的触发边界与优先级
  5. 统一参数基础 Meta 契约（Base Parameter Schema）
  6. 新增配置文件元数据字段：`id`, `version`, `author`, `license`, `repository`, `updated_at`
  7. 新增 `$schema` 支持，启用 IDE 自动补全与实时校验
  8. UI 文本字段（`friendly_name`, `intro`, `tooltip` 等）支持国际化 (i18n) 语言字典
  9. 新增 `configs.polling` 异步轮询接口支持
  10. 新增 `parameters[].show_if` 参数条件联动/显隐
  11. 明确 `enum` 类型区分 `options`（可选值列表）与 `value`（默认选中值）
  12. 强化 `run` 操作安全风险隔离规范
  13. 验证脚本增强：支持 JSON/YAML/TOML 全格式校验

## 目录
1. [配置文件结构概述](#1-配置文件结构概述)

2. [基本配置字段](#2-基本配置字段)

3. [请求配置详解*](#3-请求配置详解)

4. [参数配置详解*](#4-参数配置详解)

5. [响应结果处理配置详解*](#5-响应结果处理配置详解)

6. [响应配置详解](#6-响应配置详解)

7. [完整示例](#7-完整示例)

8. [IDE 自动补全与 JSON Schema](#8-ide-自动补全与-json-schema)

**全文中，标有 `*` 的章节标题为 v2 新增的显著特性部分，标有 `**` 的为 v2.1 新增特性。你需要格外注意此部分与旧版本的区别。**

## 1. 配置文件结构概述

与 v1 一样，APICORE v2 的配置文件**通常**为JSON格式，文件扩展名为 `.api.json` 。

而在 v2 中，我们添加了对YAML和TOML格式的支持，其文件扩展名为 `.api.yaml` 或 `.api.toml` 。

若要查看不同格式的示例，你可以跳转到 [完整示例](#7-完整示例) ，本文中提供的示例多数为JSON格式。其包含以下主要部分：

```json
{
  "$schema": "https://raw.githubusercontent.com/SRON-org/APICORE-2/refs/heads/main/APICORE.v2.Schema.json",
  "id": "",
  "version": "",
  "author": "",
  "license": "",
  "repository": "",
  "updated_at": "",
  "friendly_name": "",
  "intro": "",
  "icon": "",
  "link": "",
  "func": "",
  "APICORE_version": "",
  "configs": {}, 
  "parameters": [],
  "handlers": {},
  "response": {}
}
```

| 字段名 | 必需 | 数据类型 | 描述 |
|--------|------|----------|------|
| `$schema` | 否 | 字符串 | JSON Schema URL，用于 IDE 自动补全与实时校验 |
| `id` | 否 | 字符串 | 配置文件唯一标识符 (Slug / Unique ID)，由相应的应用程序在读取时自动更新 |
| `version` | 否 | 字符串 | 配置文件自身的语义化版本 (SemVer)，如 `"1.2.0"` |
| `author` | 否 | 字符串 | 配置文件作者/贡献者 |
| `license` | 否 | 字符串 | 配置文件开源协议 |
| `repository` | 否 | 字符串 | 源码/维护仓库地址 URL |
| `updated_at` | 否 | 字符串 | 配置文件最后更新日期 (ISO 8601 格式，如 `"2026-08-01"`) |
| `friendly_name` | 是 | 字符串 \| 对象 | API接口名称，支持 [国际化 (i18n)](#国际化-i18n-支持) |
| `intro` | 否 | 字符串 \| 对象 | API接口简介，支持 [国际化 (i18n)](#国际化-i18n-支持) |
| `icon` | 否 | 字符串 | API接口图标URL |
| `link` | 是 | 字符串 | API接口地址，**支持 `{{parameters.name}}` 路径参数插值** |
| `func` | 是 | 字符串 | HTTP请求方法 (`GET`, `POST`, `PUT`, `DELETE`等) |
| `APICORE_version` | 是 | 字符串 | 使用的APICORE版本 (当前为 `"2.1"`) |
| `configs` | 否 | 对象 | **API请求行为配置** |
| `parameters` | 是 | 数组 | API请求参数的配置列表 |
| `handlers` | 否 | 对象 | **API针对不同状态的响应结果进行处理的行为配置** |
| `response` | 是 | 对象 | API响应解析配置 |

### 国际化 (i18n) 支持

APICORE v2.1 中所有面向 UI 展示的描述类字段均支持**"兼容模式"**：既支持直接写字符串（向下兼容），也支持传入语言字典对象。

```json
// 方式 A：单语言（向下兼容）
"friendly_name": "画风选择"

// 方式 B：多语言（推荐社区采用）
"friendly_name": {
  "zh-CN": "画风选择",
  "en-US": "Style Selection",
  "ja-JP": "画风の選択"
}
```

支持 i18n 的字段包括：
- 根节点：`friendly_name`, `intro`
- 参数节点：`friendly_name`, `placeholder`, `tooltip`, `friendly_value`, `friendly_options`
- handlers 节点：`message`
- response.others 节点：`friendly_name`
- response.others[].data 节点：`friendly_name`

## 2. 基本配置字段

### `friendly_name` - API接口名称
- 用于用户界面显示，**支持 [国际化 (i18n)](#国际化-i18n-支持)**
- 示例（单语言）：`"friendly_name": "API_EXAMPLE"`
- 示例（多语言）：
```json
"friendly_name": {
  "zh-CN": "SuperAI 绘图",
  "en-US": "SuperAI Image Generator"
}
```

### `intro` - API接口简介
- 用于用户界面显示，**支持 [国际化 (i18n)](#国际化-i18n-支持)**
- 示例：`"intro": "示例 API 配置文件"`

### `icon` - API接口图标URL
- 用于用户界面显示
- 示例：`"icon": "https://github.com/user-attachments/assets/83078bfd-fb6a-4ffd-90b2-27bf7f611bf9"`

### `link` - API接口地址
- 必须包含完整URL，包括协议 (`http://`或`https://`)
- **新增：支持 `{{parameters.name}}` 路径参数插值**，例如 RESTful API 路径：
  ```json
  "link": "https://api.example.com/v2/users/{{parameters.user_id}}/status"
  ```
- 示例：`"link": "https://api.example.com/generate"`

### `func` - HTTP请求方法
- 必须使用标准HTTP方法，全部大写
- 示例：`"func": "POST"`

### `APICORE_version` - 版本标识
- 当前为 `"APICORE_version": "2.1"`
- 用于兼容性检查和未来版本升级

## 3. 请求配置详解
`configs`字段是 v2 的一大亮点，它允许你定义 HTTP 请求的行为:

```json
"configs": {
  "request": {
    "body_type": "json",
    "body_template": {
      "style": "{{parameters.style}}",
      "prompt": "{{parameters.prompt}}"
    },
    "headers": {
      "User-Agent": "APICore-Client/2.1",
      "Authorization": "Bearer {{parameters.api_key}}",
      "X-Custom-header": "{{parameters.other_header}}",
    },
    "timeout_ms": 30000
  },
  "retry": {
    "count": 3,
    "delay_ms": 1000 
  },
  "rate_limit":{ 
    "frequency": 60, 
    "per": "min"
  },
  "polling": {
    "interval_ms": 2000,
    "timeout_ms": 120000,
    "check_link": "https://api.example.com/v2/task/{{response.task_id}}",
    "status_path": "data.status",
    "success_value": "SUCCEEDED",
    "failed_value": "FAILED"
  }
}
```

### 配置对象字段说明

#### request 对象

request 表示 HTTP 请求的配置项，包括请求体格式、请求头、超时时间等。

| 字段 | 必需 | 数据类型 | 描述 |
|------|------|----------|------|
| `body_type`** | 否 | 字符串 | 请求体格式类型，仅对 `POST`/`PUT`/`PATCH` 生效，可选值：`"json"` (默认) \| `"form-data"` \| `"x-www-form-urlencoded"` \| `"raw"` |
| `body_template`** | 否 | 对象 \| 字符串 | 自定义请求体模板（动态构建复杂 Body），当 `body_type` 为 `"raw"` 时为字符串，否则为对象结构，支持 `{{parameters.name}}` 插值 |
| `headers` | 否 | 对象 | HTTP请求头 |
| `headers.User-Agent` | 否 | 字符串 | HTTP请求头的 `User-Agent` 字段值 (缺省值为浏览器默认值) |
| `headers.Authorization` | 否 | 字符串 | HTTP请求头的`Authorization` 字段值 (缺省值为空) |
| `headers.X-Custom-header` | 否 | 字符串 | 其他自定义的 HTTP 请求头字段值，将 `X-Custom-header` 改为实际的请求头的字段名，后面也可追加更多自定义请求头字段 |
| `timeout_ms` | 否 | 整数 | 请求超时的毫秒数 (缺省值为`30000`) |

> **`body_type` 各类型说明：**
> - `"json"`（默认）：参数将被序列化为 JSON 对象，请求头自动附加 `Content-Type: application/json`
> - `"form-data"`：参数将以 `multipart/form-data` 格式打包，适合上传文件
> - `"x-www-form-urlencoded"`：参数将以 `key1=value1&key2=value2` 格式编码
> - `"raw"`：原始请求体，需配合 `body_template` 使用，适合非标准格式

#### retry 对象

retry 表示在请求**未收到响应/连接超时/网络断开**（即超过 `request` 字段中指定的超时毫秒数 `timeout_ms`）时的自动重试机制。

> **触发条件：**
> - ❌ **HTTP 已返回响应（即使是 4xx/5xx 状态码）→ 不触发 configs.retry**，将根据 `handlers` 字段中定义的不同 HTTP 状态码所对应的操作进行重试，详情参考 [响应结果处理配置详解](#5-响应结果处理配置详解)。
> - ✅ **请求超时/网络断开/连接失败 → 触发 configs.retry**
>
> 若需要针对特定 HTTP 状态码（如 `429 Too Many Requests`）重试，请在 `handlers` 中配置 `"action": "retry"`。

| 字段 | 必需 | 数据类型 | 描述 |
|------|------|----------|------|
| `count` | 否 | 整数 | 最大重试次数 (缺省值为`3`) |
| `delay_ms` | 否 | 整数 | 每次重试之间的延迟毫秒数 (缺省值为`10000`) |

#### rate_limit 对象

rate_limit 表示对API进行请求的频率限制

| 字段 | 必需 | 数据类型 | 描述 |
|------|------|----------|------|
| `frequency` | 否 | 整数 | 允许请求的最大次数 (缺省值为无上限) |
| `per` | 否 | 字符串 | 时间单位 (`sec`, `min`, `hour`, `day`) (缺省值为`min`) |

#### polling 对象** (异步轮询支持)

`polling` 用于支持 AIGC 领域常见的**异步任务模式**（如 Midjourney、Sora、ComfyUI、WanX 等耗时 API）：
1. 首次请求 `POST /v1/draw` → 立即返回 `task_id`
2. 客户端每隔指定间隔请求 `GET /v1/task/{{task_id}}` 轮询状态
3. 直至状态变为成功值，才从最终响应中提取输出

| 字段 | 必需 | 数据类型 | 描述 |
|------|------|----------|------|
| `interval_ms` | 是 | 整数 | 轮询间隔毫秒数 |
| `timeout_ms` | 是 | 整数 | 轮询总超时毫秒数 |
| `check_link` | 是 | 字符串 | 轮询请求的 URL，支持 `{{response.xxx}}` 引用首次响应提取的数据 |
| `status_path` | 是 | 字符串 | 轮询响应中状态字段的 JSON 路径，如 `"data.status"` |
| `success_value` | 是 | 任意 | 表示任务成功的状态值匹配 |
| `failed_value` | 否 | 任意 \| 数组 | 表示任务失败的状态值匹配（支持单个值或多个值数组），匹配后停止轮询并报错 |

### 参数特殊规则
在 configs 对象的部分字段中，我们可以使用 `{{parameters.name}}` 语法引用用户输入的参数。这使得 API Key、Token 等敏感信息的传递变得极其灵活。

**有效作用域：**
1. `request.headers` 中的所有字段（`User-Agent`、`Authorization`、自定义 Header 等）
2. `request.timeout_ms`
3. `request.body_template`（若使用）
4. **根节点 `link` 字段（URL 路径参数，如 `/users/{{parameters.user_id}}`）**
5. `polling.check_link`（同时支持 `{{response.xxx}}` 引用首次响应）

## 4. 参数配置详解

`parameters`是一个数组，包含多个参数配置对象。v2 在保留 v1 字段的基础上，增加了参数条件联动、选项/默认值分离等特性：

```json
"parameters": [
  {
    "enable": true, 
    "name": "",
    "type": "",
    "required": true,
    "value": null,
    "placeholder": "",
    "text_secret": false,
    "friendly_name": "",
    "min_value": null,
    "max_value": null,
    "split_str": null,
    "show_if": {
      "parameter": "other_param",
      "equals": true
    }
  }
]
```

### 参数对象字段说明

#### 通用基础 Meta 契约 (Base Parameter Schema)**

无论参数类型是标准类型还是自定义类型，**必须继承**以下基础属性：

| 字段 | 必需 | 数据类型 | 默认值 | 描述 |
|------|------|----------|--------|------|
| `name` | 当HTTP请求方法不为 GET, HEAD 时 | 字符串 | - | 参数关键字（HTTP 方法为 GET/HEAD 时可缺省） |
| `type` | 是 | 字符串 | - | 标准参数类型 (`integer`, `number`, `boolean`, `list`, `string`, `enum`) 或自定义类型的名称 |
| `friendly_name` | 是 | 字符串 \| 对象 | - | 参数**在用户界面显示的友好名称**，**支持 [国际化 (i18n)](#国际化-i18n-支持)** |
| `value` | 是 | 类型相关 | - | 参数的默认值/当前值（新：当类型为 `enum` 时， `value` 仅表示**当前默认选中值**，而非可选列表） |
| `required` | 否 | 布尔值 | `true` | 参数是否必需 |
| `enable` | 否 | 布尔值 | `true` | 参数是否显示在用户界面上（为 false 时使用 `value` 默认值） |

完整扩展字段说明：

| 字段 | 必需 | 数据类型 | 描述 |
|------|------|----------|------|
| `placeholder` | 否 | 字符串 \| 对象 | 参数在用户界面的输入框上显示的提示字符或占位符 (仅`string`类型有效)，支持 i18n |
| `text_secret` | 否 | 布尔值 | 是否将参数值显示为密码掩码 (缺省值为`false`, 仅`string`类型有效) |
| `tooltip` | 否 | 字符串 \| 对象 | 当用户将鼠标或手指悬停在参数在用户界面的输入框上时显示的提示信息，支持 [国际化 (i18n)](#国际化-i18n-支持) |
| `friendly_value` | **弃用** | 列表 | **请使用 `friendly_options` 配合 `options`**（保留向下兼容） |
| `options`** | `enum` 类型必需 | 列表 | 参数的**可选值列表**（v2.1 新增，`enum` 类型必备） |
| `friendly_options`** | `enum` 类型建议 | 列表 | 参数可选值**在用户界面显示的友好名称**，与 `options` 一一对应，支持 [国际化 (i18n)](#国际化-i18n-支持) |
| `min_value` | `integer`, `number` 类型**建议** | 整数 | 最小值 (仅`integer`和`number`类型有效) |
| `max_value` | `integer`, `number` 类型**建议** | 整数 | 最大值 (仅`integer`和`number`类型有效) |
| `split_str` | `list` 类型必需 | 字符串 | 列表分割符 (仅`list`类型有效) |
| `show_if`** | 否 | 对象 | **参数条件联动/显隐**（UI 渲染条件），仅当条件满足时此参数才显示 |

#### `show_if` 参数条件联动说明**

用于实现"用户选择了模式 A，才显示高级参数 X"的简单条件联动：

```json
{
  "name": "lora_weight",
  "type": "number",
  "friendly_name": "LoRA 权重",
  "show_if": {
    "parameter": "enable_lora",
    "equals": true
  }
}
```

支持的条件判断：

| 条件键 | 数据类型 | 描述 |
|--------|----------|------|
| `parameter` | 字符串 | 要监听的目标参数 `name` |
| `equals` | 任意 | 当目标参数值 **等于** 该值时，当前参数显示 |
| `in` | 数组 | 当目标参数值 **属于** 该数组任意元素时，当前参数显示 (如 `in: ["true", "false"]` 表示目标参数值必须是 `true` 或 `false` 中的任意一个) |

> 注：`show_if` 仅控制 UI 显隐，不影响参数值的实际提交逻辑。当条件不满足被隐藏时，仍按 `value` 默认值提交。

### **参数特殊规则**
1. 当 `enable` 为 **false** 时，参数不会显示在用户界面上供用户修改。在请求时，会直接使用 `value` 内的值
2. `enable` 在 `type` 为 `enum` 时无法生效，因为 `enum` 要求必须在列表中选择一个值，强行指定 `enable` 为 **false** 可能导致意外的错误
3. 当API的HTTP请求方法是 `GET` 或 `HEAD` 时，参数 `name` 可以缺省，因为当HTTP请求方法为这二者时，会优先将所有参数填充到URL中
4. 当参数 `name` 缺省时，其值会被直接追加到 `link` 后面。如：

```json
    "link": "https://image.example.ai/prompt/",
    "func": "GET",
    "APICORE_version": "2.1",
    "parameters": [
      {
        "type": "string",
        "value": "beautiful_girl",
        "required": false,
        "friendly_name": "描述你的图片（英语）",
        "min_value": null,
        "max_value": null,
        "split_str": null
      },
      {
        "name": "nologo",
        "friendly_name": "是否包含logo",
        "type": "enum",
        "required": true,
        "options": ["true", "false"],
        "friendly_options": ["不包含", "包含"],
        "value": "true",
        "min_value": null,
        "max_value": null,
        "split_str": null
      }
    ]
```

生成时使用填充后的URL：`https://image.example.ai/prompt/beautiful_girl?nologo=true`

5. `required` 的作用是判断当此参数的用户输入为空时，是否仍要将空值传递给接口
6. `split_str` 当HTTP请求方法是 `GET` 或 `HEAD` 时，如何在URL中填充每个值并加以区分。如当参数 `tag` 的 `split_str` 为 `|` 时，填充后的URL：`https://api.example.ai/setu/v2?tag=girl|cute|smile`

### 参数类型的可扩展性*

在 APICORE v2.1 中，我们允许开发者在规范规定的 6 种标准参数类型之外规定自定义的参数类型，未来的 Python 解析器也将支持读取支持自定义的参数类型，**但这意味着解析器可能将不会校验扩展字段的有效性，而需要开发者在自己的程序中自行实现**。你可以将 `parameters` 字段的 `type` 填写为自定义的参数类型名称，并自定义其解析规则。

> **扩展字段要求**：自定义参数类型**必须**包含 [通用基础 Meta 契约](#通用基础-meta-契约-base-parameter-schema) 中规定的全部必填字段（`type`, `friendly_name`, `value`, `required`, `enable`）。

你可以这样自定义你的参数类型：

#### JSON 格式
```json
{
  "enable": true,
  "name": "custom",
  "type": "Custom-Type",
  "required": true,
  "tooltip": "生成图片的颗粒度，范围为0.01-0.99",
  "friendly_name": "颗粒度",
  "value": 0.5,
  "custom_key": "custom_value",
  "custom_keys": {
      "key1": 0,
      "key2": []
  }
}
```

#### YAML 格式
```yaml
enable: true
name: custom
type: Custom-Type
required: true
tooltip: 生成图片的颗粒度，范围为0.01-0.99
friendly_name: 颗粒度
value: 0.5
custom_key: custom_value
custom_keys:
  key1: 0
  key2: []
```

#### TOML 格式
```toml
enable = true
name = "custom"
type = "Custom-Type"
required = true
tooltip = "生成图片的颗粒度，范围为0.01-0.99"
friendly_name = "颗粒度"
value = 0.5
custom_key = "custom_value"

[custom_keys]
key1 = 0
key2 = []
```

在解析器中，你可以这样提取你的自定义参数类型的配置：

```python
from APICORE import APICORE
cfg: APICORE = APICORE("config.json").init()
value = cfg.parameters[0].custom_key
key1 = cfg.parameters[0].custom_keys["key1"]

# 未来有可能支持的新的语法，目前请勿使用
value = cfg.parameters.custom.custom_key # 通过 cfg.parameters.name 进行访问
key1 = cfg.parameters.custom.custom_keys["key1"]
```

对于自定义的参数类型，其他遵顼标准 APICORE v2.1 规范开发的应用程序可能无法正常识别。最终能否动态构建有效的 UI 界面并完成API的请求，取决于该程序的开发者是否在自己的程序中完整实现了对自定义参数类型的解析。

### 不同标准参数类型的配置要求

#### `integer`(整数)
```json
{
    "enable": true,
    "name": "",
    "type": "integer",
    "required": true,
    "tooltip": "生成的图片数量，范围为1-10",
    "value": 5,
    "friendly_name": "生成数量",
    "min_value": 1,
    "max_value": 10,
    "split_str": null
}
```

#### `number`(浮点数)
```json
{
    "enable": true,
    "name": "",
    "type": "number",
    "required": true,
    "tooltip": "生成图片的颗粒度，范围为0.01-0.99",
    "value": 0.45,
    "friendly_name": "颗粒度",
    "min_value": 0.01,
    "max_value": 0.99,
    "split_str": null
}
```

#### `boolean`(布尔值)
```json
{
    "enable": true,
    "name": "",
    "type": "boolean",
    "required": true,
    "tooltip": "是否年龄大于20",
    "value": false,
    "friendly_name": "年龄是否大于20",
    "min_value": null,
    "max_value": null,
    "split_str": null
}
```

#### `list`(列表)
```json
{
    "enable": true,
    "name": "",
    "type": "list",
    "required": true,
    "tooltip": "选择你喜欢的水果",
    "value": ["apple", "banana", "orange"],
    "friendly_name": "水果选择",
    "min_value": null,
    "max_value": null,
    "split_str": "&"
}
```

#### `string`(字符串)
```json
{
    "enable": true,
    "name": "",
    "type": "string",
    "required": false,
    "tooltip": "请输入你的姓名",
    "value": "",
    "placeholder": "SRInternet",
    "text_secret": false,
    "friendly_name": "姓名",
    "min_value": null,
    "max_value": null,
    "split_str": null
}
```

#### `enum`(枚举)

**重要变更：区分 `options`（可选值列表）与 `value`（默认选中值）**

| 字段 | 含义 |
|------|------|
| `options` | **全部可选项列表**（数组） |
| `friendly_options` | 可选项的 UI 友好名称数组（与 `options` 一一对应，支持 i18n） |
| `value` | **当前默认选中的单个值**（非数组，必须在 `options` 中存在，且必须与 `options` 中的值类型一致） |

```json
{
    "enable": true,
    "name": "",
    "type": "enum",
    "required": true,
    "tooltip": "请选择下载来源",
    "options": ["1", "2", "3"],
    "friendly_options": ["选项1", "选项2", "选项3"],
    "value": "1",
    "friendly_name": "下载来源",
    "min_value": null,
    "max_value": null,
    "split_str": null
}
```

> **向下兼容说明**：v2.0 中将 `value` 写为数组（作为可选列表）的写法仍可解析，但应用程序应发出警告并提示迁移至 `options` + `value` 分离写法。

## 5. 响应结果处理配置详解

`handlers`对象定义了在面对不同的 HTTP 状态码时要执行的操作：

```json
"handlers": {
  "200": {
  "action": "response"
},
  "201": {
    "action": "success",
    "extract": {
        "id": "data.id"
    },
    "message": "资源创建成功\n资源ID: {{id}}"
  },
  "401": {
    "action": "error",
    "message": "API Key 无效或已过期\n请检查设置。"
  },
  "404": {
    "action": "message",
    "message": "资源未找到"
  },
  "429": {
    "action": "retry",
    "count": 3,
    "delay_ms": 1000,
    "message": "请求频率过快\n请等待，将在稍后重试"
  },
  "default": {
    "action": "return"
  }
}
```

| 字段 | 必需 | 数据类型 | 描述 |
|------|------|----------|------|
| `action` | 是 | 字符串 | 操作类型 (`response`, `success`, `warning`, `error`, `message`, `browser`, `run`, `retry`, `return`) |

### 不同操作类型的配置要求

#### `response`操作

- 当 `action` 为 `response` 时，程序将进行图像/多媒体和其他数据的提取。**配置文件中必须包含 `response` 对象**。
- `response` 对象定义了如何从API响应中提取图像/多媒体和其他数据，详情参考[响应配置详解](#6-响应配置详解)。

```json
"200": {
  "action": "response"
}
```

#### `success`操作

- 当 `action` 为 `success` 时，程序将展示一个 ✅成功 的消息气泡。

| 字段 | 必需 | 数据类型 | 描述 |
|------|------|----------|------|
| `extract` | 否 | 对象 | 从响应中提取数据的配置，[**请注意书写规范**](https://github.com/SRON-org/APICORE/wiki/Complex-Configuration) |
| `message` | 是 | 字符串 \| 对象 | 自定义成功消息，**支持 [国际化 (i18n)](#国际化-i18n-支持)**，并允许在消息中使用在 `extract` 字段中提取到的数据。其中，`message` 的第一行文本将显示为消息标题。如果 `message` 中没有包含换行符，则第一行文本将作为消息内容，消息标题为 "成功"。 |

```json
"201": {
  "action": "success",
  "extract": {
      "id": "data.id"
  },
  "message": "资源创建成功\n资源ID: {{id}}"
}
```

- 如示例所示，`"message": "资源创建成功\n资源ID: {{id}}"` 中，`{{id}}` 会被 `extract` 中提取到的 `data.id` 替换。
- 如果没有提取到 `data.id` 或 `extract` 字段下没有定义 `id`，则 `{id}` 将会被以原始字符串的形式直接展示而不会被替换。

#### `warning`操作

- 当 `action` 为 `warning` 时，程序将展示一个 ⚠️警告 的消息气泡。

| 字段 | 必需 | 数据类型 | 描述 |
|------|------|----------|------|
| `extract` | 否 | 对象 | 从响应中提取数据的配置，[**请注意书写规范**](https://github.com/SRON-org/APICORE/wiki/Complex-Configuration) |
| `message` | 是 | 字符串 \| 对象 | 自定义警告消息，**支持 [国际化 (i18n)](#国际化-i18n-支持)**，并允许在消息中使用在 `extract` 字段中提取到的数据。其中，`message` 的第一行文本将显示为消息标题。如果 `message` 中没有包含换行符，则第一行文本将作为消息内容，消息标题为 "警告"。 |

```json
"404": {
  "action": "warning",
  "extract": {
      "message": "error.message"
  },
  "message": "资源未找到\n错误信息: {{message}}"
}
```
- 如示例所示，`"message": "资源未找到\n错误信息: {{message}}"` 中，`{{message}}` 会被 `extract` 中提取到的 `error.message` 替换。
- 如果没有提取到 `error.message` 或 `extract` 字段下没有定义 `message`，则 `{message}` 将会被以原始字符串的形式直接展示而不会被替换。

#### `error`操作

- 当 `action` 为 `error` 时，程序将展示一个 ❌错误 的消息气泡。

| 字段 | 必需 | 数据类型 | 描述 |
|------|------|----------|------|
| `extract` | 否 | 对象 | 从响应中提取数据的配置，[**请注意书写规范**](https://github.com/SRON-org/APICORE/wiki/Complex-Configuration) |
| `message` | 是 | 字符串 \| 对象 | 自定义错误消息，**支持 [国际化 (i18n)](#国际化-i18n-支持)**，并允许在消息中使用在 `extract` 字段中提取到的数据。其中，`message` 的第一行文本将显示为消息标题。如果 `message` 中没有包含换行符，则第一行文本将作为消息内容，消息标题为 "错误"。 |

```json
"401": {
  "action": "error",
  "extract": {
      "error": "error.message"
  },
  "message": "API Key 无效或已过期\n错误信息: {{error}}"
}
```
- 如示例所示，`"message": "API Key 无效或已过期\n错误信息: {{error}}"` 中，`{{error}}` 会被 `extract` 中提取到的 `error.message` 替换。
- 如果没有提取到 `error.message` 或 `extract` 字段下没有定义 `error`，则 `{error}` 将会被以原始字符串的形式直接展示而不会被替换。

#### `message`操作

- 当 `action` 为 `message` 时，程序将展示一个弹窗。

| 字段 | 必需 | 数据类型 | 描述 |
|------|------|----------|------|
| `extract` | 否 | 对象 | 从响应中提取数据的配置，[**请注意书写规范**](https://github.com/SRON-org/APICORE/wiki/Complex-Configuration) |
| `message` | 是 | 字符串 \| 对象 | 自定义消息，**支持 [国际化 (i18n)](#国际化-i18n-支持)**，并允许在消息中使用在 `extract` 字段中提取到的数据。其中，`message` 的第一行文本将显示为弹窗标题。如果 `message` 中没有包含换行符，则第一行文本将作为弹窗内容，弹窗标题为 "提醒"。 |

```json
"404": {
  "action": "message",
  "extract": {
      "message": "error.message"
  },
  "message": "资源未找到\n错误信息: {{message}}"
}
```
- 如示例所示，`"message": "资源未找到\n错误信息: {{message}}"` 中，`{{message}}` 会被 `extract` 中提取到的 `error.message` 替换。
- 如果没有提取到 `error.message` 或 `extract` 字段下没有定义 `message`，则 `{message}` 将会被以原始字符串的形式直接展示而不会被替换。

#### `browser`操作

- 当 `action` 为 `browser` 时，程序将在系统默认的浏览器中打开一个新标签页。

| 字段 | 必需 | 数据类型 | 描述 |
|------|------|----------|------|
| `extract` | 否 | 对象 | 从响应中提取数据的配置，[**请注意书写规范**](https://github.com/SRON-org/APICORE/wiki/Complex-Configuration) |
| `link` | 是 | 字符串 | 自定义打开的链接，并允许在链接中使用在 `extract` 字段中提取到的数据。 |

```json
"401": {
  "action": "browser",
  "extract": {
      "url": "detail.sign_in_url"
  },
  "link": "https://{{url}}"
}
```

#### `run`操作

- 当 `action` 为 `run` 时，程序将执行自定义的脚本。

| 字段 | 必需 | 数据类型 | 描述 |
|------|------|----------|------|
| `extract` | 否 | 对象 | 从响应中提取数据的配置，[**请注意书写规范**](https://github.com/SRON-org/APICORE/wiki/Complex-Configuration) |
| `script` | 是 | 字符串 | 自定义的脚本，并允许在脚本中使用在 `extract` 字段中提取到的数据。 |
| `front` | 否 | 布尔值 | 表示脚本是否在前台运行。（前台运行将打开一个新的终端窗口，缺省值为 `false`） |

```json
"200": {
  "action": "run",
  "extract": {
      "url": "detail.download_url"
  },
  "script": "curl -LO {{url}}",
  "front": true
}
```

> [!IMPORTANT]
> 
> run 操作会**执行任意系统命令，这带来了潜在的安全风险**。实现 APICORE v2 及以上版本的规范的应用程序必须对执行的脚本来源进行校验，或在执行前明确请求用户授权。我们建议默认禁用 run 操作，或将其置于沙箱环境中运行。

#### `retry`操作

- 当 `action` 为 `retry` 时，程序将尝试重新请求API。

> **触发条件：**
> - ✅ **已收到 HTTP 响应，但状态码匹配此 handler 规则（如 429）→ 触发 handlers.retry**
> - ❌ **请求超时/网络未响应 → 不触发 handlers.retry，应使用 configs.retry**

| 字段 | 必需 | 数据类型 | 描述 |
|------|------|----------|------|
| `count` | 是 | 整数 | 最大重试次数 (超过后将进入 default 情况下定义的 action 操作) |
| `delay_ms` | 是 | 整数 | 每次重试之间的延迟时间 (毫秒) |
| `extract` | 否 | 对象 | 从响应中提取数据的配置，[**请注意书写规范**](https://github.com/SRON-org/APICORE/wiki/Complex-Configuration) |
| `message` | 否 | 字符串 \| 对象 | 自定义的提示消息，**支持 [国际化 (i18n)](#国际化-i18n-支持)**。如果该字段存在且内容不为空，每一次重试时，将同时在程序中展示一条消息，消息内容为 `message` 字段中的内容。其中，`message` 的第一行文本将显示为消息标题。如果 `message` 中没有包含换行符，则第一行文本将作为消息内容，消息标题为 "重试"。|

```json
"429": {
  "action": "retry",
  "count": 3,
  "delay_ms": 1000,
  "extract": {
      "message": "$body"
  },
  "message": "请求频率过快，将在请稍后重试\n错误信息: {{message}}"
}
```

**注意：此处的 `extract` 字段表示提取 `response body` 中的数据，详见 [特殊情况](#使用-extract-字段的先决条件)** 

#### `return`操作

- 当 `action` 为 `return` 时，程序将不执行任何操作。**我们不推荐使用 `return` 操作，这样用户可能会感到疑惑，因为他们在点击按钮后没有任何反馈。**

```json
"500": {
  "action": "return"
}
```

### 特殊情况

#### 进入 `default` 操作的情况

- 如果相应的 HTTP 状态码在 `handlers` 中没有定义，程序将进入 `default` 操作。
- 当**同一状态码**的 `action` 字段为 `retry` 时，程序将根据 `count` 字段中的值进行重试。超过 `count` 次后，程序将进入 `default` 操作。
(例如: `429` 状态码的 `action` 字段为 `retry`，`count` 字段为 `3`，则程序将重试 `3` 次后，如果状态码依旧为 `429`，则程序将进入 `default` 操作。如果没有定义 `default` 操作，则将根据程序的默认行为进行报错。)

#### 使用 `extract` 字段的先决条件

- 确保此状态码下的API返回的内容为 `JSON` 格式或可以被格式化为 `JSON` 格式的字符串。
- **在某些情况下 (例如：`default` 情况)，你可以将 `extract` 字段设置为 `$body` 或 `$status` 来提取 response body 的纯文本或状态码。**
- 如果根据 `extract` 字段提取到的数据为空或 `extract` 字段下没有定义相关字段，则 `message` 字段中的内容将被直接展示而不会被替换。如果提取到的内容类型不是字符串，则会尝试将其转换为字符串后再进行替换。如果转换失败，则也会直接展示原始字符串。

## 6. 响应配置详解

`response`对象用于处理主业务逻辑（通常是 200 OK）的数据提取，包含**多媒体提取**（图像/音频/视频等）和其他数据的配置。

v2.1 同时支持旧版 `image` 字段和新版 `media` 字段：

```json
"response": {
  "media": {
    "type": "image",
    "content_type": "",
    "path": "",
    "is_list": false,
    "is_base64": false
  },
  "image": {
    "content_type": "",
    "path": "",
    "is_list": false,
    "is_base64": false
  },
  "others": [
    {
      "friendly_name": "",
      "data": [
        {
          "friendly_name": "",
          "path": ""
        }
      ]
    }
  ]
}
```

> **字段优先级规则**：若同时声明 `media` 与 `image`，**以 `media` 为准**，忽略 `image`。仅声明 `image` 时按图片处理。

### 多媒体配置 `media`**

`media` 结构将 `image` 泛化为**多媒体/多类型输出**，支持 AIGC 全场景（图像生成、TTS 音频、视频生成、Markdown 文本、通用文件下载等）。

| 字段 | 必需 | 数据类型 | 描述 |
|------|------|----------|------|
| `type` | 是 | 字符串 | 输出类型枚举：`"image"` \| `"audio"` \| `"video"` \| `"text"` \| `"markdown"` \| `"file"` |
| `content_type` | 是 | 字符串 | 内容格式：`"URL"` (远程地址) 或 `"BINARY"` (二进制数据) |
| `path` | 是 | 字符串 | 数据在响应中的 JSON 路径，[**请注意书写规范**](https://github.com/SRON-org/APICORE/wiki/Complex-Configuration) |
| `is_list` | 否 | 布尔值 | 是否是列表数据 (缺省值为 `false`) |
| `is_base64` | 否 | 布尔值 | 当 `content_type` 为 `BINARY` 时，是否为 base64 编码 (缺省值为 `false`) |

#### 各类型典型配置示例

1. **单张 URL 图片** (等价于旧版 image)
```json
{
  "type": "image",
  "content_type": "URL",
  "path": "data.image.url",
  "is_list": false
}
```

2. **多张 Base64 编码图片**
```json
{
  "type": "image",
  "content_type": "BINARY",
  "path": "images.data",
  "is_list": true,
  "is_base64": true
}
```

3. **TTS 生成音频 URL**
```json
{
  "type": "audio",
  "content_type": "URL",
  "path": "data.audio_url"
}
```

4. **视频生成任务输出**
```json
{
  "type": "video",
  "content_type": "URL",
  "path": "result.video_url",
  "is_list": false
}
```

5. **Markdown 格式文本**
```json
{
  "type": "markdown",
  "content_type": "BINARY",
  "path": "data.content"
}
```

6. **通用文件下载**
```json
{
  "type": "file",
  "content_type": "URL",
  "path": "data.download_link"
}
```

### 图像配置 `image`

| 字段 | 必需 | 数据类型 | 描述 |
|------|------|----------|------|
| `content_type` | 是 | 字符串 | 图像类型 (`URL`或`BINARY`) |
| `path` | 是 | 字符串 | 图像在响应中的路径，[**请注意书写规范**](https://github.com/SRON-org/APICORE/wiki/Complex-Configuration) |
| `is_list` | 否 | 布尔值 | 是否是图像列表 (缺省值为`false`) |
| `is_base64` | 否 | 布尔值 | 二进制是否base64编码 (缺省值为`false`) |

#### 常见场景配置示例

1. **单张URL图片**
```json
{
    "content_type": "URL",
    "path": "data.image.url",
    "is_list": false,
    "is_base64": false
}
```

2. **多张Base64编码图片**
```json
{
    "content_type": "BINARY",
    "path": "images.data",
    "is_list": true,
    "is_base64": true
}
```

### 其他数据配置`others`

```json
"others": [
    {
        "friendly_name": "图片信息",
        "data": [
            {"friendly_name": "图片宽度", 
             "path": "data.image.info.width"},
            {"friendly_name": "图片高度", 
             "path": "data.image.info.height"}
        ]
    },
    {
        "friendly_name": "用户信息",
        "data": [
            {"friendly_name": "用户ID", 
             "path": "data.user.id"},
            {"friendly_name": "用户名", 
             "path": "data.user.name"}
        ]
    }
]
```

> `others[].friendly_name` 与 `others[].data[].friendly_name` 均**支持 [国际化 (i18n)](#国际化-i18n-支持)**。

## 7. 完整示例

#### JSON 格式
```json
{
  "$schema": "https://raw.githubusercontent.com/SRON-org/APICORE-2/refs/heads/main/APICORE.v2.Schema.json",
  "id": "superai-0ff01ca2-5d5a-440d-98e8-9b41029b040a",
  "version": "2.1.0",
  "author": "SRInternet",
  "license": "MIT",
  "repository": "https://github.com/IntelliMarkets/Wallpaper_API_Index",
  "updated_at": "2026-08-01",
  "friendly_name": {
    "zh-CN": "SuperAI 绘图 (V2.1)",
    "en-US": "SuperAI Image Generator (V2.1)"
  },
  "intro": "基于 APICORE v2.1 的高级示例",
  "icon": "https://github.com/user-attachments/assets/83078bfd-fb6a-4ffd-90b2-27bf7f611bf9",
  "link": "https://api.example.com/v2/generate",
  "func": "POST",
  "APICORE_version": "2.1",
  
  "configs": {
    "request": {
      "body_type": "json",
      "headers": {
        "Content-Type": "application/json",
        "Authorization": "Bearer {{parameters.api_key}}",
        "X-User-ID": "{{parameters.user_id}}"
      },
      "timeout_ms": 15000
    },
    "retry": {
      "count": 3,
      "delay_ms": 2000
    },
    "rate_limit": {
      "frequency": 100,
      "per": "min"
    }
  },

  "parameters": [
    {
      "name": "api_key",
      "type": "string",
      "required": true,
      "friendly_name": "API 密钥",
      "placeholder": "sk-xxxxxx",
      "text_secret": true,
      "tooltip": "请在 SuperAI 官网控制台获取",
      "value": "",
      "min_value": null,
      "max_value": null,
      "split_str": null
    },
    {
      "enable": false,
      "name": "user_id",
      "type": "string",
      "required": false,
      "tooltip": "",
      "friendly_name": "用户ID",
      "value": "guest_001",
      "min_value": null,
      "max_value": null,
      "split_str": null
    },
    {
      "name": "prompt",
      "type": "string",
      "required": true,
      "friendly_name": "画面描述",
      "value": "a cute cat",
      "placeholder": "例如：赛博朋克风格的街道...",
      "text_secret": false,
      "tooltip": "建议使用英文描述以获得更好效果",
      "min_value": null,
      "max_value": null,
      "split_str": null
    },
    {
      "name": "style",
      "type": "enum",
      "required": true,
      "friendly_name": "画风选择",
      "options": ["realistic", "anime", "oil_painting"],
      "friendly_options": ["写实", "动漫", "油画"],
      "value": "realistic",
      "min_value": null,
      "max_value": null,
      "split_str": null
    },
    {
      "name": "enable_lora",
      "type": "boolean",
      "required": true,
      "friendly_name": "启用 LoRA",
      "value": false,
      "min_value": null,
      "max_value": null,
      "split_str": null
    },
    {
      "name": "lora_weight",
      "type": "number",
      "required": false,
      "friendly_name": "LoRA 权重",
      "value": 0.5,
      "min_value": 0,
      "max_value": 1,
      "split_str": null,
      "show_if": {
        "parameter": "enable_lora",
        "equals": true
      }
    },
    {
      "name": "steps",
      "type": "integer",
      "required": true,
      "friendly_name": "迭代步数",
      "value": 20,
      "min_value": 10,
      "max_value": 50,
      "tooltip": "步数越高画面越精细，但耗时更长",
      "split_str": null
    }
  ],

  "handlers": {
    "200": {
      "action": "response"
    },
    "400": {
      "action": "error",
      "extract": {
        "msg": "error.details"
      },
      "message": "参数错误：{{msg}}"
    },
    "401": {
      "action": "error",
      "message": "鉴权失败：请检查您的 API 密钥是否正确。"
    },
    "429": {
      "action": "retry",
      "count": 5,
      "delay_ms": 3000,
      "message": "服务繁忙，正在排队重试中..."
    },
    "500": {
      "action": "warning",
      "message": "服务器暂时故障，请稍后再试。"
    },
    "default": {
      "action": "error",
      "extract": {
        "raw": "$body",
        "status_code": "$status"
      },
      "message": "未知错误 ({{status_code}})\n服务器响应: {{raw}}"
    }
  },

  "response": {
    "media": {
      "type": "image",
      "content_type": "URL",
      "path": "data.outputs[0].url",
      "is_list": false
    },
    "others": [
      {
        "friendly_name": "生成详情",
        "data": [
          {"friendly_name": "消耗积分", "path": "data.usage.cost"},
          {"friendly_name": "耗时(秒)", "path": "data.meta.latency"}
        ]
      }
    ]
  }
}
```

#### YAML 格式
```yaml
$schema: https://raw.githubusercontent.com/SRON-org/APICORE-2/refs/heads/main/APICORE.v2.Schema.json
id: superai-0ff01ca2-5d5a-440d-98e8-9b41029b040a
version: 2.1.0
author: SRInternet
license: MIT
repository: https://github.com/IntelliMarkets/Wallpaper_API_Index
updated_at: '2026-08-01'

friendly_name:
  zh-CN: SuperAI 绘图 (V2.1)
  en-US: SuperAI Image Generator (V2.1)
intro: 基于 APICORE v2.1 的高级示例
icon: https://github.com/user-attachments/assets/83078bfd-fb6a-4ffd-90b2-27bf7f611bf9
link: https://api.example.com/v2/generate
func: POST
APICORE_version: '2.1'

# API 请求配置
configs:
  request:
    body_type: json
    headers:
      Content-Type: application/json
      Authorization: Bearer {{parameters.api_key}}
      X-User-ID: '{{parameters.user_id}}'
    timeout_ms: 15000
  retry:
    count: 3
    delay_ms: 2000
  rate_limit:
    frequency: 100
    per: min

# 输入参数定义
parameters:
  - name: api_key
    type: string
    required: true
    friendly_name: API 密钥
    placeholder: sk-xxxxxx
    text_secret: true
    tooltip: 请在 SuperAI 官网控制台获取
    value: ''
    min_value: null
    max_value: null
    split_str: null
  
  - enable: false
    name: user_id
    type: string
    required: false
    tooltip: ''
    friendly_name: 用户ID
    value: guest_001
    min_value: null
    max_value: null
    split_str: null

  - name: prompt
    type: string
    required: true
    friendly_name: 画面描述
    value: a cute cat
    placeholder: 例如：赛博朋克风格的街道...
    text_secret: false
    tooltip: 建议使用英文描述以获得更好效果
    min_value: null
    max_value: null
    split_str: null

  - name: style
    type: enum
    required: true
    friendly_name: 画风选择
    options:
      - realistic
      - anime
      - oil_painting
    friendly_options:
      - 写实
      - 动漫
      - 油画
    value: realistic
    min_value: null
    max_value: null
    split_str: null

  - name: enable_lora
    type: boolean
    required: true
    friendly_name: 启用 LoRA
    value: false
    min_value: null
    max_value: null
    split_str: null

  - name: lora_weight
    type: number
    required: false
    friendly_name: LoRA 权重
    value: 0.5
    min_value: 0
    max_value: 1
    split_str: null
    show_if:
      parameter: enable_lora
      equals: true

  - name: steps
    type: integer
    required: true
    friendly_name: 迭代步数
    value: 20
    min_value: 10
    max_value: 50
    tooltip: 步数越高画面越精细，但耗时更长
    split_str: null

# 响应状态码处理逻辑
handlers:
  '200':
    action: response
  '400':
    action: error
    extract:
      msg: error.details
    message: 参数错误：{{msg}}
  '401':
    action: error
    message: 鉴权失败：请检查您的 API 密钥是否正确。
  '429':
    action: retry
    count: 5
    delay_ms: 3000
    message: 服务繁忙，正在排队重试中...
  '500':
    action: warning
    message: 服务器暂时故障，请稍后再试。
  default:
    action: error
    extract:
      raw: '$body'
      status_code: '$status'
    message: |-
      未知错误 ({{status_code}})
      服务器响应: {{raw}}

# 结果字段映射
response:
  media:
    type: image
    content_type: URL
    path: data.outputs[0].url
    is_list: false
  others:
    - friendly_name: 生成详情
      data:
        - friendly_name: 消耗积分
          path: data.usage.cost
        - friendly_name: 耗时(秒)
          path: data.meta.latency
```

#### TOML 格式

```toml
$schema = "https://raw.githubusercontent.com/SRON-org/APICORE-2/refs/heads/main/APICORE.v2.Schema.json"
id = "superai-0ff01ca2-5d5a-440d-98e8-9b41029b040a"
version = "2.1.0"
author = "SRInternet"
license = "MIT"
repository = "https://github.com/IntelliMarkets/Wallpaper_API_Index"
updated_at = "2026-08-01"
friendly_name = { zh-CN = "SuperAI 绘图 (V2.1)", en-US = "SuperAI Image Generator (V2.1)" }
intro = "基于 APICORE v2.1 的高级示例"
icon = "https://github.com/user-attachments/assets/83078bfd-fb6a-4ffd-90b2-27bf7f611bf9"
link = "https://api.example.com/v2/generate"
func = "POST"
APICORE_version = "2.1"

# --- 配置部分 ---
[configs.request]
body_type = "json"
timeout_ms = 15000

[configs.request.headers]
Content-Type = "application/json"
Authorization = "Bearer {{parameters.api_key}}"
X-User-ID = "{{parameters.user_id}}"

[configs.retry]
count = 3
delay_ms = 2000

[configs.rate_limit]
frequency = 100
per = "min"

# --- 参数列表 (Parameters) ---

[[parameters]]
name = "api_key"
type = "string"
required = true
friendly_name = "API 密钥"
placeholder = "sk-xxxxxx"
text_secret = true
tooltip = "请在 SuperAI 官网控制台获取"
value = ""

[[parameters]]
enable = false
name = "user_id"
type = "string"
required = false
tooltip = ""
friendly_name = "用户ID"
value = "guest_001"

[[parameters]]
name = "prompt"
type = "string"
required = true
friendly_name = "画面描述"
value = "a cute cat"
placeholder = "例如：赛博朋克风格的街道..."
text_secret = false
tooltip = "建议使用英文描述以获得更好效果"

[[parameters]]
name = "style"
type = "enum"
required = true
friendly_name = "画风选择"
options = ["realistic", "anime", "oil_painting"]
friendly_options = ["写实", "动漫", "油画"]
value = "realistic"

[[parameters]]
name = "enable_lora"
type = "boolean"
required = true
friendly_name = "启用 LoRA"
value = false

[[parameters]]
name = "lora_weight"
type = "number"
required = false
friendly_name = "LoRA 权重"
value = 0.5
min_value = 0
max_value = 1
show_if = { parameter = "enable_lora", equals = true }

[[parameters]]
name = "steps"
type = "integer"
required = true
friendly_name = "迭代步数"
value = 20
min_value = 10
max_value = 50
tooltip = "步数越高画面越精细，但耗时更长"

# --- 状态处理 (Handlers) ---

[handlers."200"]
action = "response"

[handlers."400"]
action = "error"
message = "参数错误：{{msg}}"
[handlers."400".extract]
msg = "error.details"

[handlers."401"]
action = "error"
message = "鉴权失败：请检查您的 API 密钥是否正确。"

[handlers."429"]
action = "retry"
count = 5
delay_ms = 3000
message = "服务繁忙，正在排队重试中..."

[handlers."500"]
action = "warning"
message = "服务器暂时故障，请稍后再试。"

[handlers.default]
action = "error"
message = "未知错误 ({{status_code}})\n服务器响应: {{raw}}"
[handlers.default.extract]
raw = "$body"
status_code = "$status"

# --- 响应映射 ---

[response.media]
type = "image"
content_type = "URL"
path = "data.outputs[0].url"
is_list = false

[[response.others]]
friendly_name = "生成详情"
data = [
    { friendly_name = "消耗积分", path = "data.usage.cost" },
    { friendly_name = "耗时(秒)", path = "data.meta.latency" }
]
```

## 8. IDE 自动补全与 JSON Schema

APICORE v2.1 提供官方 JSON Schema 文件，支持 VS Code、PyCharm、JetBrains 等主流 IDE 的**字段自动补全、悬停文档提示、实时语法校验**，极大提升配置文件编写体验。

### 启用方法

只需在配置文件最顶部添加 `$schema` 字段（以 JSON 为例）：

```json
{
  "$schema": "https://raw.githubusercontent.com/SRON-org/APICORE-2/refs/heads/main/APICORE.v2.Schema.json",
  "friendly_name": "我的 API",
  "...": "..."
}
```

YAML 格式同样支持（需编辑器安装 YAML 插件并关联 Schema）：

```yaml
$schema: https://raw.githubusercontent.com/SRON-org/APICORE-2/refs/heads/main/APICORE.v2.Schema.json
friendly_name: 我的 API
```

> Schema 文件开源仓库地址：`https://raw.githubusercontent.com/SRON-org/APICORE-2/refs/heads/main/APICORE.v2.Schema.json`

## 验证工具

使用Python验证配置文件，支持 JSON/YAML/TOML 全格式校验，检查基础结构、验证变量引用 `{{parameters.xx}}` 的合法性：

```python
import json
import re
from pathlib import Path

# 尝试导入可选解析库
try:
    import yaml
except ImportError:
    yaml = None

try:
    import tomllib  # Python 3.11+ 标准库
except ImportError:
    try:
        import tomli as tomllib
    except ImportError:
        tomllib = None

def load_config(file_path: str) -> tuple[dict, str]:
    path = Path(file_path)
    content = path.read_text(encoding='utf-8')
    suffix = path.suffix.lower()
    
    # 结合文件双扩展名判断 (.api.json, .api.yaml, .api.toml)
    full_name = path.name.lower()
    if full_name.endswith('.api.json') or suffix == '.json':
        return json.loads(content), content
    elif full_name.endswith('.api.yaml') or full_name.endswith('.api.yml') or suffix in ['.yaml', '.yml']:
        if not yaml:
            raise ImportError("需安装 PyYAML 以支持 YAML 验证: pip install pyyaml")
        return yaml.safe_load(content), content
    elif full_name.endswith('.api.toml') or suffix == '.toml':
        if not tomllib:
            raise ImportError("需安装 tomli 或升级至 Python 3.11+ 以支持 TOML 验证")
        return tomllib.loads(content), content
    else:
        raise ValueError(f"不支持的文件类型: {file_path}")

def validate_apicore_v2_1(file_path: str) -> bool:
    print(f"正在验证 APICORE 配置文件: {file_path} ...")
    try:
        config, raw_content = load_config(file_path)

        # 1. 基础必需字段检查
        required_fields = ['friendly_name', 'link', 'func', 'APICORE_version', 'parameters']
        for field in required_fields:
            assert field in config, f"缺少必需根字段: '{field}'"

        # 2. 版本检查
        version = str(config.get('APICORE_version'))
        assert version in ['2.0', '2.1'], f"APICORE_version 必须为 '2.0' 或 '2.1'，当前为: {version}"
        
        # 3. HTTP 方法合法性检查
        valid_methods = ['GET', 'POST', 'PUT', 'DELETE', 'PATCH', 'HEAD', 'OPTIONS']
        assert str(config['func']).upper() in valid_methods, f"未知的 HTTP 方法: {config['func']}"

        # 4. 参数定义校验 & 收集参数名
        param_names = set()
        for i, param in enumerate(config.get('parameters', [])):
            # 通用基础 Meta 契约检查 (v2.1)
            assert 'type' in param, f"第 {i+1} 个参数缺少 'type' 字段 (Meta 契约必填)"
            assert 'friendly_name' in param, f"第 {i+1} 个参数缺少 'friendly_name' 字段 (Meta 契约必填)"
            assert 'value' in param, f"第 {i+1} 个参数缺少 'value' 字段 (Meta 契约必填)"
            
            p_name = param.get('name')
            if p_name:
                param_names.add(p_name)
            elif str(config['func']).upper() not in ['GET', 'HEAD']:
                print(f"⚠️  提醒: 在 {config['func']} 请求中，第 {i+1} 个参数的 'name' 为空")

            # v2.1: enum 类型建议检查 options/value 分离
            if param.get('type') == 'enum':
                if 'options' not in param and isinstance(param.get('value'), list):
                    print(f"⚠️  建议: 第 {i+1} 个 enum 参数仍使用旧版 value 数组写法，请迁移至 'options'(可选列表) + 'value'(默认值) 分离写法")

        # 5. 变量引用安全性检查 {{parameters.var_name}}
        variable_pattern = re.compile(r'\{\{parameters\.(\w+)\}\}')
        found_vars = variable_pattern.findall(raw_content)
        
        for var in set(found_vars):
            if var not in param_names:
                print(f"⚠️  警告: 发现引用了未定义的参数 '{{{{parameters.{var}}}}}'")

        # 6. Handlers 校验
        handlers = config.get('handlers', {})
        valid_actions = ['response', 'success', 'warning', 'error', 'message', 'retry', 'return', 'browser', 'run']
        
        for code, rule in handlers.items():
            if code != "default" and not str(code).isdigit():
                print(f"⚠️  警告: Handler 键名 '{code}' 建议统一使用 HTTP 状态码")
            
            assert 'action' in rule, f"状态码 '{code}' 的 Handler 配置缺少 'action' 字段"
            assert rule['action'] in valid_actions, f"状态码 '{code}' 的 action 类型 '{rule['action']}' 无效"
            
            if rule['action'] == 'response':
                assert 'response' in config, "存在 action='response' 的 Handler，但未声明根节点 'response' 对象"

            # v2.1: run 操作安全提醒
            if rule['action'] == 'run':
                print(f"ℹ️  提示: 状态码 '{code}' 使用了 'run' 操作，该配置需标记为 High Risk，客户端执行前必须获得用户明确授权")

        # 7. v2.1: 响应结构检查 (image / media 兼容性)
        response_cfg = config.get('response', {})
        if 'media' in response_cfg and 'image' in response_cfg:
            print("ℹ️  提示: 'response' 中同时声明了 'media' 与 'image'，将以 'media' 配置为准 (v2.1 优先级)")
        if not response_cfg or ('image' not in response_cfg and 'media' not in response_cfg):
            # response 不是必填，但若 handlers 有 response action 则需检查
            pass

        print("✅ 配置文件格式与语法验证通过！(APICORE v2.0/v2.1 兼容)")
        return True

    except ImportError as e:
        print(f"❌ 依赖缺失: {str(e)}")
        return False
    except ValueError as e:
        print(f"❌ 文件格式错误: {str(e)}")
        return False
    except AssertionError as e:
        print(f"❌ 规范校验失败: {str(e)}")
        return False
    except Exception as e:
        print(f"❌ 校验失败: {str(e)}")
        return False

if __name__ == "__main__":
    import sys
    target = sys.argv[1] if len(sys.argv) > 1 else 'example_v2.api.json'
    validate_apicore_v2_1(target)
```