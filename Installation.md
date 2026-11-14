# Installation

## From VS Code Marketplace
1. Open VS Code.
2. Go to Extensions (`Ctrl+Shift+X`).
3. Search for **YTL**.
4. Click **Install**.

## From GitHub Releases (Manual)
1. Go to the [Releases](https://github.com/YTL-Software/YTL/releases) page.
2. Download the latest `ytl-x.x.x.vsix` file.
3. In VS Code, open Extensions, click `...` -> **Install from VSIX...**.
4. Select the downloaded file.

## Building from Source (Dev)
1. Clone the repository.
2. Build the Rust LSP: `cd ytl-lsp && cargo build --release`
3. Press `F5` in VS Code to launch the Extension Development Host.