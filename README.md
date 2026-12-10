# MiniDB —— 数据库系统课程大作业

华南理工大学 软件学院《数据库系统》课程大作业：用 C++17 从零实现一个单机 DBMS 原型。

设计原则：**词法/语法分析用开源项目（[hyrise/sql-parser](https://github.com/hyrise/sql-parser)），存储引擎、执行器、索引全部自研。**

## 环境

| 项 | 版本 / 说明 |
|---|---|
| 编译器 | GCC 16.2.0（w64devkit，`D:\w64devkit`） |
| 构建 | CMake 4.5.1 + GNU Make 4.4.1 |
| 调试 | GDB 18.1 |
| 语言标准 | C++17 |

## 目录结构

```
.
├── include/dbms/        头文件：模块契约（只放声明 + 接口注释）
│   ├── common/          Value、Schema、Tuple、Status
│   ├── storage/         page、disk_manager、buffer_pool、heap_file
│   ├── catalog/         系统表（表 / 列 / 索引元数据）
│   ├── index/           B+ 树
│   ├── sql/             binder、logical_plan、planner
│   └── execution/       executor 与各算子
├── src/                 实现，与 include/ 一一对应
├── third_party/         第三方源码（sql-parser）
├── tests/               单元测试 + cases/ 端到端 SQL 用例
├── docs/                规格、存储格式、架构、开发日志、课程报告
└── scripts/             造数据 / 性能对比脚本
```

## 构建

> TODO：`CMakeLists.txt` 就绪后启用以下命令。

```sh
cmake -S . -B build -G "MinGW Makefiles"
cmake --build build -j
ctest --test-dir build --output-on-failure
```

## 功能进度

| 模块 | 状态 |
|---|---|
| 页式存储 + 缓冲池 | ⬜ 未开始 |
| 堆文件 + 元组编解码 | ⬜ 未开始 |
| 系统目录（catalog） | ⬜ 未开始 |
| SQL 解析（sql-parser 适配） | ⬜ 未开始 |
| Binder + 逻辑计划 | ⬜ 未开始 |
| 算子（扫描 / 过滤 / 投影 / 排序 / 聚合 / 连接） | ⬜ 未开始 |
| 增删改 | ⬜ 未开始 |
| B+ 树索引 | ⬜ 未开始 |
| 崩溃恢复（redo WAL） | ⬜ 未开始 |

## 文档

- [SQL 子集与语义规格](docs/spec.md)
- [存储格式](docs/storage-format.md)
- [系统架构](docs/architecture.md)
- [开发日志](docs/devlog.md)

## 课程信息

- 课程：数据库系统（2026-2027 学年第 1 学期）
- 提交物：设计文档 + 源代码 + 5 分钟演示视频 + 答辩
