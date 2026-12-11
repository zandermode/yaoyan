# Yaoyan

[简体中文](README.md) · English

[Official website](https://yaoyan.tianchengchuangxing.com/) · [中文官网](https://yaoyan.tianchengchuangxing.com/zh/) · [GitHub Releases](https://github.com/2237915709ztq-cmyk/yaoyan/releases) · [Download for Windows x64](https://github.com/2237915709ztq-cmyk/yaoyan/releases/download/v0.1.0/yaoyan-0.1.0-windows-x86_64.zip) · [WeChat group](#wechat-group-and-project-feedback)

Yaoyan uses the word order and punctuation of written Chinese to express program logic. Use `定` to name a value, `倘若` to introduce a condition, and `但凡……便反复` to write a loop. If you explain a solution in Chinese, the language lets you carry that vocabulary into the program itself.

## Try the portable Windows release

Download and extract the Windows x64 ZIP, then open PowerShell in the folder containing `yaoc.exe`. The bundled `sum.爻文` calls a function to double each number from zero through three and adds the results. Run the source, compile it into bytecode, and run the compiled file.

```powershell
.\yaoc.exe 运行 .\lang\examples\sum.爻文
.\yaoc.exe 生成 .\lang\examples\sum.爻文 .\sum.爻码
.\yaoc.exe 运行 .\sum.爻码
```

Both runs print `总计 十二` (total twelve). Run `.\yaoc.exe 反汇编 .\sum.爻码` to see the instructions for arithmetic, jumps, and function calls.

## Write a short program

Save these two sentences as `你好.爻文` using UTF-8. Run `.\yaoc.exe 运行 .\你好.爻文` from the same folder to print `你好，爻言` (hello, Yaoyan). Try changing the name inside the quotation marks.

```text
定 名字 为 「爻言」 。
言 「你好，」 加 名字 。
```

## From Chinese source to running code

- **Syntax.** Statements end with `。`, strings sit inside `「」`, and integers can be written as Chinese numerals such as `十二`. The [combined example](lang/examples/words.爻文) demonstrates recursion, branching, lists, and text operations.
- **Compiler and virtual machine.** The compiler turns UTF-8 `.爻文` source into bytecode. A stack-based VM executes the instructions. The `运行` command compiles and runs source in one step, or executes a saved `.爻码` bytecode file.
- **Self-hosting.** The repository ships a [compiler written in Yaoyan](lang/selfhost/compiler.爻文). The Rust host compiler builds it into bytecode, then the VM runs it so it can compile its own source. The check compares the bytes produced by successive self-compilations and runs the same example through both toolchains and compares the programs’ output.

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

The compiler and VM source live in [`crates/yaoyan`](crates/yaoyan/). The CLI lives in [`crates/yaoc`](crates/yaoc/). Explore more programs in the [examples directory](lang/examples/).

## Current scope

- The v0.1.0 prebuilt ZIP targets Windows x64. Yaoyan programs use UTF-8 and a fixed grammar. The `取……之书` statement loads and links modules at compile time.
- The self-hosted compiler covers core syntax such as definitions, assignments, functions, branches, and loops. Use the Rust host compiler for modules, records, and catching errors.
- The `原生` command currently emits x86-64 ELF64 `.爻像` images for the Vantheor loader from the supported integer-only subset. Use the bytecode VM for programs that work with text, lists, or records.

## WeChat group and project feedback

Yaoyan, Vantheor OS, and Vane share the Vantheor OS WeChat group. Scan before December 18, 2026, to join.

<img src="docs/community-wechat.png" alt="Scan with WeChat to join the Vantheor OS group" width="240">

[Report an issue or suggest a feature](https://github.com/2237915709ztq-cmyk/yaoyan/issues/new/choose) · [Contributing guide](CONTRIBUTING.md)

## License

This project is licensed under the [Apache License 2.0](LICENSE).