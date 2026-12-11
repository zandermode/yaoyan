# 爻言（Yaoyan）

简体中文 · [English](README.en.md)

[中文官网](https://yaoyan.tianchengchuangxing.com/zh/) · [English website](https://yaoyan.tianchengchuangxing.com/) · [GitHub Releases](https://github.com/2237915709ztq-cmyk/yaoyan/releases) · [下载 Windows x64 版](https://github.com/2237915709ztq-cmyk/yaoyan/releases/download/v0.1.0/yaoyan-0.1.0-windows-x86_64.zip) · [微信交流群](#微信交流群与反馈)

爻言用白话中文的词序和标点表达程序逻辑。用 `定` 给值起名，用 `倘若` 说明条件，用 `但凡……便反复` 表达循环。对于习惯用中文解释解题步骤的人，这种写法让同一套词汇既能描述思路，也能写成程序。

## 解压即用

下载 Windows x64 ZIP，解压全部文件，然后在含有 `yaoc.exe` 的目录打开 PowerShell。随包的 `sum.爻文` 循环调用「翻倍」，把零到三各翻倍一次并累加。先运行源码，再将同一份源码编译成字节码并运行。

```powershell
.\yaoc.exe 运行 .\lang\examples\sum.爻文
.\yaoc.exe 生成 .\lang\examples\sum.爻文 .\sum.爻码
.\yaoc.exe 运行 .\sum.爻码
```

两次运行的程序输出都是 `总计 十二`。还可以用 `.\yaoc.exe 反汇编 .\sum.爻码` 查看加法、跳转和函数调用对应的指令。

## 自己写一段爻言

把下面两句以 UTF-8 保存为 `你好.爻文`，再在同一目录运行 `.\yaoc.exe 运行 .\你好.爻文`。程序会输出 `你好，爻言`。试着改掉引号里的名字，看看输出怎么变。

```text
定 名字 为 「爻言」 。
言 「你好，」 加 名字 。
```

## 从中文源码到运行结果

- **语法。** 每条语句以 `。` 结束，`「」` 包住文本，数字可写成 `十二` 这样的中文数字。[综合示例](lang/examples/words.爻文)展示了递归、分支、清单和文本处理。
- **编译器和虚拟机。** 编译器把 UTF-8 的 `.爻文` 转成字节码，栈式虚拟机执行指令。`运行` 可以当场编译源码再执行，也可以直接读取已有的 `.爻码` 容器。
- **自举。** 仓库附有一个[用爻言写成的编译器](lang/selfhost/compiler.爻文)。先用 Rust 写成的宿主编译器把它编译成字节码，再让它在虚拟机里编译自身。验证会比较两次自编译的字节结果，并检查两种工具链编译出的示例程序是否输出相同结果。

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

编译器和虚拟机源代码在 [`crates/yaoyan`](crates/yaoyan/)，命令行工具在 [`crates/yaoc`](crates/yaoc/)。更多程序见[示例目录](lang/examples/)。

## 当前能力范围

- v0.1.0 的预编译 ZIP 面向 Windows x64，程序源码使用 UTF-8 和固定语法。模块由 `取……之书` 在编译时读取并链接。
- 自举编译器覆盖定义、赋值、函数、分支和循环等核心语法。模块、记录和错误捕获请用 Rust 编写的宿主编译器。
- `原生` 仅为受支持的纯整型程序生成 x86-64 ELF64 `.爻像`，供 Vantheor 加载器使用。包含文本、清单或记录的程序走字节码虚拟机。

## 微信交流群与反馈

爻言、Vantheor OS 和 Vane 共用 Vantheor OS 微信交流群。请在 2026 年 12 月 18 日前扫码加入。

<img src="docs/community-wechat.png" alt="微信扫码加入 Vantheor OS 交流群" width="240">

[反馈问题或建议](https://github.com/2237915709ztq-cmyk/yaoyan/issues/new/choose) · [参与贡献](CONTRIBUTING.md)

## 许可证

本项目采用 [Apache License 2.0](LICENSE)。