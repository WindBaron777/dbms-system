# third_party

## sql-parser（词法 + 语法分析）

- 仓库：https://github.com/hyrise/sql-parser
- 用途：**只做词法分析和语法分析**，产出一棵 AST（`SQLParserResult` / `SQLStatement`）；绑定、计划、执行、存储全部自研。
- 引入方式：**以源码形式放进本目录**（不是当二进制库链接），即把它的 `src/`、`include/` 复制到 `third_party/sql-parser/`，然后在你自己的 CMake 目标里把这些 `.cpp` 一起编译。

### 为什么这么引

1. 它只提供 Makefile、没有 CMakeLists.txt，在 Windows 上生成 `.so` 再链接很折腾；直接编源码最省事。
2. 它的 `src/parser/bison_parser.cpp`、`flex_lexer.cpp` 是**已经生成好、随仓库提交的**，所以**不需要安装 flex / bison**。
3. 许可证是 MIT，保留 LICENSE 文件即可。

### 待办

- [ ] 拉取源码到 `third_party/sql-parser/`
- [ ] 在顶层 CMakeLists.txt 里把它编成静态库目标 `sqlparser`
- [ ] 写一个最小示例：输入 SQL 文本，打印 AST，确认接入成功
