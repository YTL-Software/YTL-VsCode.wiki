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
| **VS Code Extension** | ✅ Released | [YTL](https://github.com/YTL-Software/YTL) | Syntax highlighting & LSP client. |

### Game Engine SDKs (Parsers)
*Libraries to load `.ytl` files directly into your game or application.*

| Language | Status | Repository | Notes |
| :--- | :--- | :--- | :--- |
| **C#** | 🚧 Planned | *Coming soon* | For Unity / Godot integration. |
| **C++** | ❌ Not started | N/A | For Unreal Engine / custom engines. |
| **C** | ❌ Not started | N/A | For embedded systems. |
| **Rust** | 🚧 Planned | *Coming soon* | For Bevy / custom Rust engines. |

*If you want to contribute a parser for your favorite language, feel free to open a Pull Request!*