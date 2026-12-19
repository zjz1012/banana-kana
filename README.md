<div align="center">

<img src="docs/img/icon.png" width="112" alt="Banana Kana">

# Banana Kana 简体中文版

在 RG DS Plus 和 RG DS 上，用双屏和触控笔学习日语假名。

**[下载掌机安装包](https://github.com/zjz1012/banana-kana/releases/latest/download/BananaKana-0.9.0-cn.1-aarch64.zip)** · [版本记录](https://github.com/zjz1012/banana-kana/releases) · [English](README.en.md) · [上游项目](https://github.com/Parzival3971/banana-kana)

</div>

这是基于 [Parzival3971 的 Banana Kana](https://github.com/Parzival3971/banana-kana) 制作的社区汉化版，适用于运行 **BananaOS** 的掌机。中文界面和释义帮助你理解题目，日语假名、罗马音和笔顺示范保持原样。

| 学习首页 | 笔顺与记忆提示 |
| :---: | :---: |
| ![中文首页双屏截图](docs/img/zh-home_new.png) | ![假名课程双屏截图](docs/img/zh-lesson.png) |

## 安装与更新

1. 下载上方的 **aarch64.zip** 安装包。GitHub 自动生成的 Source code 是源码，不能直接安装。
2. 将压缩包内的内容解压到存储卡的 `roms/ports/`，注意不要多套一层同名文件夹。
3. 在 BananaOS 设置中选择简体中文，从 **Ports** 打开 **Banana Kana**。切换系统语言后，重新打开应用即可生效。

```text
roms/ports/
├── Banana Kana.sh
├── BananaKana/
│   ├── banana_kana
│   └── data/
└── media/box/Banana Kana.png
```

更新时先退出应用，再覆盖原文件。学习进度保存在 `home/.config/banana-kana/`，切换语言也会沿用原来的进度。如需固定使用中文或英文，请看[语言设置](README.zh-CN.md#选择语言)。

## 从第一课开始

- 在首页按 **Y** 切换平假名和片假名，按 **START** 开始或继续学习。
- 上屏查看字形、笔顺和中文记忆提示，下屏用触控笔描写或点选答案。按 **A** 确认，按 **B** 返回或撤销一笔。
- 在练习结果页按 **X** 回顾错题。通过复习巩固易混假名，再用 12 个主题词包练习单词。
- 在首页按 **F + START**，确认后退出。

## 汉化与反馈

本版提供 224 条中文记忆提示、395 个单词的中文释义，以及课程、练习反馈、成就和设置等界面翻译。中文字体为 Noto Sans CJK SC 的精简子集，随包附带[字体许可](app/data/licenses/NotoSansCJK-OFL.txt)。

反馈启动或显示问题时，请附机型、BananaOS 版本和问题截图。启动日志位于 `home/.config/banana-kana/launch.log`。

[英文原版说明与编译方法](README.en.md) · [汉化贡献 PR](https://github.com/Parzival3971/banana-kana/pull/7) · [许可证](LICENSE)
