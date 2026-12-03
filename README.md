# api-docs-generate

把 OpenAPI、后端接口说明或接口源码整理成标准 Markdown 文档。每个接口保存为一个 `.md` 文件，包含接口信息、字段表和请求与响应示例。

## 安装

在本仓库目录执行：

```bash
npx skills add .
```

## 使用

> 用 `$api-docs-generate` 根据 `openapi.yaml` 生成用户管理接口的 Markdown 文档，输出到 `docs/api/`。

没有任何请求参数时省略「入参」。字段类型保留实际值的类型，可空和缺省信息记录在「必填」列及字段说明中。完整格式见 [SKILL.md](skills/api-docs-generate/SKILL.md)。
