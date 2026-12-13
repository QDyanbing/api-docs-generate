# 对象和数组示例

## 嵌套请求体和响应体

`items[].settings` 可以省略，传入时其中的 `name` 必填。`variants` 可以省略，数组里每个变体都要有 `sku`。响应的 `error` 始终出现，成功时为 `null`，失败时为带错误码和说明的对象。

````md
# 批量设置商品信息

- 名称：批量设置商品信息
- 描述：按商品 ID 批量设置商品信息并返回逐条处理结果。
- 路径：`/api/products/batch-settings`
- 请求方法：POST
- 请求格式：`application/json`
- 权限：`PRODUCT_UPDATE`
- 对接状态：✅

## 入参

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `items` | object[] | 是 | 商品列表，至少包含一项 |
| `items[].id` | number | 是 | 商品 ID |
| `items[].settings` | object | 否 | 要更新的商品信息 |
| `items[].settings.name` | string | 是 | 商品名称 |
| `items[].settings.tags` | string[] | 否 | 商品标签，传空数组时清空标签 |
| `items[].settings.variants` | object[] | 否 | 商品变体列表，允许空数组 |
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
| `data.results` | object[] | 是 | 每件商品的处理结果 |
| `data.results[].id` | number | 是 | 商品 ID |
| `data.results[].ok` | boolean | 是 | 商品是否处理成功 |
| `data.results[].error` | object | 是 | 处理失败的原因，成功时返回 `null` |
| `data.results[].error.code` | string | 是 | 错误码 |
| `data.results[].error.message` | string | 是 | 错误说明 |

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
- 描述：按 SKU 查询商品库存，未匹配到商品时返回空数组。
- 路径：`/api/products/stock/batch`
- 请求方法：POST
- 请求格式：`application/json`
- 权限：`PRODUCT_STOCK_VIEW`
- 对接状态：未对接

## 入参

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `$` | string[] | 是 | SKU 列表，至少包含一项 |

```json
["S-101-WHITE", "S-102-BLACK"]
```

## 出参

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `$` | object[] | 是 | 库存列表，未匹配时为空数组 |
| `$[].sku` | string | 是 | 商品 SKU |
| `$[].quantity` | number | 是 | 库存数量 |
| `$[].warehouseCodes` | string[] | 是 | 仓库编码列表，未分配仓库时为空数组 |

```json
[
  { "sku": "S-101-WHITE", "quantity": 12, "warehouseCodes": ["WH-01"] },
  { "sku": "S-102-BLACK", "quantity": 0, "warehouseCodes": [] }
]
```

没有匹配结果时，响应为空数组。

```json
[]
```
````

## 动态键和多维数组

这个响应片段按仓库编码保存库存矩阵，外层数组按货区排列，内层数组按货架排列。

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `quantities` | object | 是 | 按仓库编码组织的库存矩阵 |
| `quantities.{key}` | number[][] | 否 | 对应仓库的库存矩阵，仅在有数据时返回该键 |

```json
{
  "quantities": {
    "WH-01": [[12, 0], [4, 7]]
  }
}
```
