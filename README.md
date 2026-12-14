# Hi there 👋

English · [中文](README_ZH.md)(original text)

---

I usually write C++ and Python.

I heavily use AI tools like Deepseek Harness to assist development.
(Although the EazyMake project has a CLAUDE.md, I no longer use Claude Code.)

I once learned Rust, but was discouraged by its ownership rules (probably because I write too much C++).

E-mail: 3667808244@qq.com

🌱 I'm currently learning ...

EazyMake is currently my largest project, implementing a simple C++ build tool.
Its inspiration mainly comes from Arduino IDE (packages) and Cargo (CLI),
although the package structure has already become very different from Arduino IDE (it's actually a bit like Cargo).

Some diary-like stuff: [note.md](note.md)

---

## About the adjustment of EazyMake update frequency

Due to my academic workload, EazyMake's update frequency will drop significantly in the next 4~5 months (26/09 ~ 27/01).
The update frequency may drop from once every two days to once a week.
It may only fix bugs without adding new features, and the version number should stay at ~~1.4.x~~ 1.5.x.

Of course, the above is just my personal adjustment. Contributions of any form are welcome, including code, third-party repositories, and more.

---

`EazyMake` is currently under active maintenance, while `ezmk-repo`, `term_pic`, and `vt100_util` don't get very many updates.

---

## Links:

- [bilibili](https://space.bilibili.com/2054732546)
- [gitee](https://gitee.com/egglzh)
- [EazyMake](https://github.com/3667808244/EazyMake)

Gitee mirrors of some repositories:

- [EazyMake](https://gitee.com/egglzh/EazyMake)
- [ezmk-repo](https://gitee.com/egglzh/ezmk-repo)

---

## Some notes about EazyMake

### Why I wrote EazyMake

A build system is an indispensable part of c/cpp projects. The most mainstream solution at present is of course CMake,
but CMake's DSL makes it relatively difficult to learn and use.
So I wrote EazyMake, committed to building a build tool that is easy to use and has a certain engineering value.

### Why the repository chooses a git-based decentralized repository

Naturally, a decentralized repository has many advantages,
but for me the main reason is that the cost of maintaining a fully centralized repository is too high.
And no normal developer would skip installing git, right?

---

## License

This repository uses split licensing:

- Everything under [`codes/`](codes) is licensed under the [MIT License](codes/LICENSE).
- All other content (documentation, notes, and other text) is licensed under
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — see [LICENSE](LICENSE).
