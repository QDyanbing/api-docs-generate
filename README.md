# api-docs-generate

把接口资料整理成 Markdown，每个接口一个文件。资源引用核验结果在聊天中汇总。

## 安装

```bash
npx skills add QDyanbing/api-docs-generate
```

## 使用

> 用 `$api-docs-generate` 把我提供的接口资料整理成 Markdown 文档，输出到 `docs/api/`。

输出示例

````md
# 检查服务状态

- 名称：检查服务状态
- 描述：返回服务是否可用。
- 路径：`/api/health`
- 请求方法：GET
- 权限：-
- 对接状态：待确认

## 出参

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `healthy` | boolean | 是 | 服务是否可用 |

```json
{
  "healthy": true
}
```
````
