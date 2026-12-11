# 爻言（Yaoyan）

简体中文 · [English](README.en.md)

[中文官网](https://yaoyan.tianchengchuangxing.com/zh/) · [English website](https://yaoyan.tianchengchuangxing.com/) · [GitHub Releases](https://github.com/2237915709ztq-cmyk/yaoyan/releases) · [下载 Windows x64 版](https://github.com/2237915709ztq-cmyk/yaoyan/releases/download/v0.1.0/yaoyan-0.1.0-windows-x86_64.zip) · [微信交流群](#微信交流群与反馈)

爻言是一门用白话中文编写的编程语言，使用中文关键字、标点和数字。工具链包含编译器、栈式字节码虚拟机，以及用爻言编写的自举编译器。

## 运行第一个程序

将以下程序以 UTF-8 保存为 `你好.爻文`。

```text
定 答案 为 六 乘 七 。
言 以 答案 问 转文 。
```

解压 Windows 版，在解压目录打开终端运行。程序输出 `四十二`。

```powershell
.\yaoc.exe 运行 .\你好.爻文
```

## 从源码构建

需要 Rust 1.85 或更新版本及其宿主链接器。工作区由两个 Rust crate 组成，无外部 Cargo 依赖。

```sh
cargo build --release --workspace --locked
cargo test --workspace --locked
cargo run --release --locked -p vantheor-yaoc -- 运行 "lang/examples/sum.爻文"
```

## 命令

| 子命令 | 用途 |
| --- | --- |
| `检查 <源码>` | 编译检查并报告错误位置 |
| `生成 <源码> [产物]` | 将 `.爻文` 编译为 `.爻码` 字节码容器 |
| `运行 <源码或字节码> [参数...]` | 在虚拟机中运行 |
| `反汇编 <源码或字节码>` | 显示字节码指令 |
| `原生 <源码> [产物]` | 为受支持的整型程序生成供 Vantheor 加载的 x86-64 ELF64 `.爻像` |
| `自举 [编译器源码] [示例源码]` | 让爻言编译器编译自身并验证字节级固定点 |
| `版本` | 显示工具版本 |

从仓库根目录运行完整自举验证。

```sh
cargo run --release --locked -p vantheor-yaoc -- 自举 "lang/selfhost/compiler.爻文" "lang/examples/words.爻文"
```

[示例程序](lang/examples/)展示了函数调用、递归、循环、清单和文本处理。编译器和虚拟机在 [`crates/yaoyan`](crates/yaoyan/)，命令行工具在 [`crates/yaoc`](crates/yaoc/)。

## 微信交流群与反馈

爻言、Vantheor OS 和 Vane 共用 Vantheor OS 微信交流群。请在 2026 年 12 月 18 日前扫码加入。

<img src="docs/community-wechat.png" alt="微信扫码加入 Vantheor OS 交流群" width="240">

[反馈问题或建议](https://github.com/2237915709ztq-cmyk/yaoyan/issues/new/choose) · [参与贡献](CONTRIBUTING.md)

## 许可证

本项目采用 [Apache License 2.0](LICENSE)。