# Welcome to the YTL Wiki!

**YTL (Yggdrasil Template Language)** is a modern configuration language designed specifically for **Game Development** and **Network Engineering**.

This wiki contains the full documentation, guides, and examples.

## Navigation

* **[Installation](Installation)** — How to install YTL in VS Code.
* **[Syntax Basics](Syntax-Basics)** — Full language guide: indentation, inheritance, Realm, Attach, Const, native types (IPv4, Ranges, Vectors), and more.

## Quick Example

```yaml
Warrior{Character}:
    health 100
    damage 13~30
    
    Realm "Hardcore":
        health 50
```
## 🛠️ Implementations & Parsers

YTL is designed to be easily integrated into any game engine or backend. 

### Language Tooling (LSP)
| Tool | Status | Repository | Notes |
| :--- | :--- | :--- | :--- |
| **VS Code Extension** | ✅ Released | [YTL-VsCode](https://github.com/YTL-Software/YTL-VsCode) | Syntax highlighting & LSP client. |
| **YTL (Core & CLI)** | 📅 Planned (v0.5.0) | The main compiler and CLI tool for converting YTL to JSON/YAML/XML. |
| **Zed Extension** | 📅 Planned (v0.7-0.8) | LSP client for Zed editor (syntax highlighting + diagnostics|

### Game Engine SDKs (Parsers)
*Libraries to load `.ytl` files directly into your game or application.*

| Language | Status | Repository | Notes |
| :--- | :--- | :--- | :--- |
| **C#** | ✅ Released | [YTL C#](https://github.com/YTL-Software/YTL-CSharp) | For Unity / Godot integration. |
| **C++** | ❌ Not started | N/A | For Unreal Engine / custom engines. |
| **C** | ❌ Not started | N/A | For embedded systems. |
| **Rust** | 🚧 Planned | *Coming soon* | For Bevy / custom Rust engines. |

*If you want to contribute a parser for your favorite language, feel free to open a Pull Request!*