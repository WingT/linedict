# linedict

一个简洁高效的基于 X11 的字典应用，使用有道词典网页进行查词。

A simple and efficient X11-based dictionary application powered by Youdao Dictionary web service.

## 简介 (Introduction)

linedict 是一个轻量级的桌面字典工具，专为 Linux/Unix 用户设计。它提供快速的单词查询功能，支持英汉互译，界面简洁，操作便捷。

linedict is a lightweight desktop dictionary tool designed for Linux/Unix users. It provides fast word lookup with English-Chinese translation support, featuring a clean interface and convenient keyboard operations.

## 功能特性 (Features)

- 快速单词查询，基于有道词典
- 支持发音显示
- 支持词义和翻译结果
- 可自定义字体和颜色
- 完整的键盘快捷键支持
- 轻量级，资源占用少
- 基于 X11，适配各种 Linux 桌面环境

## 依赖要求 (Requirements)

构建 linedict 需要以下依赖库：

Building linedict requires the following dependencies:

- **Xlib** - X11 客户端库 (X11 client library)
- **Xinerama** - 多显示器支持 (Multi-monitor support)
- **Xft** - 字体渲染 (Font rendering)
- **libcurl** - HTTP 请求 (HTTP requests)
- **PCRE** - 正则表达式 (Regular expressions)

在 Debian/Ubuntu 系统上安装依赖：
```bash
sudo apt-get install libx11-dev libxinerama-dev libxft-dev libcurl4-openssl-dev libpcre3-dev
```

在 Fedora/RHEL 系统上安装依赖：
```bash
sudo dnf install libX11-devel libXinerama-devel libXft-devel libcurl-devel pcre-devel
```

在 Arch Linux 系统上安装依赖：
```bash
sudo pacman -S libx11 libxinerama libxft curl pcre
```

## 安装 (Installation)

1. 克隆仓库 (Clone the repository)：
```bash
git clone https://github.com/yourusername/linedict.git
cd linedict
```

2. 配置（可选）(Configuration - optional)：
```bash
cp config.def.h config.h
# 编辑 config.h 以自定义配置
# Edit config.h to customize settings
```

3. 编译和安装 (Build and install)：
```bash
make clean install
```

默认情况下，linedict 将安装到 `/usr/local/bin`。如需更改安装位置，请编辑 `config.mk` 文件。

By default, linedict will be installed to `/usr/local/bin`. To change the installation location, edit the `config.mk` file.

## 使用方法 (Usage)

### 启动 (Starting the application)

直接运行命令：
```bash
linedict
```

### 命令行选项 (Command-line options)

```bash
linedict [-v] [-fn font] [-m monitor] [-bg color] [-fg color]
```

选项说明 (Options):
- `-v` - 显示版本信息 (Show version information)
- `-fn <font>` - 指定字体 (Specify font, e.g., "monospace:size=14")
- `-m <monitor>` - 指定显示器编号 (Specify monitor number)
- `-bg <color>` - 设置背景色 (Set background color, e.g., "#222222")
- `-fg <color>` - 设置前景色 (Set foreground color, e.g., "#bbbbbb")

示例 (Examples)：
```bash
# 使用自定义字体和颜色
linedict -fn "monospace:size=14" -bg "#1e1e1e" -fg "#d4d4d4"

# 在第二个显示器上显示
linedict -m 1
```

### 键盘快捷键 (Keyboard Shortcuts)

#### 基本操作 (Basic Operations)
- **Enter / Return** - 查询单词 (Look up word)
- **Escape / Ctrl+C / Ctrl+G / Ctrl+[** - 退出程序 (Exit application)

#### 文本编辑 (Text Editing)
- **Backspace / Ctrl+H** - 删除前一个字符 (Delete previous character)
- **Delete / Ctrl+D** - 删除后一个字符 (Delete next character)
- **Ctrl+U** - 删除光标前所有文本 (Delete all text before cursor)
- **Ctrl+K** - 删除光标后所有文本 (Delete all text after cursor)
- **Ctrl+W** - 删除前一个单词 (Delete previous word)

#### 光标移动 (Cursor Movement)
- **Left / Ctrl+B** - 光标左移 (Move cursor left)
- **Right / Ctrl+F** - 光标右移 (Move cursor right)
- **Home / Ctrl+A** - 光标移至行首 (Move cursor to beginning)
- **End / Ctrl+E** - 光标移至行末 (Move cursor to end)

#### 剪贴板 (Clipboard)
- **Ctrl+Y** - 粘贴 PRIMARY 选区内容 (Paste PRIMARY selection)
- **Ctrl+Shift+Y** - 粘贴 CLIPBOARD 内容 (Paste CLIPBOARD)

## 配置 (Configuration)

编辑 `config.def.h` 文件可以自定义：

Edit `config.def.h` to customize:

```c
/* 默认字体 (Default font) */
static const char *fonts[] = {
    "monospace:size=12"
};

/* 颜色方案 (Color scheme) */
static const char *colors[2] =
    /*     前景色      背景色       */
    /*     fg         bg           */
    { "#bbbbbb", "#222222" };

/* 单词分隔符 (Word delimiters) */
static const char worddelimiters[] = " ";
```

修改后需要重新编译：
```bash
make clean install
```

## 异常处理 (Exception Handling)

项目包含 `exceptions.txt` 文件，用于处理特殊的单词查询情况。

The project includes an `exceptions.txt` file for handling special word lookup cases.

## 卸载 (Uninstallation)

```bash
make uninstall
```

## 待实现功能 (Planned Features)

- [ ] 添加滚动支持以显示长内容（如 ISR）
- [ ] 当无结果时显示网页翻译
- [ ] 添加中文输入法支持，实现中译英
- [ ] 识别和处理包含 HTML 标签的结果

## 许可证 (License)

本项目采用 MIT/X Consortium License 许可证。详见 [LICENSE](LICENSE) 文件。

This project is licensed under the MIT/X Consortium License. See the [LICENSE](LICENSE) file for details.

## 贡献 (Contributing)

欢迎提交 Issue 和 Pull Request！

Issues and Pull Requests are welcome!

## 致谢 (Acknowledgments)

- 基于有道词典网页服务 (Based on Youdao Dictionary web service)
- 灵感来源于 dmenu 和 suckless 工具系列 (Inspired by dmenu and suckless tools)
