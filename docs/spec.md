# SQL 子集与语义规格

> 状态：草稿（第 1 天填写）。**这份文件是后续所有实现和测试的唯一依据**，没写进这里的语法一律返回 `Not supported yet`。

## 1. 支持的语句

| 分类 | 语法 | 优先级 | 备注 |
|---|---|---|---|
| DDL | `CREATE TABLE` / `DROP TABLE` | 必须 | |
| DML | `INSERT` / `UPDATE` / `DELETE` | 必须 | |
| 查询 | `SELECT ... FROM ... WHERE ... GROUP BY ... HAVING ... ORDER BY ... LIMIT` | 必须 | |
| 连接 | `JOIN ... ON`、逗号连接 | 必须 | |
| 其他 | `EXPLAIN` | 加分 | |

## 2. 类型系统

| 类型 | 字面量 | 存储 | 说明 |
|---|---|---|---|
| INT | `1` | 4 字节 | |
| BIGINT | | 8 字节 | |
| DOUBLE | `1.0` | 8 字节 | |
| VARCHAR(n) / TEXT | `'abc'` | 变长 | 超长时：报错 / 截断（待定） |
| BOOLEAN | `TRUE` / `FALSE` | 1 字节 | |

**隐式转换规则**：TODO（`INT + DOUBLE` → ? ；`'1' = 1` 是否允许）

## 3. NULL 语义

- 三值逻辑：`NULL = NULL` → `UNKNOWN`
- `COUNT(*)` 计入 NULL 行；`COUNT(c)` 跳过 NULL
- `ORDER BY` 时 NULL 的位置：TODO（默认排最后？）
- 聚合空输入：`SUM` → NULL，`COUNT` → 0

## 4. 错误码

| 错误码 | 触发场景 | 示例消息 |
|---|---|---|
| ParseError | 语法错误 | `syntax error at or near "FROMM"` |
| TableNotFound | 表不存在 | `table "t" does not exist` |
| ColumnNotFound | 列不存在 | `column "x" does not exist` |
| TypeMismatch | 类型不兼容 | `cannot compare INT with TEXT` |
| DuplicateKey | 主键冲突 | `duplicate key value violates unique constraint` |
| StorageFull | 页/文件写满 | `no space left in page` |
| NotSupported | 未实现语法 | `not supported yet: subquery` |

## 5. 页与记录格式

见 [storage-format.md](storage-format.md)。

## 6. 算子清单

| 算子 | 输入 | 输出 | 备注 |
|---|---|---|---|
| SeqScan | 表 | 元组流 | |
| Filter | 元组流 | 元组流 | 谓词求值为 TRUE 才输出 |
| Project | 元组流 | 元组流 | 表达式求值 |
| Sort | 元组流 | 元组流 | 先内存，后外部归并 |
| HashAggregate | 元组流 | 元组流 | 支持 GROUP BY / HAVING |
| NestedLoopJoin / HashJoin | 两个元组流 | 元组流 | |
| Limit | 元组流 | 元组流 | |
| Insert / Update / Delete | 元组 | 影响行数 | |
