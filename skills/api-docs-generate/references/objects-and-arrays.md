# 对象和数组示例

## 嵌套请求体和响应体

父对象可选，子字段仍可必填。响应中的 `error` 必须出现，值可为 `null`。

````md
# 批量设置商品信息

- 名称：批量设置商品信息
- 描述：批量设置商品信息，逐条返回处理结果。
- 路径：`/api/products/batch-settings`
- 请求方法：POST
- 请求格式：`application/json`
- 权限：`PRODUCT_UPDATE`
- 对接状态：✅

## 入参

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `items` | object[] | 是 | 商品列表 |
| `items[].id` | number | 是 | 商品 ID |
| `items[].settings` | object | 否 | 商品信息 |
| `items[].settings.name` | string | 是 | 商品名称 |
| `items[].settings.tags` | string[] | 否 | 商品标签 |
| `items[].settings.variants` | object[] | 否 | 变体列表 |
| `items[].settings.variants[].sku` | string | 是 | 变体 SKU |

```json
{
  "items": [
    {
      "id": 101,
      "settings": {
        "name": "桌面收纳盒",
        "tags": [],
        "variants": [{ "sku": "S-101-WHITE" }]
      }
    },
    { "id": 102 }
  ]
}
```

## 出参

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `data` | object | 是 | 批量处理结果 |
| `data.results` | object[] | 是 | 商品处理结果列表 |
| `data.results[].id` | number | 是 | 商品 ID |
| `data.results[].ok` | boolean | 是 | 是否成功 |
| `data.results[].error` | object | 是 | 失败原因 |
| `data.results[].error.code` | string | 是 | 错误码 |
| `data.results[].error.message` | string | 是 | 错误信息 |

```json
{
  "data": {
    "results": [
      { "id": 101, "ok": true, "error": null },
      {
        "id": 102,
        "ok": false,
        "error": { "code": "PRODUCT_NOT_FOUND", "message": "商品不存在" }
      }
    ]
  }
}
```
````

## 请求和响应直接使用数组

请求的根值是字符串数组，响应的根值是对象数组。`$` 和 `$[]` 只出现在字段表中，JSON 示例直接从 `[` 开始。

````md
# 批量查询商品库存

- 名称：批量查询商品库存
- 描述：按 SKU 批量查询商品库存。
- 路径：`/api/products/stock/batch`
- 请求方法：POST
- 请求格式：`application/json`
- 权限：`PRODUCT_STOCK_VIEW`
- 对接状态：未对接

## 入参

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `$` | string[] | 是 | SKU 列表 |

```json
["S-101-WHITE", "S-102-BLACK"]
```

## 出参

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `$` | object[] | 是 | 库存列表 |
| `$[].sku` | string | 是 | 商品 SKU |
| `$[].quantity` | number | 是 | 库存数量 |
| `$[].warehouseCodes` | string[] | 是 | 仓库编码列表 |

```json
[
  { "sku": "S-101-WHITE", "quantity": 12, "warehouseCodes": ["WH-01"] },
  { "sku": "S-102-BLACK", "quantity": 0, "warehouseCodes": [] }
]
```
````

## 动态键与不同类型的回答

同一题目的提交值和回显值可有不同结构。以下为字段表与示例片段。

### 入参

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `questionId` | string | 是 | 题目标识 |
| `answer` | string 或 string[] | 是 | 题目回答 |

文本题

```json
{ "questionId": "q1", "answer": "上海" }
```

多选题

```json
{ "questionId": "q2", "answer": ["o1", "o2"] }
```

### 出参

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `data` | object | 是 | 问卷答案 |
| `data.answers` | object[] | 是 | 回答列表 |
| `data.answers[].{questionId}` | string 或 object[] | 是 | 题目回答 |
| `data.answers[].{questionId}[].value` | string | 是 | 选项标识 |
| `data.answers[].{questionId}[].label` | string | 是 | 选项名称 |

```json
{
  "data": {
    "answers": [
      { "q1": "上海" },
      {
        "q2": [
          { "value": "o1", "label": "邮件" },
          { "value": "o2", "label": "短信" }
        ]
      }
    ]
  }
}
```

## 多维数组

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `quantities` | object | 是 | 按仓库编码分组的库存 |
| `quantities.{key}` | number[][] | 否 | 仓库内各货区、货架的库存量 |

```json
{
  "quantities": {
    "WH-01": [[12, 0], [4, 7]]
  }
}
```
