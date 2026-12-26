# 项目与计划

EazyMake 1.99.0（2.0.0-preview）计划已经基本完工
[1.99.0计划](https://github.com/3667808244/EazyMake/tree/main/plans/1.99.x)

待定部分会在接下来的一段时间内补齐。

EazyMake 1.99.0应该会在寒假末推出，大约27/1/20这样。

EazyMake 1.99.0 最主要的新功能是vcpkg实验性兼容,以拓展EazyMake实际可用包数,
不过vcpkg是基于CMake的,所以需要到配置中手动启用实验性功能,从CMake项目导入也归为了实验性功能。
等vcpkg兼容性到可用级别之后,[ezmk-repo](https://github.com/3667808244/ezmk-repo)会逐个下架非utils包,
并且使用vcpkg包不在需要特殊前缀。

我们要的是易用,而不是专有。如果可以,我希望EazMake可以在不需要编写`CMakeLists.txt`的情况下,
也可以和CMake深度交融,甚至可以和Makefile,Conon一起使用而不失易用性。

2026-12-25

---

EazyMake 2.0 preview 预计会在寒假推出，然后因为中考的缘故，
下学期（大概是27/02~27/06这样）我会停止所有项目的更新。

EazyMake 2.0 大概会进行大量重构和架构调整，
所以我会在中考完之后把preview上的bug和文档不匹配的问题集中修一下，
然后推出EazyMake 2.0 的正式版本，

欢迎提PR和Issues，我GitHub还是会去看的，
如果有PR我也尽可能去处理，
不过issues可能就要等中考之后了。

如果有问题可以通过邮箱和我联系，邮箱：3667808244@qq.com

2026-12-14

---

机械动力:原子能 可能会暂时停止更新，EazyMake是目前我所有项目的绝对中心。

机械动力:原子能 的继续开发我已经委托给我的其他朋友了，
但是他不一定会更新（并且更新的概率不大，ta也有事情要忙）。

2026-12-12

---

[机械动力:原子能](https://github.com/3667808244/create-atomic-energy)

2026-11-14

---

我可能会新启一个纯VibeCoding的项目,
是一个Minecraft 1.21.1 NeoForge的模组,
考虑的内容是基于机械动力的核反应模组。

应该是偏写实风的,目前有考虑RBMK,沸水堆,压水堆三个堆型。
反应堆只产蒸汽，蒸汽通过汽轮机产生应力,然后再通过冷凝器变回水重复使用。
RBMK,沸水堆产生的蒸汽是有辐射的\(毕竟直接接触堆芯\),
压水堆就是没有辐射的,

RMBK相对于其他堆型会更容易爆炸和泄露\(切尔诺贝利belike\),
但是对燃料的要求会更低,堆功率也更简单,只需要堆量就行

还有dpsk写草稿就花了我快22块钱,不知道后面还要多少,
比EazyMake一周花的还多\(EazyMake一周大约15块钱token\)

2026-11-8

---

最近在用EGE,写了一个模版

[模版](https://github.com/3667808244/ezmk-project-template/tree/main/ege)

2026-10-11

---

# EzMediaLibrary 音频 api 草案

[codes/ezml/audio.hpp](../codes/ezml/audio.hpp)
[codes/ezml/music.hpp](../codes/ezml/music.hpp)
[codes/ezml/sound.hpp](../codes/ezml/sound.hpp)

2026-10-3

---

放弃LiveCD了,构建时的过程文件太大了，每次都虚拟机都炸
Docker这类东西又不能裸机启动

还有`EzMediaLibrary`会长期处于草案的状态(至少等我中考完吧)

2026-10-3

---

# EzMediaLibrary api 预计的使用示例

```cpp
// demo.cpp —— ezml 最小用法示例（结构已通过 g++ -std=c++23 -Wall -Wextra -fsyntax-only）
#include "ezml/ezml.hpp"

#include <cstdint>
#include <expected>
#include <filesystem>
#include <optional>
#include <print>
#include <type_traits>
#include <variant>

int main() {
	using ezml::event::KeyboardPressEvent;
	using ezml::event::MousePressEvent;
	using ezml::event::NoEvent;
	using ezml::event::WindowCloseRequestEvent;
	using ezml::event::WindowResizeRequestEvent;
	using ezml::surface::Surface;
	using ezml::types::RgbaColor;
	using ezml::types::WinSize;
	using ezml::window::Window;

	// ---- 1. 创建窗口: 返回 std::expected<Window, error::Error>
	auto win = Window::create("ezml demo", WinSize{800, 600}, std::nullopt);
	if (!win) {
		std::println("create window failed, error = {}", static_cast<int>(win.error()));
		return 1;
	}
	Window &window = *win;  // expected -> Window&

	// ---- 2. 拿到窗口自带的绘制目标, 画点东西再同步上去
	Surface &canvas = window.surface_ref();
	const RgbaColor white{255, 255, 255, 255};
	const RgbaColor red{220, 60, 60, 255};

	canvas.draw_rect({{40.0f, 40.0f}, {240.0f, 160.0f}}, red);
	canvas.draw_line({0.0f, 0.0f}, {800.0f, 600.0f}, white, 2.0f);
	canvas.draw_arc({{520.0f, 380.0f}, {200.0f, 200.0f}}, white, 0.0f, ezml::math::pi / 2);
	window.update();

	window.set_caption("ezml demo");
	window.show();

	// ---- 3. 事件循环: poll_event() 返回 std::variant, 队列空时是 NoEvent
	bool running = true;
	while (running) {
		std::visit(
			[&](auto &&ev) {
				using E = std::decay_t<decltype(ev)>;

				if constexpr (std::is_same_v<E, NoEvent>) {
					// 队列已空, 真实实现里在这里等下一帧
				}
				else if constexpr (std::is_same_v<E, WindowCloseRequestEvent>) {
					running = false;
				}
				else if constexpr (std::is_same_v<E, WindowResizeRequestEvent>) {
					std::println("resize -> {} x {}", ev.size.x, ev.size.y);
				}
				else if constexpr (std::is_same_v<E, KeyboardPressEvent>) {
					if (ev.key == ezml::keyboard::Key::Esc) { running = false; }
				}
				else if constexpr (std::is_same_v<E, MousePressEvent>) {
					if (ev.key == ezml::mouse::Key::Left) { canvas.draw_px(ev.pos, red); }
					window.update();
				}
				else {
					// MouseRelease / MouseMove / MouseWheelScrolled / 焦点事件...
				}
			},
			window.poll_event());
	}

	window.close();

	// ---- 4. 字体: load_file 收的是 const 左值引用
	std::filesystem::path font_path{"assets/ui.ttf"};
	auto font = ezml::font::Font::load_file(font_path);
	if (!font) {
		std::println("load font failed, error = {}", static_cast<int>(font.error()));
	}
	return 0;
}
```

2026-10-2

---

# EzMediaLibrary api 草案

[codes/ezml.cpp](../codes/ezml.cpp)

2026-9-27

---

## 未来可能的方向

目前除了EazyMake还有有这些方向

1. 一个以Deepseek Harness为核心的LiveCD,大概是基于ArchLinux
2. 一个基于SDL3的简单媒体库

2026-9-25
