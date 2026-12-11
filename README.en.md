# Yaoyan

[简体中文](README.md) · English

[Official website](https://yaoyan.tianchengchuangxing.com/) · [中文官网](https://yaoyan.tianchengchuangxing.com/zh/) · [GitHub Releases](https://github.com/2237915709ztq-cmyk/yaoyan/releases) · [Download for Windows x64](https://github.com/2237915709ztq-cmyk/yaoyan/releases/download/v0.1.0/yaoyan-0.1.0-windows-x86_64.zip) · [WeChat group](#wechat-group-and-project-feedback)

Yaoyan is a programming language written in Chinese prose, with Chinese keywords, punctuation, and numerals. It includes a compiler, a stack-based bytecode virtual machine, and a self-hosting compiler written in Yaoyan.

## Run your first program

Save this program as `你好.爻文` using UTF-8.

```text
定 答案 为 六 乘 七 。
言 以 答案 问 转文 。
```

Extract the Windows download, open a terminal in the extracted directory, and run the following command. The program prints `四十二`, meaning forty-two.

```powershell
.\yaoc.exe 运行 .\你好.爻文
```

## Build from source

Use Rust 1.85 or later with your platform's linker. The workspace contains two Rust crates with no external Cargo dependencies.

```sh
cargo build --release --workspace --locked
cargo test --workspace --locked
cargo run --release --locked -p vantheor-yaoc -- 运行 "lang/examples/sum.爻文"
```

## Commands

| Command | Purpose |
| --- | --- |
| `检查 <source>` | Check compilation and report error locations |
| `生成 <source> [output]` | Compile a `.爻文` source file into a `.爻码` bytecode container |
| `运行 <source-or-bytecode> [args...]` | Execute a program in the virtual machine |
| `反汇编 <source-or-bytecode>` | Print the bytecode instructions |
| `原生 <source> [output]` | Build an x86-64 ELF64 `.爻像` for the Vantheor loader from supported integer programs |
| `自举 [compiler-source] [example-source]` | Compile the Yaoyan compiler with itself and verify the byte-for-byte fixed point |
| `版本` | Print the tool version |

Run the full bootstrap check from the repository root.

```sh
cargo run --release --locked -p vantheor-yaoc -- 自举 "lang/selfhost/compiler.爻文" "lang/examples/words.爻文"
```

The [examples](lang/examples/) cover function calls, recursion, loops, lists, and text processing. The compiler and virtual machine live in [`crates/yaoyan`](crates/yaoyan/). The CLI lives in [`crates/yaoc`](crates/yaoc/).

## WeChat group and project feedback

Yaoyan, Vantheor OS, and Vane share the Vantheor OS WeChat group. Scan before December 18, 2026, to join.

<img src="docs/community-wechat.png" alt="Scan with WeChat to join the Vantheor OS group" width="240">

[Report an issue or suggest a feature](https://github.com/2237915709ztq-cmyk/yaoyan/issues/new/choose) · [Contributing guide](CONTRIBUTING.md)

## License

This project is licensed under the [Apache License 2.0](LICENSE).