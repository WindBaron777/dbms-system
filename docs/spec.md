# SQL 子集与语义规格（spec）

> **这份文件是什么**：MiniDB 对外的"合同"。它规定系统**承诺支持什么、怎么解释、边界在哪、不支持什么**。
> **修改规则**：可以实现得比它少，但不能比它多；改一条就要同步改测试用例。没写进这里的语法，一律返回 `NotSupported`。

---

## 1. 词法与标识符

| 规则 | 约定 |
|---|---|
| 关键字 | 不区分大小写（`select` = `SELECT`） |
| 标识符（表名/列名/别名） | 不区分大小写，**内部统一转小写**存储 |
| 标识符长度 | ≤ 64 字符，超出报 `NameTooLong` |
| 字符串字面量 | 单引号 `'abc'`；内部单引号用 `''` 转义；**不支持**双引号标识符 |
| 数值字面量 | `123` → INT；`9223372036854775807` → BIGINT；`1.5` / `1e3` → DOUBLE |
| 布尔字面量 | `TRUE` / `FALSE`（也接受 `true` / `false`） |
| 注释 | `--` 到行尾；`/* ... */` 块注释 |
| 语句结束 | 分号 `;`，一次可输入多条语句，逐条执行 |

## 2. 支持的语句

| # | 语句 | 形式 | 优先级 |
|---|---|---|---|
| 1 | 建表 | `CREATE TABLE t (c1 INT [NOT NULL] [PRIMARY KEY], c2 VARCHAR(20), ...)` | 必须 |
| 2 | 删表 | `DROP TABLE [IF EXISTS] t` | 必须 |
| 3 | 插入 | `INSERT INTO t [(c1,c2)] VALUES (v1,v2), (v1,v2)` | 必须 |
| 4 | 删除 | `DELETE FROM t [WHERE p]` | 必须 |
| 5 | 更新 | `UPDATE t SET c1 = e1 [, c2 = e2] [WHERE p]` | 必须 |
| 6 | 查询 | `SELECT [DISTINCT] 投影 FROM 表引用 [JOIN ... ON ...] [WHERE p] [GROUP BY g,...] [HAVING p] [ORDER BY k [ASC\|DESC], ...] [LIMIT n [OFFSET m]]` | 必须 |
| 7 | 计划 | `EXPLAIN <SELECT>` | 加分 |
| 8 | 统计 | `EXPLAIN ANALYZE <SELECT>` | 加分 |

**表引用**：`t`、`t AS a`、`t a`（别名）；多表用逗号 = 笛卡尔积，等价于 `CROSS JOIN`。

**导出列名**：`SELECT 1+1` 的列名是表达式文本；有别名用别名；`SELECT *` 按 `FROM` 中表的顺序展开全部列。

## 3. 类型系统

| 类型 | 字节 | 取值范围 / 说明 | 字面量示例 |
|---|---|---|---|
| `INT` | 4 | −2³¹ ~ 2³¹−1 | `42` |
| `BIGINT` | 8 | −2⁶³ ~ 2⁶³−1 | `9223372036854775807` |
| `DOUBLE` | 8 | IEEE-754 双精度 | `3.14`、`1e-3` |
| `BOOLEAN` | 1 | TRUE / FALSE | `TRUE` |
| `VARCHAR(n)` | 变长 | n 为**字符数**（按 UTF-8 码点计），存 UTF-8 字节 | `'张三'` |
| `TEXT` | 变长 | 不限长（受单行 4000 字节上限约束） | `'hello'` |

### 3.1 隐式类型转换（只允许"拓宽"，不允许"收窄"）

数值提升链：`INT → BIGINT → DOUBLE`。

| 场景 | 规则 |
|---|---|
| 算术 / 比较两侧类型不同 | 都提升到较宽的类型再算，如 `INT + DOUBLE` → `DOUBLE` |
| 字符串与数值比较 / 运算 | **报错** `TypeMismatch`（不做 `'1' = 1` 这种猜测） |
| 布尔用于算术 | **报错** `TypeMismatch`；布尔只能出现在谓词位置 |
| INSERT / UPDATE 赋值 | 允许拓宽（INT 值写入 BIGINT/DOUBLE 列）；**收窄报错**（DOUBLE 写入 INT 列） |
| `VARCHAR(n)` 超长 | **报错** `ValueTooLong`，不静默截断 |
| `INT` 加法溢出 | **报错** `NumericOverflow`（不回绕） |
| 除以 0 | **报错** `DivisionByZero`；`NULL / 0` → NULL，不报错 |

### 3.2 聚合的返回类型

| 聚合 | 返回类型 | 空输入 |
|---|---|---|
| `COUNT(*)` / `COUNT(x)` | BIGINT | 0 |
| `SUM(INT)` | BIGINT | NULL |
| `SUM(BIGINT)` | BIGINT | NULL |
| `SUM(DOUBLE)` | DOUBLE | NULL |
| `AVG(x)` | DOUBLE（总是） | NULL |
| `MIN(x)` / `MAX(x)` | 与输入同类型 | NULL |

## 4. NULL 语义（三值逻辑）

### 4.1 比较与逻辑

- 任何与 NULL 的比较（`= <> < <= > >=`）结果是 **UNKNOWN**，不是 FALSE。
- `WHERE` / `HAVING` / `ON` 只保留结果为 **TRUE** 的行；UNKNOWN 和 FALSE 都丢弃。
- `NOT UNKNOWN` = UNKNOWN。
- `AND` / `OR` 真值表：

| AND | TRUE | FALSE | UNKNOWN |
|---|---|---|---|
| **TRUE** | TRUE | FALSE | UNKNOWN |
| **FALSE** | FALSE | FALSE | FALSE |
| **UNKNOWN** | UNKNOWN | FALSE | UNKNOWN |

| OR | TRUE | FALSE | UNKNOWN |
|---|---|---|---|
| **TRUE** | TRUE | TRUE | TRUE |
| **FALSE** | TRUE | FALSE | UNKNOWN |
| **UNKNOWN** | TRUE | UNKNOWN | UNKNOWN |

- `x IS NULL` / `x IS NOT NULL` 永远返回 TRUE/FALSE，不返回 UNKNOWN。
- `IN`：`x IN (1, NULL)`，若 x 不等于任何非 NULL 值 → UNKNOWN（过滤掉）。
- `BETWEEN a AND b` 等价于 `x >= a AND x <= b`（含端点）。
- `LIKE`：仅支持 `%`（任意串）和 `_`（单字符）；不支持 `ESCAPE`。

### 4.2 NULL 在各类算子中的行为

| 场景 | 行为 |
|---|---|
| 算术 / 标量函数遇 NULL | 结果 NULL |
| `SELECT DISTINCT` | 多个 NULL 视为**同一个值**，只保留 1 行 |
| `GROUP BY` | 所有 NULL 归入**同一组** |
| `COUNT(*)` | 统计行数，包含全 NULL 行 |
| `COUNT(c)` / `SUM` / `AVG` / `MIN` / `MAX` | **跳过** NULL；若整组全 NULL 则结果 NULL |
| `ORDER BY` | NULL 视为**最大值**：`ASC` 时排最后，`DESC` 时排最前（不支持 `NULLS FIRST/LAST`） |
| `NOT NULL` 列 | 插入/更新 NULL 报 `NotNullViolation` |
| `PRIMARY KEY` | 隐含 `NOT NULL` + 唯一 |

## 5. 表达式与优先级

从低到高：

| 优先级 | 运算符 |
|---|---|
| 1 | `OR` |
| 2 | `AND` |
| 3 | `NOT` |
| 4 | `=` `<>` `<` `<=` `>` `>=`、`IS [NOT] NULL`、`[NOT] IN`、`[NOT] BETWEEN`、`[NOT] LIKE` |
| 5 | `+` `-` |
| 6 | `*` `/` |
| 7 | 一元 `-` |
| 8 | 括号、函数调用、列引用、字面量 |

**表别名限定**：`a.id`；若两表同名列且未限定 → 报 `AmbiguousColumn`。

## 6. 语句语义细则

| 主题 | 约定 |
|---|---|
| 事务 | **单语句自动提交**，不支持 `BEGIN/COMMIT/ROLLBACK` |
| 失败处理 | 一条语句失败只回滚该语句，REPL 继续接受下一条 |
| `GROUP BY` 校验 | 投影里出现的非聚合列必须出现在 `GROUP BY` 中，否则报 `GroupByError` |
| `HAVING` | 在聚合之后过滤，可引用聚合函数 |
| `ORDER BY` | 可引用输出别名，也可引用输入列；多键从左到右比较 |
| `LIMIT n` | `n` 必须是非负整数字面量，否则报错；`OFFSET` 默认 0 |
| `DISTINCT` | 在投影之后去重 |
| `JOIN` | 只支持 `INNER JOIN ... ON`；`ON` 里不能用聚合 |
| 空表查询 | `SELECT * FROM 空表` 返回 0 行，但列名/列数仍正确 |

## 7. 限制

| 项 | 上限 | 超限行为 |
|---|---|---|
| 单表列数 | 64 | `TooManyColumns` |
| 标识符长度 | 64 字符 | `NameTooLong` |
| 单行编码长度 | 4000 字节 | `RecordTooLarge` |
| `VARCHAR(n)` 的 n | 1 ~ 4000 | 建表时报错 |
| 表数量 | 不限（受磁盘限制） | — |

## 8. 明确不支持（返回 `NotSupported`）

子查询（标量/IN/EXISTS）、CTE (`WITH`)、视图、`UNION`/`INTERSECT`/`EXCEPT`、窗口函数、`CASE`、`LEFT/RIGHT/FULL OUTER JOIN`、`USING`/`NATURAL JOIN`、外键、触发器、存储过程、权限、事务隔离、字符集与排序规则（比较按 UTF-8 字节序）、`DATE`/`TIME`/`TIMESTAMP`、`DECIMAL`、`CAST`、`NULLS FIRST/LAST`、`ESCAPE`。

> 答辩时被问到"为什么不做"，回答：一周期限内优先保证存储与算子的正确性，上述特性要么依赖事务/类型系统扩展，要么收益低于成本，已在文档第 8 节明确列为范围外。

## 9. 错误码

消息格式统一为：`ERROR: <CODE>: <message>`

| 错误码 | 触发场景 | 示例消息 |
|---|---|---|
| `ParseError` | 语法错误 | `syntax error at or near "FROMM"` |
| `NotSupported` | 落在第 8 节范围 | `not supported: subquery` |
| `TableNotFound` | 表不存在 | `table "t" does not exist` |
| `TableExists` | 重复建表 | `table "t" already exists` |
| `ColumnNotFound` | 列不存在 | `column "x" does not exist` |
| `AmbiguousColumn` | 同名列未限定 | `column reference "id" is ambiguous` |
| `TypeMismatch` | 类型不兼容 | `cannot apply ">" to INT and TEXT` |
| `ValueTooLong` | VARCHAR 超长 | `value too long for VARCHAR(5)` |
| `NotNullViolation` | 违反 NOT NULL | `null value in column "id"` |
| `DuplicateKey` | 主键/唯一冲突 | `duplicate key value: (1)` |
| `GroupByError` | 非聚合列未分组 | `column "b" must appear in GROUP BY` |
| `NumericOverflow` | 整型溢出 | `integer overflow in 2147483647 + 1` |
| `DivisionByZero` | 除零 | `division by zero` |
| `RecordTooLarge` | 单行超 4000 字节 | `record size 4102 exceeds limit 4000` |
| `NameTooLong` | 标识符超 64 | `identifier too long (max 64)` |
| `StorageFull` | 页/文件写失败 | `failed to allocate page` |
| `InternalError` | 断言失败等 | `internal error: page 3 checksum mismatch` |

## 10. 示例（可直接当验收用例）

```sql
CREATE TABLE student (
  id      INT PRIMARY KEY,
  name    VARCHAR(20) NOT NULL,
  score   DOUBLE,
  passed  BOOLEAN
);
INSERT INTO student VALUES (1,'张三',88.5,TRUE), (2,'李四',NULL,FALSE), (3,'王五',NULL,NULL);

SELECT id, name FROM student WHERE score IS NULL;         -- 2,3 两行
SELECT name FROM student WHERE score > 80;                -- 只有 张三
SELECT COUNT(*), COUNT(score) FROM student;               -- 3, 1
SELECT passed, COUNT(*) FROM student GROUP BY passed;     -- 3 组：(TRUE,1) (FALSE,1) (NULL,1)
SELECT id FROM student ORDER BY score;                    -- 1, 2, 3（NULL 视为最大，排最后）
SELECT * FROM student WHERE score > 80 OR score IS NULL;  -- 1,2,3
INSERT INTO student VALUES (4,'x',1.0,'yes');             -- TypeMismatch（字符串当布尔）
INSERT INTO student VALUES (1,'重复',1.0,TRUE);            -- DuplicateKey
```
