# 🎄 Christmas Theme

A festive color theme in Christmas colors — red, green, gold, and snow white. Works with IBM Bob and other VS Code-compatible editors.

| Theme | Type | Look |
| --- | --- | --- |
| **Christmas Night** | Dark | A deep pine-green night. Red keywords, gold strings, holly-green functions, and snow-white types |
| **Christmas Snow** | Light | A snow-white background with a red title bar and a green status bar |

The themes also color identifiers, properties, punctuation, and brackets in red, green, and gold, so the whole code view looks like Christmas.

## Installation

### From the Open VSX Registry

Available in editors that use Open VSX, such as IBM Bob and VSCodium.

1. Open the Extensions view.
2. Search for **Christmas Theme**.
3. Click **Install**.

### From source (VSIX)

Use this option if the extension is not available in your editor's marketplace, such as in Visual Studio Code.

```bash
git clone https://github.com/ayatokura/christmas-theme.git
cd christmas-theme
npx @vscode/vsce package
```

Then install the generated `.vsix` file:

- In the Extensions view, open the `...` menu, choose **Install from VSIX...**, and select the file.
- Or, in editors that provide a command line, run `code --install-extension christmas-theme-<version>.vsix`.

## Usage

Open the Command Palette (`Cmd/Ctrl + Shift + P`), run **Preferences: Color Theme**, and select `Christmas Night` or `Christmas Snow`.

## File icons

Run **Preferences: File Icon Theme** and select `Christmas Icons 🎄` to give the Explorer a Christmas look.

| Icon | Used for |
| --- | --- |
| 🎁 Gift | Folders, `package.json` |
| 🌟 Star | JavaScript |
| 🎄 Tree | HTML, `src`, root folder |
| 🎅 Santa | Images, `README.md` |
| 🧦 Stocking | JSON |
| 🍬 Candy cane | Markdown, text |
| 🔔 Bell | Shell scripts, logs, `LICENSE` |
| 🎀 Wreath | CSS, SCSS |
| ⛄ Snowman | Python, Ruby, PHP |
| 🍪 Gingerbread | Java, Go, Rust, C, C++, and more |
| 🔮 Ornament | TypeScript, YAML, TOML |
| ❄️ Snowflake | All other files, `node_modules` |

## Color palette

| Color | Night | Snow |
| --- | --- | --- |
| Red | `#ff4d4d` | `#c4122f` |
| Green | `#3fe06f` | `#0f7a3a` |
| Gold | `#ffd23f` | `#b07800` |
| Background | `#0f1a14` | `#fbfdfb` |

## Uninstallation

1. Open the Extensions view.
2. Search for **Christmas Theme** in the installed extensions list.
3. Click the gear icon and choose **Uninstall**.

If the editor was using one of the themes, it falls back to the default theme. To switch before uninstalling, run **Preferences: Color Theme** and **Preferences: File Icon Theme**, and select another theme.

## Development

1. Open this folder in Bob (or VS Code) and press `F5` to start an Extension Development Host.
2. Edit `themes/*.json` to see your color changes.

## License

[MIT](LICENSE)
