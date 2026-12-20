# 开发笔记

我好像把cpp26的契约和cpp23的概念搞混了，
其实契约好像我也不那么在意，cpp26的编译期反射还在就行

2026-11-20

---

## 关于版本管理和兼容性管理

其实我不太认可完全按照更新内容的量和来决定版本号的变动，我认为更合适的按照用户能观察到的更新的量来决定版本号的变动。

通常来说，一个功能性的更新在用户体验上的变化是远远大于一个bug的修复的，
即使功能性更新的变动的代码量只有bug修复的一半，但是对于用户来说，他看不见底层的变动，他大概最在意的他所能接触到的东西。

而在功能性更新里。我认为对用户影响最大的就是破坏兼容性的更新，有其是被固定在标准流程里的部分发生的破坏性更新，
毕竟应该没有人会想在凌晨爬起来处理由于工具发生破坏性的更新导致CICD炸掉。

说实话，Win在这方面其实做的相当不错，即使我不是很喜欢Win的臃肿，但我也不得不承认Win10可以完美运行Win95的程序。
Linux虽然也有“不破坏用户空间”的要求，但是你能在一个08年的Ubuntu系统上编译一个程序
然后再一个刚刚更新的ArchLinux上完美运行吗？Linux只保证了操作系统不会发生破坏性的更新，
都没有保证上层库不发生破坏性的更新，而这就导致Linux这种通常是外置依赖的环境下容易发生兼容性问题
Windows虽然也不保证上层库的兼容性，但是在Win这种除了底层库其他通常内置依赖的环境使发生兼容性问题相对不常见。

但是，我不是说就不要为了兼容性就直接无期限的保留那些兼容性补丁，不然你的仓库就会越来越臃肿，
你应该在发生兼容性更新时将旧的功能标记为弃用，并且我推荐只在主版本号更新时发生移除标记为弃用的功能。
并且弃用功能根据项目更新频率至少保留一个月的时间，如果这个功能是固定在标准流程中的还要适当延迟，
毕竟人有变通能力，机器没有。

总之，对于兼容性管理在我眼里是一个比功能管理更重要的方面，版本管理更是应该严格依据兼容性变动，而不是依据完全功能性变动。
当然内部测试版本和个人工具除外

（以上仅代表个人观点）

2026-11-20

---

个人认为Rust除了过于严格的借用检查，其他特性还是不错的

2026-11-10

---

Cpp26没有通过,空悲切。
怎么好用的契约这么久没通过呢

2026-11-10

---

# 关于我的代码风格

目前除了EazyMake基本遵循以下模式:
(可能不规范,有很多是我写py的习惯带到cpp的)

| 符号类型                     | 格式                                                |
| ---------------------------- | --------------------------------------------------- |
| 类型                         |                                                     |
| 类/结构体/枚举等自定义类型名 | PascalCase                                          |
| 类型别名                     | PascalCase 或 snake_case + `_t`后缀                 |
| 变量                         |                                                     |
| 全局变量                     | snake_case                                          |
| 全局常量                     | ALL_CAPS                                            |
| 局部变量                     | snake_case                                          |
| 类成员                       |                                                     |
| 公开成员                     | snake_case                                          |
| 私有/保护成员                | snake_case+`_`前缀                                  |
| 其他                         |                                                     |
| 一般宏                       | ALL_CAPS + `EGGLZH_{project_name}_` 前缀            |
| 保卫宏                       | `EGGLZH_{project_name}_{file_path}_` + `H_`或`HPP_` |

其他内容查看[codes/.clang-format](../codes/.clang-format),
ai的概括:

```md
- **缩进与行宽**
  - `UseTab: Always`，使用 Tab 缩进；`TabWidth: 4`、`IndentWidth: 4`
  - `ColumnLimit: 120`
  - 续行缩进 `ContinuationIndentWidth: 4`
  - 访问修饰符缩进：`IndentAccessModifiers: true`
  - 命名空间内容全部缩进：`NamespaceIndentation: All`

- **大括号与换行**
  - `BreakBeforeBraces: Custom`，但 `BraceWrapping` 中类、函数、控制语句、命名空间等基本都**不换行**
  - `AfterControlStatement: Never`
  - 构造函数初始化列表：冒号前换行 `BreakConstructorInitializers: BeforeColon`
  - 继承列表：冒号前换行 `BreakInheritanceList: BeforeColon`

- **对齐**
  - 开括号后对齐：`AlignAfterOpenBracket: Align`
  - 操作数对齐：`AlignOperands: Align`
  - 尾随注释始终对齐，注释前至少 2 个空格
  - 连续赋值、声明、宏等对齐基本关闭

- **短语句/短函数**
  - 短函数、短 lambda 允许单行：`AllowShortFunctionsOnASingleLine: All`
  - 短 `if` 无 `else` 时可单行：`WithoutElse`
  - 短循环可单行：`true`
  - 短块不可单行：`Never`
  - 短枚举可单行，短命名空间不可单行

- **参数与实参**
  - `BinPackArguments: true`
  - `BinPackParameters: BinPack`
  - 允许所有参数/实参放到下一行
  - 整体倾向于压缩排列，而不是每行一个

- **指针、引用与空格**
  - 指针右对齐：`PointerAlignment: Right`
  - 引用按指针风格：`ReferenceAlignment: Pointer`
  - 控制语句前有空格，函数名后无空格
  - 赋值运算符周围有空格
  - C 风格转换后无空格
  - 空花括号内无空格
  - 容器字面量内有空格：`SpacesInContainerLiterals: true`

- **include 排序**
  - 开启排序：`SortIncludes: true`
  - `IncludeBlocks: Regroup`
  - 按 `<ext/*.h>`、`<*.h>`、`<*>`、其他分组排序
  - 支持主头文件识别，如 `test` / `unittest`

- **注释与其他**
  - 注释重排：`ReflowComments: Always`
  - 自动修正命名空间注释：`FixNamespaceComments: true`
  - `using` 声明按字典序数字排序
  - 行尾 LF，文件末尾不自动插入换行
  - 最多保留 1 个空行
  - 整数分隔符不插入
  - C++11 花括号列表使用 Block 风格
  - 包含 Qt、Boost、KJ、absl 等宏和属性支持
```

没有特别声明时的补全参考(Windows+MSYS2)[codes/.clangd](../codes/.clangd)
基本就是`isocpp23`

2026-10-2
