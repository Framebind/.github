# Framebind

**A cross-platform UI framework in memory-safe Rust, built on security, efficiency and native feel.**

You write the screens once, and Framebind draws them itself on the GPU, on Android, iPhone, Mac, Linux and Windows.

![The home screen of the Framebind gallery on an Android phone, in the Soft look and in the Glass look, each in the light and the dark theme](https://raw.githubusercontent.com/Framebind/Framebind/main/docs/images/gallery.png)

- **Security.** Made for apps that hold secrets, and on by default. Freed memory is overwritten with zeros, passwords hide themselves again, and what an app drew is wiped when it goes to the background. [What holds on each system](https://github.com/Framebind/Framebind/blob/main/docs/security.md)
- **Hardened itself.** No `unsafe` code in the core, the text engine, layout and widgets. 30 fuzz targets attack what it reads from outside.
- **Efficiency.** With its memory protection on, Framebind used less memory than Compose, Flutter, One and Rune in the same app on two phones. An app at rest draws nothing. [The numbers](https://github.com/Framebind/Framebind/blob/main/benchmarks/README.md)
- **Native feel.** It follows the system's dark mode and reduced motion, and uses its keyboard, clipboard and screen reader (on Linux no screen reader yet).

## Start here

| | |
| --- | --- |
| See what an app looks like | [Framebind](https://github.com/Framebind/Framebind#what-an-app-looks-like) |
| Read a whole app | [Notes](https://github.com/Framebind/Framebind/tree/main/examples/notes), with a password in the system's secure store |
| Know the limits first | [Before you choose it](https://github.com/Framebind/Framebind#before-you-choose-it) |
| Ask or suggest something | [Discussions](https://github.com/Framebind/Framebind/discussions) |
| Report a security problem | [Privately, please](https://github.com/Framebind/Framebind/security/policy) |

Framebind is open source, under MIT or Apache-2.0 at your choice.
