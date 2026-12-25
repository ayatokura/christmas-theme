# 🎄 Christmas Theme

A festive color theme in Christmas colors — red, green, gold, and snow white. Works with IBM Bob and other VS Code-compatible editors.

| Theme | Type | Look |
| --- | --- | --- |
| **Christmas Night** | Dark | A deep pine-green night. Red keywords, gold strings, holly-green functions, and snow-white types |
| **Christmas Snow** | Light | A snow-white background with a red title bar and a green status bar |

The themes also color identifiers, properties, punctuation, and brackets in red, green, and gold, so the whole code view looks like Christmas.

## Installation

### From the Open VSX Registry

Search for "Christmas Theme" in the Extensions view and install it.

### From a VSIX file

```bash
npx @vscode/vsce package
```

In the Extensions view, choose **Install from VSIX...** and select the generated `.vsix` file.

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

## Development

1. Open this folder in Bob (or VS Code) and press `F5` to start an Extension Development Host.
2. Edit `themes/*.json` to see your color changes.

## Publishing

```bash
# Build the VSIX
npx @vscode/vsce package

# Publish to Open VSX (requires a namespace and an access token)
npx ovsx create-namespace <publisher>   # first time only
npx ovsx publish christmas-theme-<version>.vsix -p <OPEN_VSX_TOKEN>
```

Before publishing, set `publisher` and `repository` in [`package.json`](package.json) to your own values.

## License

[MIT](LICENSE)
