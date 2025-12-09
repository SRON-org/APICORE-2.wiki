# 创建 APICORE v2 规范的API配置文件
最近更新：2025年12月09日

## 写在前面
APICORE v2 规范旨在通过单个 JSON 文件定义**从简单到复杂**的 API 交互逻辑。研发团队通过充分学习 _“可选复杂性”_ 的设计哲学，为规范带来了更多可选的高级配置字段——你可以像 v1 一样仅用几行配置描述一个简单接口，也可以利用高级特性构建包含认证、重试机制和多端点集合的复杂应用。

## 目录
1. [配置文件结构概述](#1-配置文件结构概述)

2. [基本配置字段](#2-基本配置字段)

3. [请求配置详解*](#3-请求配置详解)

4. [参数配置详解*](#4-参数配置详解)

5. [响应结果处理配置详解*](#5-响应结果处理配置详解)

6. [响应配置详解](#6-响应配置详解)

7. [完整示例](#7-完整示例)

**全文中，标有 `*` 的章节标题为 v2 新增的显著特性部分，你需要格外注意此部分与 v1 的区别。**

## 1. 配置文件结构概述

与 v1 一样，APICORE v2 的配置文件**通常**为JSON格式，文件扩展名为 `.api.json` 。

而在 v2 中，我们添加了对YAML和TOML格式的支持，其文件扩展名为 `.api.yaml` 或 `.api.toml` 。

若要查看不同格式的示例，你可以跳转到 [完整示例](#7-完整示例) ，本文中提供的示例多数为JSON格式。其包含以下主要部分：

```json
{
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
| `friendly_name` | 是 | 字符串 | API接口名称 |
| `intro` | 否 | 字符串 | API接口简介 |
| `icon` | 否 | 字符串 | API接口图标URL |
| `link` | 是 | 字符串 | API接口链接 |
| `func` | 是 | 字符串 | HTTP请求方法 (`GET`, `POST`, `PUT`, `DELETE`等) |
| `APICORE_version` | 是 | 字符串 | 使用的APICORE版本 (当前为"2.0") |
| `configs` | 否 | 对象 | **API请求行为配置** |
| `parameters` | 是 | 数组 | API请求参数的配置列表 |
| `handlers` | 否 | 对象 | **API针对不同状态的响应结果进行处理的行为配置** |
| `response` | 是 | 对象 | API响应解析配置 |

## 2. 基本配置字段

### `friendly_name` - API接口名称
- 用于用户界面显示
- 示例：`"friendly_name": "API_EXAMPLE"`

### `intro` - API接口简介
- 用于用户界面显示
- 示例：`"intro": "示例 API 配置文件"`

### `icon` - API接口图标URL
- 用于用户界面显示
- 示例：`"icon": "https://github.com/user-attachments/assets/83078bfd-fb6a-4ffd-90b2-27bf7f611bf9"`

### `link` - API接口地址
- 必须包含完整URL，包括协议 (`http://`或`https://`)
- 示例：`"link": "https://api.example.com/generate"`

### `func` - HTTP请求方法
- 必须使用标准HTTP方法，全部大写
- 示例：`"func": "POST"`

### `APICORE_version` - 版本标识
- 当前为 `"APICORE_version": "2.0"`
- 用于兼容性检查和未来版本升级

## 3. 请求配置详解
`configs`字段是 v2 的一大亮点，它允许你定义 HTTP 请求的行为:

```json
"configs": {
  "request": {
    "headers": {
      "User-Agent": "APICore-Client/2.0",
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
  }
}
```

### 配置对象字段说明

#### request 对象

request 表示 HTTP 请求的配置项，包括请求头、超时时间等。

| 字段 | 必需 | 数据类型 | 描述 |
|------|------|----------|------|
| `headers` | 否 | 对象 | HTTP请求头 |
| `headers.User-Agent` | 否 | 字符串 | HTTP请求头的 `User-Agent` 字段值 (缺省值为浏览器默认值) |
| `headers.Authorization` | 否 | 字符串 | HTTP请求头的`Authorization` 字段值 (缺省值为空) |
| `headers.X-Custom-header` | 否 | 字符串 | 其他自定义的 HTTP 请求头字段值，将 `X-Custom-header` 改为实际的请求头的字段名，后面也可追加更多自定义请求头字段 |
| `timeout_ms` | 否 | 整数 | 请求超时的毫秒数 (缺省值为`30000`) |

#### retry 对象

retry 表示在请求等待时长超过 `request` 字段中指定的超时毫秒数 `timeout_ms` 时的重试机制。当请求未超时但请求失败时，将根据 `handlers` 字段中定义的不同 HTTP 状态码所对应的操作进行重试，详情参考 [响应结果处理配置详解](#5-响应结果处理配置详解)。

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

### 参数特殊规则
在 configs 对象的部分字段中，我们可以使用 `{{parameters.name}}` 语法引用用户输入的参数。这使得 API Key、Token 等敏感信息的传递变得极其灵活。**这样的使用方法目前针对 request 对象的 `User-Agent`、`Authorization`、其他自定义的 HTTP 请求头字段 和 `timeout_ms` 字段有效。**

## 4. 参数配置详解

`parameters`是一个数组，包含多个参数配置对象。v2 在保留 v1 字段的基础上，增加了对 UI 和安全性的支持：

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
    "friendly_value": [],
    "friendly_name": "",
    "min_value": null,
    "max_value": null,
    "split_str": null
  }
]
```

### 参数对象字段说明

| 字段 | 必需 | 数据类型 | 描述 |
|------|------|----------|------|
| `enable` | 否 | 布尔值 | 参数是否显示在用户界面上 (缺省值为`true`) |
| `name` | 当HTTP请求方法不为 GET, HEAD 时 | 字符串 | 参数关键字 |
| `type` | 是 | 字符串 | 标准参数类型* (`integer`, `number`, `boolean`, `list`, `string`, `enum`) |
| `required` | 否 | 布尔值 | 参数是否必需 (缺省值为`true`) |
| `friendly_value` | `enum` 类型必需 | 列表 | 参数的可选值**在用户界面显示的友好名称** (仅`enum`类型有效)  |
| `tooltip` | 否 | 字符串 | 当用户将鼠标或手指悬停在参数在用户界面的输入框上时显示的提示信息 |
| `value` | 是 | 类型相关 | 参数的默认值，参数的可选值 (类型为`enum`时) |
| `placeholder` | 否 | 字符串 | 参数在用户界面的输入框上显示的提示字符或占位符 (仅`string`类型有效) |
| `text_secret` | 否 | 布尔值 | 是否将参数值显示为密码掩码 (缺省值为`false`, 仅`string`类型有效) |
| `friendly_name` | 是 | 字符串 | 参数**在用户界面显示的友好名称** |
| `min_value` | `integer`, `number` 类型**建议** | 整数 | 最小值 (仅`integer`和`number`类型有效) |
| `max_value` | `integer`, `number` 类型**建议** | 整数 | 最大值 (仅`integer`和`number`类型有效) |
| `split_str` | `list` 类型必需 | 字符串 | 列表分割符 (仅`list`类型有效) |

### **参数特殊规则**
1. 当 `enable` 为 **false** 时，参数不会显示在用户界面上供用户修改。在请求时，会直接使用 `value` 内的值
2. `enable` 在 `type` 为 `enum` 时无法生效，因为 `enum` 要求必须在列表中选择一个值，强行指定 `enable` 为 **false** 可能导致意外的错误
3. 当API的HTTP请求方法是 `GET` 或 `HEAD` 时，参数 `name` 可以缺省，因为当HTTP请求方法为这二者时，会优先将所有参数填充到URL中
4. 当参数 `name` 缺省时，其值会被直接追加到 `link` 后面。如：
```json
    "link": "https://image.example.ai/prompt/",
    "func": "GET",
    "APICORE_version": "2.0",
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
        "type": "enum",
        "required": true,
        "value": ["true", "false"],
        "friendly_value": ["不包含", "包含"],
        "friendly_name": "正版水印",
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

在 APICORE v2 中，我们允许开发者在规范规定的 6 种标准参数类型之外规定自定义的参数类型，未来的 Python 解析器也将支持读取支持自定义的参数类型，**但这意味着解析器可能将不会校验部分必填字段的有效性，而需要开发者在自己的程序中自行实现**。你可以将 `parameters` 字段的 `type` 填写为自定义的参数类型名称，并自定义其解析规则。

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

对于自定义的参数类型，其他遵顼标准 APICORE v2 规范开发的应用程序可能无法正常识别。最终能否动态构建有效的 UI 界面并完成API的请求，取决于该程序的开发者是否在自己的程序中完整实现了对自定义参数类型的解析。

**对于自定义参数类型的开发者，你需要注意的是，本协议规范中规定的必须包含的字段，包括 `type`, `friendly_name`, `value` 等，在自定义参数类型的配置中也必须包含。**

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
```json
{
    "enable": true,
    "name": "",
    "type": "enum",
    "required": true,
    "tooltip": "请选择下载来源",
    "friendly_value": ["选项1", "选项2", "选项3"],
    "value": ["1", "2", "3"],
    "friendly_name": "下载来源",
    "min_value": null,
    "max_value": null,
    "split_str": null
}
```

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

- 当 `action` 为 `response` 时，程序将进行图像和其他数据的提取。**配置文件中必须包含 `response` 对象**。
- `response` 对象定义了如何从API响应中提取图像和其他数据，详情参考[响应配置详解](#6-响应配置详解)。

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
| `message` | 是 | 字符串 | 自定义成功消息，并允许在消息中使用在 `extract` 字段中提取到的数据。其中，`message` 的第一行文本将显示为消息标题。如果 `message` 中没有包含换行符，则第一行文本将作为消息内容，消息标题为 "成功"。 |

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
| `message` | 是 | 字符串 | 自定义警告消息，并允许在消息中使用在 `extract` 字段中提取到的数据。其中，`message` 的第一行文本将显示为消息标题。如果 `message` 中没有包含换行符，则第一行文本将作为消息内容，消息标题为 "警告"。 |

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
| `message` | 是 | 字符串 | 自定义错误消息，并允许在消息中使用在 `extract` 字段中提取到的数据。其中，`message` 的第一行文本将显示为消息标题。如果 `message` 中没有包含换行符，则第一行文本将作为消息内容，消息标题为 "错误"。 |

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
| `message` | 是 | 字符串 | 自定义消息，并允许在消息中使用在 `extract` 字段中提取到的数据。其中，`message` 的第一行文本将显示为弹窗标题。如果 `message` 中没有包含换行符，则第一行文本将作为弹窗内容，弹窗标题为 "提醒"。 |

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
> run 操作会**执行任意系统命令，这带来了潜在的安全风险**。实现 APICORE v2 规范的应用程序必须对执行的脚本来源进行校验，或在执行前明确请求用户授权。我们建议默认禁用 run 操作，或将其置于沙箱环境中运行。

#### `retry`操作

- 当 `action` 为 `retry` 时，程序将尝试重新请求API。

| 字段 | 必需 | 数据类型 | 描述 |
|------|------|----------|------|
| `count` | 是 | 整数 | 最大重试次数 (超过后将进入 default 情况下定义的 action 操作) |
| `delay_ms` | 是 | 整数 | 每次重试之间的延迟时间 (毫秒) |
| `extract` | 否 | 对象 | 从响应中提取数据的配置，[**请注意书写规范**](https://github.com/SRON-org/APICORE/wiki/Complex-Configuration) |
| `message` | 否 | 字符串 | 自定义的提示消息。如果该字段存在且内容不为空，每一次重试时，将同时在程序中展示一条消息，消息内容为 `message` 字段中的内容。其中，`message` 的第一行文本将显示为消息标题。如果 `message` 中没有包含换行符，则第一行文本将作为消息内容，消息标题为 "重试"。|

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

`response`对象用于处理主业务逻辑（通常是 200 OK）的数据提取，包含图像提取和其他数据的配置：

```json
"response": {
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

### 图像配置`image`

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

## 7. 完整示例

#### JSON 格式
```json
{
  "friendly_name": "SuperAI 绘图 (V2)",
  "intro": "基于 APICORE v2 的高级示例",
  "icon": "https://github.com/user-attachments/assets/83078bfd-fb6a-4ffd-90b2-27bf7f611bf9",
  "link": "https://api.example.com/v2/generate",
  "func": "POST",
  "APICORE_version": "2.0",
  
  "configs": {
    "request": {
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
      "friendly_value": ["写实", "动漫", "油画"],
      "value": ["realistic", "anime", "oil_painting"],
      "min_value": null,
      "max_value": null,
      "split_str": null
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
    "image": {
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
friendly_name: SuperAI 绘图 (V2)
intro: 基于 APICORE v2 的高级示例
icon: https://github.com/user-attachments/assets/83078bfd-fb6a-4ffd-90b2-27bf7f611bf9
link: https://api.example.com/v2/generate
func: POST
APICORE_version: '2.0'

# API 请求配置
configs:
  request:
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
    friendly_value:
      - 写实
      - 动漫
      - 油画
    value:
      - realistic
      - anime
      - oil_painting
    min_value: null
    max_value: null
    split_str: null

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
  image:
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
friendly_name = "SuperAI 绘图 (V2)"
intro = "基于 APICORE v2 的高级示例"
icon = "https://github.com/user-attachments/assets/83078bfd-fb6a-4ffd-90b2-27bf7f611bf9"
link = "https://api.example.com/v2/generate"
func = "POST"
APICORE_version = "2.0"

# --- 配置部分 ---
[configs.request]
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
friendly_value = ["写实", "动漫", "油画"]
value = ["realistic", "anime", "oil_painting"]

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

[response.image]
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

## 验证工具

使用Python验证配置文件，检查基础结构、验证变量引用 `{{parameters.xx}}` 的合法性：

```python
import json
import re

def validate_apicore_v2(file_path):
    print(f"正在验证: {file_path} ...")
    try:
        with open(file_path, 'r', encoding='utf-8') as f:
            # 读取原始文本用于正则检查
            raw_content = f.read()
            f.seek(0)
            config = json.load(f)

        # 1. 基础字段检查
        required_fields = ['friendly_name', 'link', 'func', 'APICORE_version', 'parameters', 'response']
        for field in required_fields:
            assert field in config, f"缺少必需字段: {field}"

        # 2. 版本检查
        version = config.get('APICORE_version')
        assert version == '2.0', f"当前工具用于检查 v2.0 规范，检测到版本: {version}"
        
        # 3. 参数定义检查 & 收集参数名
        param_names = set()
        for i, param in enumerate(config.get('parameters', [])):
            assert 'type' in param, f"第 {i+1} 个参数缺少 'type' 字段"
            
            # 如果未启用且不是GET/HEAD，name是必需的
            if config.get('func') not in ['GET', 'HEAD']:
                 pass # 允许 name 为空（直接追加）的设置

            if param.get('name'):
                param_names.add(param['name'])
                
            # 字段类型检查
            if 'text_secret' in param:
                assert isinstance(param['text_secret'], bool), "text_secret 必须是布尔值"

        # 4. 变量引用安全性检查
        variable_pattern = re.compile(r'\{\{parameters\.(\w+)\}\}')
        found_vars = variable_pattern.findall(raw_content)
        
        for var in found_vars:
            if var not in param_names:
                print(f"⚠️  警告: 发现引用了未定义的参数 '{{{{parameters.{var}}}}}'")
            else:
                pass # 有效引用

        # 5. Handlers 检查
        handlers = config.get('handlers', {})
        valid_actions = ['response', 'success', 'warning', 'error', 'message', 'retry', 'return', 'browser', 'run']
        
        for code, rule in handlers.items():
            # code 应该是数字字符串 或 "default"
            if code != "default" and not code.isdigit():
                 print(f"⚠️  警告: Handler 键名 '{code}' 可能不符合规范，建议使用 HTTP 状态码")
            
            assert 'action' in rule, f"状态码 {code} 的配置缺少 'action' 字段"
            assert rule['action'] in valid_actions, f"状态码 {code} 的 action 类型 '{rule['action']}' 无效"
            
            # 检查 response action 的一致性
            if rule['action'] == 'response':
                assert 'response' in config, "使用了 'response' 动作，但根节点缺少 'response' 对象配置"

        print("✅ 配置文件验证通过 (APICORE v2)")
        return True

    except json.JSONDecodeError as e:
        print(f"❌ JSON 格式错误: {str(e)}")
        return False
    except AssertionError as e:
        print(f"❌ 规范校验失败: {str(e)}")
        return False
    except Exception as e:
        print(f"❌ 发生未知错误: {str(e)}")
        return False

if __name__ == "__main__":
    validate_apicore_v2('example_v2.api.json')
```