# Slink Scientific Language

Slink is an experimental functional programming language designed for scientific computing. It aims to address criticisms of MATLAB and Python's `numpy` library. The rest of this wiki contains a walk-through on how to use Slink. You can get started with [Basic Usage](https://github.com/rowlandz1/slink/wiki/Basic-Usage)

## Build and Run

The Slink interpreter is implemented in Rust as a cargo project, so the `cargo build` and `cargo run` commands should work fine.

Install Rust from [here](https://www.rust-lang.org/tools/install). On a Unix-like OS, installing Rust should be as easy as running the following command:

    curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

Then just do

    cargo run

at the root of this repository to build and start the interactive interpreter.
