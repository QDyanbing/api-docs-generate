# 资源引用核验示例

假设模块的对外模型包含 `uuid`、`name` 和 `status`，前端模块选项以 `uuid` 为值、以 `name` 为显示文本。

| 关联数量 | 仅提交定位符的入参 | 提交对象的入参 | 对应出参 |
| --- | --- | --- | --- |
| 单个模块 | `moduleUuid`，类型为 `string` | `module`，类型为 `object` | `data.module`，类型为 `object`，包含模块的全部对外字段 |
| 多个模块 | `moduleUuids`，类型为 `string[]` | `modules`，类型为 `object[]` | `data.modules`，类型为 `object[]`，每项包含模块的全部对外字段 |

编辑表单通过 `moduleUuids` 提交选中的模块。详情响应中，前端从每个模块对象读取 `name` 回显，读取 `uuid` 匹配下拉选项并回填。

```json
{
  "moduleUuids": ["550e8400-e29b-41d4-a716-446655440000"]
}
```

```json
{
  "data": {
    "modules": [
      {
        "uuid": "550e8400-e29b-41d4-a716-446655440000",
        "name": "资产管理",
        "status": "active"
      }
    ]
  }
}
```

## 级联路径核验

假设部门选择按末级编码提交，回显完整路径。按实际关联类型核对数组层数。

| 场景 | 入参 | 出参 | 节点标识 |
| --- | --- | --- | --- |
| 单选 | `departmentCode`，string | `data.department`，object[] | `data.department[].departmentCode` |
| 多选 | `departmentCodes`，string[] | `data.departments`，object[][] | `data.departments[][].departmentCode` |

单选返回两个节点表示路径有两层。多选时检查每条路径末级编码与提交值的对应关系，保留项目实际字段名。若不同层的节点类型不同，分别核对各层的标识和名称。

## 整批文档核验汇总示例

整批文档处理完成后，直接在最终聊天回复中用下表汇总发现的问题。字段路径沿用文档中的写法。缺少整个关联字段时，列出预期的字段路径，并说明实际响应提供了哪些信息。

| 请求方法 | 接口路径 | 方向 | 问题字段 | 问题 |
| --- | --- | --- | --- | --- |
| POST | `/api/widgets` | 入参 | `uuid` | 字段表示模块 UUID，容易与组件自身的 UUID 混淆 |
| GET | `/api/widgets/{widgetUuid}` | 出参 | `data.moduleUuid` | 只返回模块 UUID，无法从响应中读取模块名称 |
| GET | `/api/widgets` | 出参 | `data.records[].moduleUuids`、`data.records[].moduleNames` | 模块 UUID 和名称分属两个数组，调用方需自行匹配 |
| GET | `/api/widgets/{widgetUuid}/edit` | 出参 | `data.module.name`、`data.module.status` | `data.module` 已返回 `uuid`，仍缺少名称与状态字段 |
| GET | `/api/widgets/{widgetUuid}/related` | 出参 | `data.modules` | 待确认。现有示例只有空数组，缺少元素模型 |
