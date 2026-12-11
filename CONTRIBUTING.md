# 参与贡献 · Contributing

[简体中文](#简体中文) · [English](#english)

## 简体中文

- 报告问题时，请附上 `yaoc 版本` 的输出、操作系统、实际执行的命令和可以复现问题的最小 UTF-8 `.爻文` 程序。
- 建议新语法或命令时，请给出一个具体用例，说明希望怎样写、怎样运行或输出什么。
- 提交拉取请求前，请用 Rust 1.85 或更新版本运行下列命令。涉及自举的改动还请运行 [README 中的完整自举验证](README.md#命令)。

## English

- For bug reports, include the output of `yaoc 版本`, your OS, the exact command, and the smallest UTF-8 `.爻文` program that reproduces the issue.
- For syntax or CLI proposals, include a use case with an example program or command and its expected result.
- Before opening a pull request, run the checks below with Rust 1.85 or later. For changes to bootstrapping, also run the [full bootstrap check in the README](README.en.md#commands).

```sh
cargo build --release --workspace --locked
cargo test --workspace --locked
```
